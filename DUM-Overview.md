The Dialog Usage Manager (DUM) is the user agent layer above the reSIProcate stack. The stack handles transports and transactions; DUM handles dialogs and what happens inside them. With it you can build softphones, servers, back-to-back user agents and load generators. New here? Start with [Your first user agent](First-User-Agent).

## What DUM does for you

* Refreshes registrations, subscriptions, publications and session timers
* Runs the offer/answer model (RFC 3264), including early media, PRACK and UPDATE
* Handles forked requests and merged requests
* Answers authentication challenges, and challenges incoming requests
* Follows redirects
* Tracks each dialog's route set, targets and sequence numbers

## Guide

| Page | Covers |
|---|---|
| [Application lifecycle](DUM-Application-Lifecycle) | Setup order, the process loop, timers, shutdown, errors and exceptions, common mistakes |
| [Per-call state](DUM-Per-Call-State) | `AppDialogSet`: your own object for each call |
| [Profiles](DUM-Profiles) | Settings, identities and credentials |
| [Registration and authentication](DUM-Registration-and-Authentication) | Client and server side |
| [Invite sessions](DUM-Invite-Sessions) | Calls |
| [Subscriptions and publications](DUM-Subscriptions-and-Publications) | SUBSCRIBE, NOTIFY, PUBLISH |
| [REFER and redirects](DUM-REFER-and-Redirects) | Call transfer and 3xx |
| [Out-of-dialog requests and paging](DUM-Out-of-Dialog-and-Paging) | OPTIONS, MESSAGE and others |
| [Customizing messages](DUM-Customizing-Messages) | Changing what DUM sends |
| [Client outbound](DUM-Client-Outbound) | RFC 5626 and keepalives |
| [Threading](DUM-Threading) | Calling DUM safely |
| [Internals](DUM-Internals) | How it is put together |

## Concepts

**UAC and UAS.** The user agent client sends a request and the user agent server responds to it. The roles last for one transaction. DUM class names use them for the side that started a usage: `ClientInviteSession` placed the call, `ServerInviteSession` received it.

**Dialog.** The peer-to-peer relationship identified by Call-ID, local tag and remote tag (`DialogId`).

**Dialog set.** All the dialogs created by one request, which share its Call-ID and From tag (`DialogSetId`). A forked INVITE produces one dialog set with several dialogs. Your view of it is the [`AppDialogSet`](DUM-Per-Call-State).

**Usage.** One thing going on in a dialog set: an invite session, a registration, a subscription, a publication, a page or an out-of-dialog request. DUM also uses the word for things with no dialog, such as registrations.

## Handles

DUM owns every usage and may delete it while you are not looking, for example when the far end hangs up. You never get a pointer, only a handle such as `InviteSessionHandle` or `ClientRegistrationHandle`.

* `handle.isValid()` tells you whether the object still exists.
* `handle->method()` throws `HandleException` if it does not, or if the handle was never set.

Store handles, check them before use, and do not keep the raw pointer from `get()`.

Use handles only on the DUM thread, the one that calls `process`. Another thread may hold a handle and pass it back to the DUM thread, but must not call through it, or check `isValid()`. See [Threading](DUM-Threading).

## Handlers

A handler is an interface you implement and give to DUM. Install the ones for what your application does.

| Handler | Install it if you | Installed with |
|---|---|---|
| `InviteSessionHandler` | place or receive calls | `setInviteSessionHandler` |
| `ClientRegistrationHandler` | register with a registrar | `setClientRegistrationHandler` |
| `ServerRegistrationHandler` | accept inbound REGISTER requests (you are the registrar) | `setServerRegistrationHandler` |
| `ClientSubscriptionHandler` | subscribe to another party's state: presence, message waiting, REFER/transfer progress | `addClientSubscriptionHandler` (per event package) |
| `ServerSubscriptionHandler` | accept SUBSCRIBE requests and send NOTIFYs, or accept REFERs | `addServerSubscriptionHandler` (per event package) |
| `ClientPublicationHandler` | publish your state to a server with PUBLISH | `addClientPublicationHandler` (per event package) |
| `ServerPublicationHandler` | accept PUBLISH requests from others | `addServerPublicationHandler` (per event package) |
| `ClientPagerMessageHandler` | send MESSAGE requests outside a call | `setClientPagerMessageHandler` |
| `ServerPagerMessageHandler` | receive MESSAGE requests outside a call | `setServerPagerMessageHandler` |
| `OutOfDialogHandler` | send or answer other standalone requests, such as OPTIONS | `addOutOfDialogHandler` (per method) |
| `RedirectHandler` | want to watch or veto 3xx redirects | `setRedirectHandler` |
| `DialogSetHandler` | want to see 100 Trying, for calls and other requests, and provisionals that create no dialog | `setDialogSetHandler` |
| `DumShutdownHandler` | shut down cleanly (every application) | passed to `shutdown` |

A missing handler matters: several `make...` calls throw without one, and incoming requests of that kind are refused. DUM does not take ownership of handlers, so they must outlive it.

## Replaceable parts

DUM does these jobs with objects you can replace or add. All are optional; install them before processing starts.

| Object | Job | Installed with |
|---|---|---|
| `ClientAuthManager` | Answer digest challenges | `setClientAuthManager` |
| `ServerAuthManager` | [Challenge incoming requests](DUM-Registration-and-Authentication#challenging-requests) | `setServerAuthManager` |
| `RedirectManager` | [Follow 3xx responses](DUM-REFER-and-Redirects#redirects) | `setRedirectManager` (one is there by default) |
| `KeepAliveManager` | [Send keepalives](DUM-Client-Outbound#keepalives); derive from it to track the connections in use | `setKeepAliveManager` |
| `RegistrationPersistenceManager` | [Store registrar bindings](DUM-Registration-and-Authentication#accepting-registrations) | `setRegistrationPersistenceManager` |
| `PublicationPersistenceManager` | [Store published documents](DUM-Subscriptions-and-Publications#accepting-publications) | `setPublicationPersistenceManager` |
| `AppDialogSetFactory` | [Create your per-call objects](DUM-Per-Call-State) | `setAppDialogSetFactory` |

## Finding things

Besides the handles your handlers receive, `DialogUsageManager` can look things up: `findInviteSession` (by `DialogId`, or by a `Replaces` header), `findAppDialog` and `findAppDialogSet`.

## Sending requests

The `DialogUsageManager::make...` methods (`makeInviteSession`, `makeRegistration`, `makeSubscription` and so on) return a `std::shared_ptr<SipMessage>`. Add or change headers if you need to, then pass that same pointer to `send`. Do not copy the message. `makePagerMessage` is the exception: it returns a handle.

```cpp
auto invite = dum.makeInviteSession(target, &offer);        // build it
invite->header(resip::h_Subject) = resip::StringCategory("Lunch");  // optional changes
dum.send(invite);                                           // send that same pointer

dum.send(dum.makeSubscription(target, "presence"));         // or in one step

auto page = dum.makePagerMessage(target);                   // a handle, not a message
page->page(std::make_unique<resip::PlainContents>("Hello"));
```

`send` only queues the request. What happens next arrives in your handlers, during `process`.

The API reference is at https://resiprocate.github.io/resiprocate/

---
_Checked against the reSIProcate master branch, December 2026._
