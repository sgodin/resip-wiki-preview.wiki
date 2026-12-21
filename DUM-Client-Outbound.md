[RFC 5626](https://www.rfc-editor.org/rfc/rfc5626) ("outbound") lets a user agent behind a NAT or firewall be reached over the connection it opened to its proxy. That connection is the **flow**. The user agent keeps it alive, sends its requests over it, and replaces it when it fails. The first hop proxy must support the proxy side of the RFC.

* [Enabling it](#enabling-it)
* [One flow](#one-flow)
* [Keepalives](#keepalives)
* [When a flow fails](#when-a-flow-fails)
* [Recovering a flow](#recovering-a-flow)
* [Several flows](#several-flows)
* [When the path does not support outbound](#when-the-path-does-not-support-outbound)
* [Flow-Timer](#flow-timer)
* [Not implemented](#not-implemented)

## Enabling it

The settings go on a [profile](DUM-Profiles). With one identity and one outbound or edge proxy, it is enough to put them all on the `MasterProfile`, which is used when a `make...` call is given no profile. With more, use a `UserProfile` for each.

```cpp
profile->addSupportedOptionTag(resip::Token(resip::Symbols::Outbound));   // RFC 5626
profile->addSupportedOptionTag(resip::Token(resip::Symbols::Path));       // RFC 3327
profile->setOutboundProxy(outboundProxy);
profile->setExpressOutboundAsRouteSetEnabled(true);
profile->setKeepAliveTimeForDatagram(30);
profile->setKeepAliveTimeForStream(120);
profile->setInstanceId(instanceId);      // RFC 5626 section 4.1
profile->setRegId(1);
profile->clientOutboundEnabled() = true;
```

`addSupportedOptionTag` belongs to `MasterProfile`, so set those two there. The instance id is a `urn:uuid` that identifies this device and stays the same across restarts.

Also install a `KeepAliveManager`, so that keepalives are sent towards the server:

```cpp
dum.setKeepAliveManager(std::make_unique<resip::KeepAliveManager>());
```

With outbound enabled, DUM also adds the `ob` parameter to the Contacts it sends.

## One flow

Typically a client registers when it starts, and that opens the flow used for everything afterwards, for as long as the flow stays up. A client may also set up a subscription dialog before registering, as the RFC describes.

DUM recognises that outbound is in use from a successful registration response that has `Require: outbound`, or a Path with `ob`. It then stores the flow (the address, transport and connection the registration used) in the profile the REGISTER was sent with, or in the `MasterProfile` if none was given. From then on, everything DUM sends for **that profile** uses only that flow. Requests using other profiles are not affected.

## Keepalives

```cpp
profile->setKeepAliveTimeForDatagram(30);    // seconds, UDP
profile->setKeepAliveTimeForStream(120);     // seconds, TCP and TLS
```

Once a `KeepAliveManager` is installed, DUM sends CRLF keepalives for calls and registrations, with or without outbound; without it they are still useful to hold NAT bindings open.

When the registrar or first hop has shown that it supports outbound, the keepalives on that flow follow the RFC:

* DUM sends a double CRLF "ping" and expects a single CRLF "pong" back.
* Each ping is sent at a random point between 80% and 100% of the interval.
* If no pong arrives within 10 seconds, the flow is terminated. The RFC recommends that value; change it through the static `KeepAliveManager::mKeepAlivePongTimeoutMs`.

## When a flow fails

A connection can be closed by the other end, hit a socket error, or be terminated for a missing pong. In each case DUM gets a `ConnectionTerminated` notification from the stack and then:

1. Looks through its dialog sets for those whose profile has `clientOutboundEnabled` and whose stored flow is the one that ended.
2. Clears the flow stored in the profile.
3. Calls `onFlowTerminated` for the client registration, client subscriptions, server subscriptions and invite sessions that were using it, registrations first.

Override `onFlowTerminated` on those handlers to choose what happens. The defaults are:

| Usage | Default |
|---|---|
| Client registration | Re-register at once (`requestRefresh`) |
| Client subscription | Subscribe again at once (`reSubscribe`) |
| Server subscription | End it |
| Invite session, either side | Nothing: your application must act |

For a call, one possible repair, assuming a new flow can be opened at once, is to send an INVITE with Replaces to the far end, so that the dialog uses the new flow.

A new flow is established only by registering again. Without outbound, DUM does not tell usages that a connection was lost; you find out when the next request fails.

## Recovering a flow

Section 4.5 of the RFC (Flow Recovery) describes a back-off: after a failed attempt to form a flow, wait before trying again, for longer each time. Its wording is unclear about the **first** attempt. The first paragraph says to wait after an error in forming a new flow, and puts no limit on when the first attempt is made; other passages hint that even that one should be delayed.

DUM's default is to try at once. If that fails, your application controls when the registration or subscription is retried, through `onRequestRetry` or the profile's retry settings. Use the back-off algorithm from section 4.5, as `basicClient` does. To delay even the first attempt, override `onFlowTerminated`.

While a registration or subscription is waiting for its retry timer, you can retry immediately with `requestRefresh` on the `ClientRegistrationHandle`, or `reSubscribe` on the `ClientSubscriptionHandle`. This is useful when the operating system can tell you that a network interface has come back.

## Several flows

The RFC recommends keeping several flows to the registrar at once, through different edge proxies. Recovery is then faster: the registrar can send a request down another flow as soon as one fails, without waiting for the client to register a new one.

With DUM, use **one `UserProfile` per registration**, each with its own outbound proxy and `regId` (typically 1 for the first and 2 for the second). Your application has to implement the switch: when there is a failure on the profile in use, send later requests with the other one.

The RFC also allows several flows without several proxies, over different network interfaces. DUM cannot do that at present, because the stack reuses an existing connection to the same IP address and port. It might be possible to force a new one by filling in the Via host in advance, with `setFixedTransportInterface` on the profile. This is untested, could only work for TCP, and does not apply to TLS.

## When the path does not support outbound

A registrar answers 439 if the first hop does not support outbound, and section 4.2.1 of the RFC allows the client to try again without it. Turn outbound off on the profile that was used (the `MasterProfile`, if that is all you use) and register again:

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

## Flow-Timer

A server can tell clients how often to send keepalives, with a `Flow-Timer` header in the registration response, and drop connections that go quiet.

### Client side

Your application does nothing: DUM handles it. When a registration response that shows outbound support carries `Flow-Timer`, DUM passes the value to the `KeepAliveManager` and uses it instead of the profile's keepalive time, unless the profile's time is shorter. A profile keepalive time of 0 turns keepalives off even then. The 80% to 100% rule applies to whichever is used.

### Server side

repro, or your own registrar or edge proxy supporting outbound, can add the header. A registrar adds it to the responses it generates; an edge proxy adds it to the responses it forwards.

**In repro**, set `FlowTimer` (seconds) in [`repro.config`](https://github.com/resiprocate/resiprocate/blob/master/repro/repro.config). This also turns on *aggressive* garbage collection of connections. Normally the stack only collects TCP connections when the operating system says it is out of file descriptors; with aggressive collection it looks for stale connections each time a new one is formed. Then:

* a connection that has a flow timer is closed if nothing, keepalive ping or otherwise, has arrived for the flow timer plus a grace period;
* a connection without one is closed after `TCPConnectionGCAge` with nothing received (7200 seconds, two hours, if you do not set it).

See also `TCPMinimumGCHeadroom` there.

**In your own application**, these control the same behaviour:

| Setting | Meaning |
|---|---|
| `InteropHelper::setFlowTimerSeconds` | Greater than 0 adds `Flow-Timer` to REGISTER 200 responses. A DUM registrar does this itself. Default 0, disabled |
| `InteropHelper::setFlowTimerGracePeriodSeconds` | Grace period before a quiet flow-timer connection is closed. Default 30 |
| `ConnectionManager::EnableAgressiveGc` | Collect connections as new ones are formed, not only when out of file descriptors |
| `ConnectionManager::MinimumGcAge` | Milliseconds without traffic before a connection is considered stale |
| `SipStack::enableFlowTimer` | Takes a `Tuple` and marks that connection for flow timer handling. Call it if your proxy adds the header itself, as repro does |

## Not implemented

* UDP flows with STUN keepalives.
* Reuse of TLS flows by certificate (section 4.3). The stack should reuse a TLS connection when the destination domain matches any subject alternative name in its certificate. It reuses it only when the domain matches the one the connection was originally opened for.

---
_Checked against the reSIProcate master branch, December 2026._