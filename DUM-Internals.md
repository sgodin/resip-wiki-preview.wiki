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

## Features

`DumFeature` chains process messages before and after the core. `ServerAuthManager`, `IdentityHandler` and the encryption manager are features. Add your own with `addIncomingFeature`, `addOutgoingFeature` or `setOutgoingMessageInterceptor`, before processing starts.

## Lifetime

`Handled` objects register with the `HandleManager`, which issues the ids inside handles. That is how a handle can tell that its object is gone. Usages delete themselves through `DestroyUsage`, which defers the deletion until the current event has been handled. `shutdown` waits for the handle manager to be empty.

A dialog can hold several usages, for example a call plus the subscription created by a REFER. RFC 5057 describes the problems this causes.

![Usage class inheritance](images/DUM_Usage_Inheritance.png)

## Other documentation

Diagrams and state machine sources are in [`resip/dum/doc`](https://github.com/resiprocate/resiprocate/tree/master/resip/dum/doc).

---
_Checked against the reSIProcate master branch, December 2026._
