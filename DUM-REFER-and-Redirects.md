| Specification | Covers |
|---|---|
| [RFC 3515](https://www.rfc-editor.org/rfc/rfc3515) | REFER |
| [RFC 3891](https://www.rfc-editor.org/rfc/rfc3891) | The `Replaces` header |
| [RFC 3892](https://www.rfc-editor.org/rfc/rfc3892) | The `Referred-By` header |
| [RFC 4488](https://www.rfc-editor.org/rfc/rfc4488) | REFER without a subscription (`Refer-Sub: false`, `norefersub`) |
| [RFC 5589](https://www.rfc-editor.org/rfc/rfc5589) | How call transfer is meant to work |
| [RFC 3261, section 8.1.3.4](https://www.rfc-editor.org/rfc/rfc3261#section-8.1.3.4) | Handling 3xx responses |

## Setting up for REFER

```cpp
master->addSupportedMethod(resip::REFER);
master->addSupportedMethod(resip::NOTIFY);
master->addSupportedMimeType(resip::NOTIFY, resip::Mime("message", "sipfrag"));
master->addSupportedOptionTag(resip::Token(resip::Symbols::Replaces));    // attended transfer
master->addSupportedOptionTag(resip::Token(resip::Symbols::NoReferSub));  // REFER without subscription
dum.addClientSubscriptionHandler("refer", &handler);   // progress of REFERs you send
dum.addServerSubscriptionHandler("refer", &handler);   // REFERs you receive
dum.addOutOfDialogHandler(resip::REFER, &handler);     // REFER outside a call
```

If you do not install a server `refer` handler of your own, DUM has a default one, so REFERs you accept still work.

## Transferring a call

| Transfer | Call |
|---|---|
| Blind | `call->refer(target)` |
| Blind, without progress reports | `call->refer(target, false)` |
| Attended, replacing another call | `call->refer(target, otherCallHandle)` |
| Outside any call | `dum.send(dum.makeRefer(target, referTo))` |

The caller of `refer` sees `onReferAccepted` or `onReferRejected`, then NOTIFYs on the `refer` subscription.

### REFER without a subscription

Normally a REFER creates a subscription, over which the other side reports how the new call is going. Every `refer` method takes a last argument, `referSub`, which is `true` by default. Passing `false` asks for no subscription, as RFC 4488 describes: DUM adds `Refer-Sub: false` and `Supported: norefersub` to the REFER.

```cpp
call->refer(target, false);                      // blind
call->refer(target, otherCallHandle, false);     // attended
```

For a REFER outside a call, add the headers yourself:

```cpp
auto refer = dum.makeOutOfDialogRequest(target, resip::REFER);
refer->header(resip::h_ReferTo) = referTo;
refer->header(resip::h_ReferSub).value() = "false";
refer->header(resip::h_Supporteds).push_back(resip::Token(resip::Symbols::NoReferSub));
dum.send(refer);
```

Use it when you do not care about the outcome. If the other side agrees, `onReferAccepted` gets a subscription handle that is not valid, and no NOTIFYs follow. It may also refuse the request to skip the subscription, in which case you get the usual one, so check the handle.

## Receiving a REFER

Accept it and place the new call with `makeInviteSessionFromRefer`, which also reports progress back to the sender:

```cpp
void onRefer(resip::InviteSessionHandle call, resip::ServerSubscriptionHandle sub,
             const resip::SipMessage& refer) override
{
   sub->send(sub->accept(202));
   dum.send(dum.makeInviteSessionFromRefer(refer, sub, &offer));
}
```

A further argument gives the new call its [`AppDialogSet`](DUM-Per-Call-State).

The same code handles a REFER carrying `Replaces`. A REFER with no subscription arrives as `onReferNoSub`: answer with `acceptReferNoSub` or `rejectReferNoSub`.

## Receiving an INVITE with Replaces

In `onNewSession`, find the call being replaced and end it once yours takes over:

```cpp
if (msg.exists(resip::h_Replaces))
{
   auto found = dum.findInviteSession(msg.header(resip::h_Replaces));
   if (found.first.isValid())
   {
      // move your application state across, then
      found.first->end();
   }
}
```

If the handle is not valid, `found.second` is the response code to reject with.

## Redirects

A 3xx response says to try somewhere else, listed in its Contact headers.

### Following redirects

DUM does this on its own: when a request that is not yet in an established dialog gets a 3xx, DUM tries the contacts one at a time, highest q-value first, never the same one twice. 305 and 380 are not followed; they reach you as an ordinary failure.

To watch or control it, install a `RedirectHandler`:

```cpp
class Redirects : public resip::RedirectHandler
{
   public:
      void onRedirectReceived(resip::AppDialogSetHandle,
                              const resip::SipMessage& response) override
      {
         // the 3xx itself
      }

      bool onTryingNextTarget(resip::AppDialogSetHandle,
                              const resip::SipMessage& request) override
      {
         // request is what DUM is about to send
         return request.header(resip::h_RequestLine).uri().host() == "example.com";
      }
};

dum.setRedirectHandler(&redirects);
```

Returning `false` skips that target and offers the next one. If none is accepted, the request fails with the 3xx.

For a call, `InviteSessionHandler::onRedirected` also reports the redirect of an early dialog.

To order targets differently, derive from `RedirectManager::Ordering`, give it to a `RedirectManager` with `setOrdering`, and install that with `setRedirectManager`.

### Redirecting a caller

As the called party, send a 3xx with `redirect`:

```cpp
resip::NameAddrs contacts;
contacts.push_back(resip::NameAddr("sip:bob@voicemail.example.com"));

auto incoming = dynamic_cast<resip::ServerInviteSession*>(call.get());
incoming->redirect(contacts);        // 302 Moved Temporarily
incoming->redirect(contacts, 301);   // or choose the code
```

---
_Checked against the reSIProcate master branch, December 2026._
