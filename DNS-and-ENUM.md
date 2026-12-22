# DNS and ENUM

SIP finds a next hop through a series of DNS queries (RFC 3263): NAPTR, then SRV, then address records. The stack does this for every outgoing request.

## Why it is asynchronous

A lookup can take seconds, and SIP may need several in a row. A blocking lookup would stall everything else, so the stack sends queries and carries on until the answers arrive. It uses its own copy of the ares library in `rutil/dns/ares` (originally from MIT, with fixes, particularly for Windows, and IPv6 support), or the system's c-ares when built with `WITH_C_ARES`, the default outside Windows.

## How a destination is chosen

* A URI with a numeric address needs no lookup.
* With a `transport` parameter, NAPTR is skipped. With a port, NAPTR and SRV are skipped.
* For a `sips:` URI only secure transports are used.
* Only transports your stack has are considered.
* Without NAPTR records, SRV is queried for each transport you support.
* SRV records are ordered by priority and weight, then their addresses are resolved.

## Failover

If sending fails before the transaction times out (no transport or route, a failed connection, a failed write), the stack tries the next result: other addresses of the host, then the next SRV record, then other NAPTR records **with the same order value**. It then sorts those by NAPTR preference. RFC 3263 does not spell this out; RFC 2915 allows it.

For example, with these records only `_sips._tcp` is queried, because it has the lowest order:

```
IN NAPTR 50  50 "s" "SIPS+D2T" "" _sips._tcp.example.com.
IN NAPTR 90  50 "s" "SIP+D2T"  "" _sip._tcp.example.com.
IN NAPTR 100 50 "s" "SIP+D2U"  "" _sip._udp.example.com.
```

With equal order values all three are queried and tried in preference order:

```
IN NAPTR 50 50 "s" "SIPS+D2T" "" _sips._tcp.example.com.
IN NAPTR 50 60 "s" "SIP+D2T"  "" _sip._tcp.example.com.
IN NAPTR 50 70 "s" "SIP+D2U"  "" _sip._udp.example.com.
```

A request that gets no answer for 32 seconds fails with 408: the transaction's time is used up, so there is no further failover. Send it again if you want another attempt. UDP failures are usually only discovered this way, so failover from UDP to another protocol is unlikely.

On Windows, `WSAPoll` may not report a failed TCP connection promptly, in which case that failure can also use up the transaction's time.

## Marks: greylist, blacklist, whitelist

The stack remembers how destinations behaved (`TupleMarkManager`):

| Mark | When | Effect |
|---|---|---|
| Grey | Transport failure, or the stack's own 408 with no response received | Used only if nothing else is left. 32 seconds by default (`TransactionState::DnsGreylistDurationMs`) |
| Black | 503 with a non-zero `Retry-After` | Not used until that time has passed. A 503 without `Retry-After` marks nothing |
| White | Other responses, when `useDnsVip` is on | Preferred next time, at each level of the lookup (NAPTR, SRV, address) |

Whitelisting is off unless you set `SipStackOptions::mUseDnsVip`. It helps a client stay with one outbound proxy, and not everyone likes it.

To observe or change marks, derive from `MarkListener` and pass it to `SipStack::registerMarkListener`. `onMark` can alter the expiry and the kind of mark.

## The cache

Answers are cached, up to 512 records by default.

```cpp
stack.getDnsStub().setDnsCacheTTL(5);       // minimum lifetime, in minutes
stack.getDnsStub().setDnsCacheSize(2048);   // records
```

Call these before the stack starts processing. Without the first, records with a TTL below 10 seconds are kept 10 seconds.

While running you can call `SipStack::clearDnsCache` (marks are kept), `logDnsCache`, `getDnsCacheDump`, and `reloadDnsServers` after the system's DNS servers change (lookups in progress fail).

## Hosts file and name servers

Add name servers with `SipStackOptions::mExtraNameserverList`. The stack's lookups are DNS queries; the hosts file is consulted for address lookups in some cases, such as when no name server is configured, so do not rely on it to override DNS.

## ENUM

ENUM (RFC 6116) turns a telephone number into a URI through DNS. You configure the suffixes to search and the domains it applies to:

