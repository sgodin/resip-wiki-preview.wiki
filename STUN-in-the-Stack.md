# STUN in the stack

The SIP stack has a small STUN implementation on its UDP transports. It is not the full TURN and ICE support in reTurn and reflow: it answers STUN binding requests on the SIP port, and it can ask a STUN server for the public address of a UDP transport.

## Answering STUN requests

A UDP transport can answer binding requests that arrive on the same port as SIP. That lets a client behind a NAT learn its public address from your SIP port. Ask for it when you add the transport:

```cpp
stack.addTransport(resip::UDP, 5060, resip::V4, resip::StunEnabled);
```

With the default, `StunDisabled`, STUN requests are dropped. `DialogUsageManager::addTransport` is deprecated, so call the `SipStack` method.

## Asking a STUN server for your address

`UdpTransport` has a client for binding requests. Keep the pointer that `addTransport` returns:

```cpp
resip::UdpTransport* udp = static_cast<resip::UdpTransport*>(
   stack.addTransport(resip::UDP, 5060, resip::V4, resip::StunEnabled));

resip::Tuple server(stunServerAddress, 3478, resip::UDP);   // in_addr, port, transport
udp->stunSendTest(server);
```

`stunSendTest` returns at once. The answer arrives later on the transport's thread, and you poll for it:

```cpp
resip::Tuple mapped;
if (udp->stunResult(mapped) == resip::UdpTransport::StunResultSuccess)
{
   // mapped is the public address and port
}
```

The results are `StunResultUnknown` (no answer yet or no test sent), `StunResultSuccess`, `StunResultNoResponse` and `StunResultResponseParseFailed`.

Some things to know:

* The request is not authenticated, as with public STUN servers. The response is accepted only if it comes from the address you asked and echoes the request's transaction id.
* Only one test can be in flight per transport. Each call to `stunSendTest` replaces the one before it, and `stunResult` reports on the latest.
* A result is a snapshot. A NAT's mapping can change or expire, so repeat the test, for example every few minutes, and do not use an old answer.

## Putting the address in your messages

Finding the address is half the job. The stack puts local addresses in `Via` and `Contact`, so you must substitute the public one.

* **Contact.** In DUM, set `Profile::setOverrideHostAndPort` to the public address ([DUM profiles](DUM-Profiles)). Without DUM, set the `Contact` yourself.
* **Via.** The stack uses the `Via` to choose the transport, so it can only be changed after that choice, when the message is about to go out. Do it with a `MessageDecorator`, which the transport calls for each message with the real source and destination ([DUM customizing messages](DUM-Customizing-Messages)). To cover messages DUM generates itself, as well as the ones you build, install it on the profile with `setOutboundDecorator`.

## STUN in media

STUN for media, with TURN and ICE, belongs to reTurn and reflow and is covered with them. A SIP-port binding request tells you only about the signalling path, and says nothing about whether RTP will traverse the NAT.
