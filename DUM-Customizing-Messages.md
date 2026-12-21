There are three places to change what DUM sends.

## Before the first send

`make...` methods return the request. Change it, then pass it to `send`.

```cpp
auto invite = dum.makeInviteSession(target, &offer);
invite->header(resip::h_Subject) = resip::StringCategory("Lunch");
dum.send(invite);
```

## onReadyToSend

Invite session and subscription handlers are offered in-dialog messages DUM builds itself:

```cpp
void onReadyToSend(resip::InviteSessionHandle, resip::SipMessage& msg) override;
```

## Outbound decorators

A `MessageDecorator` runs in the stack just before a message goes on the wire, after the transport is chosen and Via and Contact are filled in. It sees every message sent with that profile, so it is the place for anything that depends on the local address.

[`basicClient`](https://github.com/resiprocate/resiprocate/blob/master/resip/dum/test/basicClientUserAgent.cxx) uses one to put the right IP address in its SDP:

```cpp
class SdpMessageDecorator : public resip::MessageDecorator
{
   public:
      void decorateMessage(resip::SipMessage& msg, const resip::Tuple& source,
                           const resip::Tuple& destination, const resip::Data& sigcompId) override
      {
         if (auto sdp = dynamic_cast<resip::SdpContents*>(msg.getContents()))
         {
            auto family = source.ipVersion() == resip::V6 ? resip::SdpContents::IP6
                                                          : resip::SdpContents::IP4;
            sdp->session().connection().setAddress(resip::Tuple::inet_ntop(source), family);
            sdp->session().origin().setAddress(resip::Tuple::inet_ntop(source), family);
         }
      }
      void rollbackMessage(resip::SipMessage&) override {}
      resip::MessageDecorator* clone() const override { return new SdpMessageDecorator; }
};

profile->setOutboundDecorator(std::make_shared<SdpMessageDecorator>());
```

The message can be sent again, for example to another address; `rollbackMessage` must undo anything that would otherwise be applied twice.

## Keepalives

To send CRLF keepalives on the flows used by calls and registrations:

```cpp
dum.setKeepAliveManager(std::make_unique<resip::KeepAliveManager>());
profile->setKeepAliveTimeForDatagram(30);
profile->setKeepAliveTimeForStream(120);
```

With [client outbound](DUM-Client-Outbound), a missing reply also ends the flow and notifies you.

---
_Checked against the reSIProcate master branch, December 2026._
