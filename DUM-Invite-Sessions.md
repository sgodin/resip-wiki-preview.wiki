An invite session is a call. `ClientInviteSession` is the side that sent the INVITE, `ServerInviteSession` the side that received it, and `InviteSession` what they have in common once connected. You implement one `InviteSessionHandler` for all of them.

## Placing a call

```cpp
dum.send(dum.makeInviteSession(resip::NameAddr("sip:bob@example.com"), &offer));
```

Callbacks, in the usual order: `onNewSession`, `onProvisional` (and `onEarlyMedia` if a provisional carries SDP), `onAnswer`, `onConnected`. On failure you get `onFailure`, and `onTerminated`.

## Receiving a call

1. `onNewSession(ServerInviteSessionHandle, ...)`. Optionally send `provisional(180)`.
2. `onOffer`: call `provideAnswer`, then `accept` when the user answers. Or `reject(486)`.
3. If the INVITE had no SDP you get `onOfferRequired` instead: call `provideOffer`, then `accept`.

`redirect` sends a 3xx.

## Offer and answer

Whoever receives an offer must answer it with `provideAnswer` or refuse it with `reject`. To change a call, for example to put it on hold, call `provideOffer` on a connected session; DUM sends a re-INVITE or UPDATE. `requestOffer` asks the other side to make one. The same `onOffer` callback reports changes the other side makes, so do not call `accept` for those (see how [the example](First-User-Agent) tells them apart). `onOfferRejected` tells you your offer was refused.

To use bodies other than SDP, construct the handler with `InviteSessionHandler(true)` and override the `Contents` versions of these callbacks.

## Forking

A forked INVITE can produce several early dialogs, each with its own `ClientInviteSession` in the same [dialog set](DUM-Overview#concepts). When one is answered, `onForkDestroyed` reports the others going away.

## Ending a call

| You want to | Call |
|---|---|
| Hang up a connected call | `InviteSession::end()` |
| Give up on an unanswered outgoing call, all branches | `AppDialogSet::end()` (CANCEL) |
| Drop one early branch | `end()` on that `ClientInviteSessionHandle` |
| Refuse an incoming call | `ServerInviteSession::reject(code)` |

`end()` on an early session sends a BYE for that branch only and does not cancel the INVITE. If you are giving up on the call, use `AppDialogSet::end()`.

`onTerminated` reports the end of every session, with a reason.

## Reliable provisional responses (PRACK)

RFC 3262 is off by default. Set `setUacReliableProvisionalMode` and `setUasReliableProvisionalMode` on the master profile to `Supported`, `SupportedEssential` or `Required`. As a UAS, `SupportedEssential` sends reliably only when there is a body; `Supported` always does when the caller supports it. `onPrack` shows you the PRACK. To put an offer in a PRACK, call `provideOffer` from within `onAnswer`.

## Session timers

To use RFC 4028 session timers:

```cpp
master->addSupportedOptionTag(resip::Token(resip::Symbols::Timer));
master->setDefaultSessionTime(1800);
master->setDefaultSessionTimerMode(resip::Profile::PreferCallerRefreshes);
```

The refresher is negotiated, so the other side may not follow your preference. If it does not support session timers, you refresh. `refreshSession` checks on demand that the far end still has the call.

## Requests inside a call

INFO and MESSAGE arrive as `onInfo` and `onMessage`. Answer each with `acceptNIT` or `rejectNIT`. Send them with `info` and `message`. For REFER, see [REFER and redirects](DUM-REFER-and-Redirects).

## State diagrams

These show the general shape of the state machines. They date from 2005, so newer states such as PRACK and glare handling are not all shown.

* [Client invite session](https://github.com/resiprocate/resiprocate/raw/master/resip/dum/doc/client-invite-sm.png)
* [Server invite session](https://github.com/resiprocate/resiprocate/raw/master/resip/dum/doc/server-invite-sm.png)
* [Connected session](https://github.com/resiprocate/resiprocate/raw/master/resip/dum/doc/connected-sm.png)
* [UAS PRACK states](https://github.com/resiprocate/resiprocate/raw/master/resip/dum/doc/dum-UASPRACK-state.png)

---
_Checked against the reSIProcate master branch, December 2026._
