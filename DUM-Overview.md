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
| [Application lifecycle](DUM-Application-Lifecycle) | Setup order, the process loop, timers, shutdown |
| [Per-call state](DUM-Per-Call-State) | `AppDialogSet`: your own object for each call |
| [Profiles](DUM-Profiles) | Settings, identities and credentials |
| [Registration and authentication](DUM-Registration-and-Authentication) | Client and server side |
| [Invite sessions](DUM-Invite-Sessions) | Calls |
| [Subscriptions and publications](DUM-Subscriptions-and-Publications) | SUBSCRIBE, NOTIFY, PUBLISH |
| [REFER and redirects](DUM-REFER-and-Redirects) | Call transfer and 3xx |
| [Out-of-dialog requests and paging](DUM-Out-of-Dialog-and-Paging) | OPTIONS, MESSAGE and others |
| [Customizing messages](DUM-Customizing-Messages) | Changing what DUM sends; keepalives |
| [Client outbound](DUM-Client-Outbound) | RFC 5626 |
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

## Handlers

A handler is an interface you implement and give to DUM. Install the ones for what your application does.

| Handler | Installed with |
|---|---|
| `InviteSessionHandler` | `setInviteSessionHandler` |
| `ClientRegistrationHandler` | `setClientRegistrationHandler` |
| `ServerRegistrationHandler` | `setServerRegistrationHandler` |
| `ClientSubscriptionHandler`, `ServerSubscriptionHandler` | `addClientSubscriptionHandler`, `addServerSubscriptionHandler` (per event package) |
| `ClientPublicationHandler`, `ServerPublicationHandler` | `addClientPublicationHandler`, `addServerPublicationHandler` (per event package) |
| `ClientPagerMessageHandler`, `ServerPagerMessageHandler` | `setClientPagerMessageHandler`, `setServerPagerMessageHandler` |
| `OutOfDialogHandler` | `addOutOfDialogHandler` (per method) |
| `RedirectHandler` | `setRedirectHandler` |
| `DialogSetHandler` | `setDialogSetHandler` |
| `DumShutdownHandler` | passed to `shutdown` |

A missing handler matters: several `make...` calls throw without one, and incoming requests of that kind are refused. DUM does not take ownership of handlers, so they must outlive it.

## Sending requests

The `DialogUsageManager::make...` methods (`makeInviteSession`, `makeRegistration`, `makeSubscription` and so on) return a `std::shared_ptr<SipMessage>`. Add or change headers if you need to, then pass that same pointer to `send`. Do not copy the message. `makePagerMessage` is the exception: it returns a handle.

The API reference is at https://resiprocate.github.io/resiprocate/

---
_Checked against the reSIProcate master branch, December 2026._
