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

## Transferring a call

| Transfer | Call |
|---|---|
| Blind | `call->refer(target)` |
| Without progress reports | `call->refer(target, false)` |
| Attended, replacing another call | `call->refer(target, otherCallHandle)` |
| Outside any call | `dum.send(dum.makeRefer(target, referTo))` |

The caller of `refer` sees `onReferAccepted` or `onReferRejected`, then NOTIFYs on the `refer` subscription.

## Receiving a REFER

Accept it and place the new call with `makeInviteSessionFromRefer`, which also reports progress back to the sender:

```cpp
void onRefer(resip::InviteSessionHandle call, resip::ServerSubscriptionHandle sub,
             const resip::SipMessage& refer) override
{
   sub->send(sub->accept(202));
   dum.send(dum.makeInviteSessionFromRefer(refer, sub, &offer, nullptr));
}
```

The last argument is an optional `AppDialogSet`. Pass it even when it is null: without it the call is ambiguous between two overloads.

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

DUM follows 3xx responses on its own, trying the contacts in q-value order. To watch or control this, install a `RedirectHandler` with `setRedirectHandler`: `onRedirectReceived` reports the response, and returning `false` from `onTryingNextTarget` stops the next attempt. Install a `RedirectManager` to change the ordering.

---
_Checked against the reSIProcate master branch, December 2026._