```cpp
stack.setEnumSuffixes({"e164.arpa", "e164.example.org"});
```

The suffixes are queried in parallel. The stack waits for all of them and uses the answer from the **earliest suffix in your list**, so put a local tree first to prefer it over public ones. Only `E2U` NAPTR records are used; their regular expression is applied to the URI. Without a usable answer the original URI is used.

The number must be in E.164 form: `+` followed by up to 15 digits (hyphens are ignored).

A lookup is made for:

* a `tel:` URI, whenever ENUM suffixes are set;
* a `sip:` or `sips:` URI with `user=phone`, an E.164 user part, and a host listed with `setEnumDomains`. Without `user=phone` it is not looked up.

> **Releases up to 1.15.0.** Only `tel:` URIs qualified, and they also had to match `setEnumDomains`. A `tel:` URI has no host, so no ENUM lookup was ever made. Later code has the behaviour above.

## Inside the stack: how a lookup runs

This section is for people changing the DNS code or tracking a problem. You do not need it to use the stack.

**The parts**

| Class | Role |
|---|---|
| `DnsResult` (`resip/stack`) | One per transaction. It knows RFC 3263: which queries to make (NAPTR, SRV, address), in what order, and which results are usable. It decides which destinations ("tuples") the transaction will try |
| `DnsInterface` | Owned by the `TransportSelector`. Gives `DnsResult` its `DnsStub`, the mark manager, and the list of transports the stack supports. It installs the `RRVip` when `useDnsVip` is on |
| `DnsStub` (`rutil/dns`) | Hides the resolver. It checks the cache, forwards misses, and hands results back to the stack's thread through a command queue |
| `RRCache` | Caches answers by name and record type, like a caching DNS server, and can be flushed early. `setDnsCacheTTL` sets the minimum lifetime it keeps a record, and `setDnsCacheSize` its size |
| `ExternalDns` | The interface to a real resolver. The stack's implementation, `AresDns`, drives ares (or c-ares), and a different resolver could be put behind this interface |
| `RRVip` | A transform on the results that moves a destination that worked to the front (the whitelist) |
| `TupleMarkManager` | Remembers grey and black marks on destinations, with expiry times |

**One lookup, step by step**

1. A new transaction creates a `DnsResult` and calls `lookup` with the target URI.
2. `DnsResult` queues a query on the `DnsStub`. The `DnsStub` looks in `RRCache`. A hit is returned after `RRVip` has had a chance to reorder it.
3. On a miss, the query goes to `ExternalDns`. The resolver calls back from its own socket handling, and the `DnsStub` stores the answer in the cache and puts it on its command queue.
4. The next time the stack processes, the command is taken from the queue and `DnsResult::onDnsResult` runs. Each answer can start more queries (an SRV answer needs address lookups, a NAPTR answer needs SRV lookups), so steps 2 to 4 repeat until `DnsResult` has a tuple it wants to try.
5. `TransactionState` calls `getNext()` for the next tuple and asks the `TransportSelector` to send to it. `DnsResult` skips any tuple with a black mark, and holds back grey ones until no others remain.
6. If sending fails, `TransactionState` marks the tuple grey and moves to the next. A 503 with `Retry-After` marks it black until that time. A response that is not one of those whitelists the path that worked: `DnsResult` records the NAPTR, SRV and address records it followed, and `RRVip` is told to prefer each.

**The whitelist.** `RRVip` keeps, for each name and record type, the one value that last worked. When an answer for that name arrives, `RRVip` moves a matching record to the front. If the preferred value is no longer in the answer, it is forgotten. The effect is that a client sticks to a working server for as long as DNS keeps offering it, and moves on when it does not.

**Marks are on destinations, not on the DNS tree.** Earlier designs propagated a failure to the parent records and flushed everything when all of them were bad. The code does not do that. A mark applies to a tuple and expires on its own, so recovery after a network outage needs no flush.

**Threads.** Results from the resolver reach `DnsResult` only through the `DnsStub` command queue, on the stack's own thread. Marks and whitelist changes are queued the same way.

