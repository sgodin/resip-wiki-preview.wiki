[RFC 5626](https://www.rfc-editor.org/rfc/rfc5626) lets a user agent behind a NAT or firewall be reached over the connection it opened to its proxy. The first hop proxy must support it too.

## Enabling it

```cpp
profile->addSupportedOptionTag(resip::Token(resip::Symbols::Outbound));   // RFC 5626
profile->addSupportedOptionTag(resip::Token(resip::Symbols::Path));       // RFC 3327
profile->setOutboundProxy(outboundProxy);
profile->setExpressOutboundAsRouteSetEnabled(true);
profile->setKeepAliveTimeForDatagram(30);
profile->setKeepAliveTimeForStream(120);
profile->setInstanceId(instanceId);      // a urn:uuid that survives restarts
profile->setRegId(1);
profile->clientOutboundEnabled() = true;
dum.setKeepAliveManager(std::make_unique<resip::KeepAliveManager>());
```

`addSupportedOptionTag` belongs to `MasterProfile`; the rest go on the profile used to register. With one identity and one edge proxy, that can all be the `MasterProfile`. With more, use a [`UserProfile`](DUM-Profiles) for each. The instance id is described in section 4.1 of the RFC.

## Keepalives

Outbound relies on keepalives, and they are useful without it too: they hold NAT bindings open for calls and registrations.

```cpp
dum.setKeepAliveManager(std::make_unique<resip::KeepAliveManager>());
profile->setKeepAliveTimeForDatagram(30);    // seconds, UDP
profile->setKeepAliveTimeForStream(120);     // seconds, TCP and TLS
```

DUM then sends CRLF keepalives on the flows used by calls and registrations.

## How it behaves

Usually a client registers at start-up, and that opens the flow used from then on. When the registration succeeds and the response shows that the first hop supports outbound (`Require: outbound`, or a Path with `ob`), DUM stores that connection in the profile. Later requests for **that profile** go over it; requests using other profiles are not affected.

Keepalives on the flow are sent at a random point between 80% and 100% of the interval, as the RFC requires. The interval is your profile's keepalive time, or the server's `Flow-Timer` header if that is shorter. You need no extra code for `Flow-Timer`.

A keepalive on an outbound flow expects a reply. Without one within 10 seconds (the value the RFC recommends, `KeepAliveManager::mKeepAlivePongTimeoutMs`), the flow is treated as failed.

## When a flow fails

A flow fails when its connection closes, on a socket error, or when a keepalive reply is missing. DUM forgets the stored flow and calls `onFlowTerminated` for every usage whose profile was using it:

| Usage | Default |
|---|---|
| Client registration | Re-register at once (`requestRefresh`) |
| Client subscription | Subscribe again at once (`reSubscribe`) |
| Server subscription | End it |
| Invite session | Nothing. You must decide, for example by replacing the call with INVITE with Replaces |

A new flow is established only by registering again. Without outbound, DUM does not tell usages that a connection was lost; you find out when the next request fails.

### Retrying

Section 4.5 of the RFC asks for a growing delay between attempts. It is not entirely clear whether the first attempt should also wait. DUM makes the first one at once; if that fails, your `onRequestRetry` handler, or the profile's retry time, decides what happens next. Use it to back off, as `basicClient` does. To delay even the first attempt, override `onFlowTerminated`.

While a registration is waiting to retry, `requestRefresh` on its handle retries immediately. For a subscription use `reSubscribe`. This is useful when the operating system tells you that the network is back.

## When the path does not support outbound

A registrar answers 439 if the first hop does not support outbound. Turn outbound off for that profile and register again:

```cpp
void onFailure(resip::ClientRegistrationHandle h, const resip::SipMessage& response) override
{
   if (response.header(resip::h_StatusLine).responseCode() == 439)
   {
      std::shared_ptr<resip::UserProfile> profile = h->getUserProfile();
      profile->clientOutboundEnabled() = false;
      profile->setRegId(0);
      profile->setInstanceId(resip::Data::Empty);   // keep it if you use GRUU
      mDum.send(mDum.makeRegistration(response.header(resip::h_To), profile));
   }
}
```

## Several flows

RFC 5626 recommends keeping flows through two edge proxies at once, so that the registrar can use the other one as soon as one fails. Use one `UserProfile` per registration, each with its own outbound proxy and `regId` (normally 1 and 2), and have your application switch to the other profile when the one in use fails.

The RFC also allows several flows over several network interfaces. The stack cannot do that: it reuses an existing connection to the same address and port.

## Limitations

* No STUN keepalives for UDP flows
* Existing TLS connections are reused only for the domain they were opened to, not for other names in the server's certificate (section 4.3)

## Server side: Flow-Timer

A registrar or edge proxy can tell clients how often to send keepalives, with a `Flow-Timer` header, and drop connections that go quiet.

**repro:** set `FlowTimer` in [`repro.config`](https://github.com/resiprocate/resiprocate/blob/master/repro/repro.config), in seconds. repro then adds the header to successful outbound REGISTER responses, as registrar or edge proxy. It also turns on collection of idle connections: see `TCPConnectionGCAge` (7200 seconds if not set) and `TCPMinimumGCHeadroom` there.

**Your own server:** these control the same behaviour. A DUM registrar adds the header by itself once the first is set.

| Setting | Meaning |
|---|---|
| `InteropHelper::setFlowTimerSeconds` | Value of the header; 0 (default) disables |
| `InteropHelper::setFlowTimerGracePeriodSeconds` | Extra time allowed before a quiet connection is closed (default 30) |
| `ConnectionManager::EnableAgressiveGc` | Look for stale connections as new ones arrive, not only when file descriptors run out |
| `ConnectionManager::MinimumGcAge` | Milliseconds without traffic before a connection without a flow timer is stale |
| `SipStack::enableFlowTimer` | Mark a connection as having a flow timer; needed only if your proxy adds the header itself |

A connection with a flow timer is closed when nothing, keepalives included, has arrived for the flow timer plus the grace period.

---
_Checked against the reSIProcate master branch, December 2026._
