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

SDP is negotiated by offer and answer (RFC 3264). An application that receives an offer in `onOffer` should respond to it with `provideAnswer`, or refuse it with `reject`.

### Answering is not accepting

For an incoming call these are two separate steps:

* `provideAnswer` sets the SDP you will send. On its own it does not answer the call.
* `accept` sends the 200 OK: the user picked up.

Call `provideAnswer` first; it is an error to `accept` while an offer is still unanswered. You can `accept` at once, as the example does, or later when the user picks up.

`accept` is only for the initial INVITE. Once the call is up, `onOffer` also reports changes made by the other side, and there `provideAnswer` alone sends the response. [The example](First-User-Agent) tells the two apart with `ServerInviteSession::isAccepted`.

### Modifying a session's media

To change the media properties of an established session, for example to put it on hold, change codecs or add video, call `provideOffer` with the new SDP. DUM sends it in a re-INVITE. The other side's answer arrives in `onAnswer`; if it refuses, you get `onOfferRejected` and the previous session stays in effect.

To ask the other side to send a new offer instead, call `requestOffer`. Its offer arrives in `onOffer`.

### Bodies other than SDP

The offer and answer callbacks and methods can work in one of two ways, chosen when you construct the handler.

| | SDP (default) | Any content type |
|---|---|---|
| Construct | `InviteSessionHandler()` | `InviteSessionHandler(true)` |
| `onOffer`, `onAnswer`, `onEarlyMedia` receive | `SdpContents` | `Contents`, the whole body |
| Changed session in a session timer response | `onRemoteSdpChanged` | `onRemoteAnswerChanged` |
| Read the current bodies with | `getLocalSdp`, `getRemoteSdp` | `getLocalOfferAnswer`, `getRemoteOfferAnswer` |

In the default mode DUM picks the SDP out of the body for you, even from inside a multipart body; anything else in the body is only visible in the `SipMessage`.

If your application needs a content type other than plain `SdpContents` in invite sessions, use the second mode. Protocols such as SIPREC (RFC 7866) and CSTA do: they send a `multipart/mixed` body holding SDP together with XML or other data.

```cpp
class MyHandler : public resip::InviteSessionHandler
{
   public:
      MyHandler() : resip::InviteSessionHandler(true) {}

      void onOffer(resip::InviteSessionHandle session,
                   const resip::SipMessage& msg,
                   const resip::Contents& offer) override
      {
         // offer is the whole body; getSdp finds the SDP inside it
         std::unique_ptr<resip::SdpContents> sdp =
            resip::Helper::getSdp(const_cast<resip::Contents*>(&offer));
         // ... read the other parts, then call provideAnswer
      }

      // Still required by the base class, but not called in this mode
      void onOffer(resip::InviteSessionHandle, const resip::SipMessage&,
                   const resip::SdpContents&) override {}

      // ... onAnswer and onEarlyMedia the same way, and the other callbacks
};
```

* Do not call `getLocalSdp` or `getRemoteSdp` in this mode; they assert.
* The methods that send a body, such as `makeInviteSession`, `provideOffer` and `provideAnswer`, accept any `Contents` in both modes. To send several parts, pass a `MultipartMixedContents`.
* Tell DUM which types you accept, or it rejects the request with 415: `master->addSupportedMimeType(resip::INVITE, resip::Mime("multipart", "mixed"));`, and the same for UPDATE and PRACK if you use them.
* The mode applies to every call on that DUM, since there is one `InviteSessionHandler`.

## Forking

A proxy may fork your INVITE to several phones. Each branch that responds creates its own dialog and its own `ClientInviteSession`, with its own `DialogId`. All of them belong to **the same `AppDialogSet`**, so your [per-call object](DUM-Per-Call-State) receives the callbacks for every branch.

The usual approach, used by `basicClient`, is to treat the first branch that answers as the call, remember its `DialogId`, and ignore everything from the others:

```cpp
class Call : public resip::AppDialogSet
{
   public:
      using resip::AppDialogSet::AppDialogSet;

      void onNewSession(resip::ClientInviteSessionHandle h)
      {
         mSession = h->getSessionHandle();      // once per branch
      }

      void onConnected(resip::ClientInviteSessionHandle h)
      {
         if (mUACConnectedDialogId.getCallId().empty())    // first branch to answer
         {
            mUACConnectedDialogId = h->getDialogId();
            mSession = h->getSessionHandle();
         }
         else
         {
            h->end();                           // answered too: hang it up
         }
      }

      void onAnswer(resip::InviteSessionHandle h, const resip::SdpContents& sdp)
      {
         if (isStaleFork(h->getDialogId())) return;
         // use the answer
      }

      // check isStaleFork in onOffer, onProvisional, onTerminated and so on too

   private:
      bool isStaleFork(const resip::DialogId& id) const
      {
         return !mUACConnectedDialogId.getCallId().empty() && id != mUACConnectedDialogId;
      }

      resip::InviteSessionHandle mSession;
      resip::DialogId mUACConnectedDialogId{resip::Data::Empty, resip::Data::Empty, resip::Data::Empty};
};
```

