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

`addSupportedOptionTag` belongs to `MasterProfile`; the rest go on the profile used to register.

## Keepalives

Outbound relies on keepalives, and they are useful without it too: they hold NAT bindings open for calls and registrations.

```cpp
dum.setKeepAliveManager(std::make_unique<resip::KeepAliveManager>());
profile->setKeepAliveTimeForDatagram(30);    // seconds, UDP
profile->setKeepAliveTimeForStream(120);     // seconds, TCP and TLS
```

DUM then sends CRLF keepalives on the flows used by calls and registrations.

## How it behaves

When a registration succeeds and the first hop supports outbound, DUM remembers that connection (the flow) in the profile, and sends later requests for that profile over it.

A keepalive on such a flow expects a reply. Without one within 10 seconds (`KeepAliveManager::mKeepAlivePongTimeoutMs`), the flow is treated as failed. If the server sends a `Flow-Timer` header, DUM uses it for the keepalive interval.

## When a flow fails

DUM calls `onFlowTerminated` on the handlers of the affected usages:

| Usage | Default |
|---|---|
| Client registration | Re-register at once (`requestRefresh`) |
| Client subscription | Subscribe again at once (`reSubscribe`) |
| Server subscription | End it |
| Invite session | Nothing. You must decide, for example by replacing the call with INVITE with Replaces |

RFC 5626 section 4.5 recommends backing off between attempts. Override `onFlowTerminated` to delay the first one, and return a growing delay from `onRequestRetry` for later ones, as `basicClient` does.

A 439 response to a REGISTER means the path does not support outbound. Turn the settings off on the profile and register again.

## Several flows

To keep flows through two edge proxies, use one `UserProfile` per registration, each with its own outbound proxy and `regId`, and fall back to the other when one fails.

## Limitations

* No STUN keepalives for UDP flows
* Existing TLS connections are reused only for the domain they were opened to, not other names in the certificate
* Two flows to the same address and port are not supported: the stack reuses the existing connection

For the server side, see the flow settings in [`repro.config`](https://github.com/resiprocate/resiprocate/blob/master/repro/repro.config).

---
_Checked against the reSIProcate master branch, December 2026._
