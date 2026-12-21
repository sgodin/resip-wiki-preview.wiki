For people debugging or changing DUM. Application developers need only [the overview](DUM-Overview).

## Objects

```
DialogUsageManager
 └─ DialogSet                  one per Call-ID + local tag (your AppDialogSet)
     ├─ ClientRegistration, ClientPublication, ClientPagerMessage, ...
     └─ Dialog                 one per remote tag (your AppDialog)
         ├─ InviteSession
         └─ Client/Server Subscriptions
```

* DUM registers with the stack as a `TransactionUser`. Messages from the stack queue on its FIFO and are handled in `process`.
* `BaseCreator` subclasses build the initial request for each kind of dialog set and keep it for reuse, for example after an authentication challenge.
* Incoming requests are matched to a `DialogSet`, or create one. `MergedRequestKey` detects merged requests, and a map from transaction id lets CANCEL find its INVITE.

## Message flow

Everything DUM does starts with a message taken from its FIFO, by `process` or by `DumThread`.

`internalProcess` handles DUM's own messages first:

| Message | Handled by |
|---|---|
| Shutdown notice from the stack | `DumShutdownHandler` |
| Keepalive pong and keepalive timers | `KeepAliveManager` |
| `DestroyUsage` | deletes the usage |
| `DumTimeout` | the usage's `dispatch`, if it still exists |
| `ConnectionTerminated` | dialog sets using that [outbound](DUM-Client-Outbound) flow |
| `DumCommand` | `executeCommand` |
| `ExternalMessageBase` | the external message handlers |

Everything else, chiefly SIP messages, goes to `incomingProcess`:

1. Requests and responses with a malformed From, To or Call-ID are rejected or dropped.
2. The incoming [features](#features) run, as a chain per transaction. A feature can take the message, for example to look up a password, and post it back later.
3. Requests are validated: request URI, required option tags, `100rel`, content and accept types. Merged requests are rejected.
4. `processRequest` or `processResponse` finds the `DialogSet`.

For a request:

* **PUBLISH** goes to `processPublish`.
* One with a To tag, or matching a dialog set, is dispatched to that set. With no match it gets 481.
* **CANCEL** finds its INVITE through the transaction id map.
* A new **SUBSCRIBE** is first checked for a supported event package.
* Otherwise DUM creates a `DialogSet`, asks your factory for an `AppDialogSet`, calls `selectUASUserProfile` and dispatches.

A response goes to its dialog set; one that matches none is dropped.

The `DialogSet` passes the message to a usage that has no dialog, or to the right `Dialog` by remote tag, creating one if needed. The `Dialog` passes it to the invite session or subscription, which updates its state and calls your handler.

Outgoing messages go through `send`, which adds what the profile asks for and any credentials, runs the outgoing features and hands the message to the stack. [Outbound decorators](DUM-Customizing-Messages#outbound-decorators) run in the stack, as the message is sent.

## Features

`DumFeature` chains process messages before and after the core. `ServerAuthManager` and the encryption manager are features. Add your own with `addIncomingFeature`, `addOutgoingFeature` or `setOutgoingMessageInterceptor`, before processing starts.

## Lifetime

`Handled` objects register with the `HandleManager`, which issues the ids inside handles. That is how a handle can tell that its object is gone. Usages delete themselves through `DestroyUsage`, which defers the deletion until the current event has been handled. `shutdown` waits for the handle manager to be empty.

A dialog can hold several usages, for example a call plus the subscription created by a REFER. RFC 5057 describes the problems this causes.

![Usage class inheritance](images/DUM_Usage_Inheritance.png)

## Other documentation

Diagrams and state machine sources are in [`resip/dum/doc`](https://github.com/resiprocate/resiprocate/tree/master/resip/dum/doc).

---
_Checked against the reSIProcate master branch, December 2026._