* The check in `onTerminated` matters most: without it, a losing branch going away looks like the call ending.
* `onForkDestroyed` reports early dialogs that never answered and have been given up on.
* Before any branch answers, each may send early media. Your application decides which one to play.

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

Support for RFC 3262 (`100rel` and PRACK) is off by default. To enable it:

```cpp
master->setUacReliableProvisionalMode(resip::MasterProfile::Supported);           // calls you place
master->setUasReliableProvisionalMode(resip::MasterProfile::SupportedEssential);  // calls you receive
master->addSupportedMethod(resip::PRACK);
```

Do not add `100rel` with `addSupportedOptionTag`; the two modes take care of it. UPDATE must stay supported, as it is by default.

| Mode | As a UAS, provisionals are sent reliably |
|---|---|
| `Never` | only if the caller requires it |
| `SupportedEssential` | when the caller supports it and there is a body |
| `Supported` | whenever the caller supports it |
| `Required` | always; callers without support are rejected |

As a UAC, `Supported` and `SupportedEssential` are the same: the INVITE says `Supported: 100rel`. With `Required` it says `Require: 100rel`.

**Receiving a call.** To send the answer reliably, provide it before the provisional response:

```cpp
void onOffer(resip::InviteSessionHandle h, const resip::SipMessage&,
             const resip::SdpContents&) override
{
   h->provideAnswer(mySdp);
   dynamic_cast<resip::ServerInviteSession*>(h.get())->provisional(183);   // carries the SDP
}

void onPrack(resip::ServerInviteSessionHandle h, const resip::SipMessage&) override
{
   // the caller has the provisional response
}
```

Call `accept` when the user answers. If the PRACK has not arrived yet, DUM holds the 200 until it does. If the INVITE had no SDP, call `provideOffer` in `onOfferRequired` before any reliable provisional: the first one has to carry an offer.

DUM does not handle overlapping reliable provisionals that carry a body: while one is waiting for its PRACK, later provisionals are queued. It resends a reliable provisional periodically while the call rings; `set1xxRelResubmitTime` sets the interval (default 150 seconds).

**Placing a call.** Nothing more is needed: DUM sends the PRACKs, and SDP in a reliable response arrives in `onAnswer` or `onOffer` as usual. An offer in a reliable response is answered with `provideAnswer`, which goes in the PRACK. To send a new offer in a PRACK, call `provideOffer` from within `onAnswer`; UPDATE is the better way to renegotiate.

## Session timers

To use RFC 4028 session timers:

```cpp
master->addSupportedOptionTag(resip::Token(resip::Symbols::Timer));
master->setDefaultSessionTime(1800);                                       // seconds
master->setDefaultSessionTimerMode(resip::Profile::PreferCallerRefreshes);
```

| Mode | Preferred refresher |
|---|---|
| `PreferCallerRefreshes` (default) | the side that placed the call |
| `PreferCalleeRefreshes` | the side that received it |
| `PreferLocalRefreshes` | your application |
| `PreferRemoteRefreshes` | the other side |

The refresher is negotiated, so the other side may not follow your preference. If it does not support session timers, you refresh. `refreshSession` checks on demand that the far end still has the call.

## Requests inside a call

INFO and MESSAGE arrive as `onInfo` and `onMessage`. Answer each with `acceptNIT` or `rejectNIT`. Send them with `info` and `message`. For REFER, see [REFER and redirects](DUM-REFER-and-Redirects).

## State diagrams

These show the general shape of the state machines. They date from 2005, so newer states such as PRACK and glare handling are not all shown.

* [Client invite session](https://github.com/resiprocate/resiprocate/raw/master/resip/dum/doc/client-invite-sm.png)
* [Server invite session](https://github.com/resiprocate/resiprocate/raw/master/resip/dum/doc/server-invite-sm.png)
* [Connected session](https://github.com/resiprocate/resiprocate/raw/master/resip/dum/doc/connected-sm.png)
* [UAS PRACK states](https://github.com/resiprocate/resiprocate/raw/master/resip/dum/doc/dum-UASPRACK-state.png)
* [UAS PRACK message flows](https://github.com/resiprocate/resiprocate/raw/master/resip/dum/doc/UASPRACKFlows.png)
* [3GPP TS 24.930 flows](https://github.com/resiprocate/resiprocate/raw/master/resip/dum/doc/3GPP-24.930Rel11Flows.png)
* [Complete invite state machine (PDF)](https://github.com/resiprocate/resiprocate/raw/master/resip/dum/doc/dum-fsms1.pdf)

---
_Checked against the reSIProcate master branch, December 2026._
