Handlers are installed per event package, such as `presence` or `message-summary`.

## Subscribing

```cpp
master->addSupportedMethod(resip::NOTIFY);
master->addSupportedMimeType(resip::NOTIFY, resip::Mime("application", "pidf+xml"));
dum.addClientSubscriptionHandler("presence", &handler);

dum.send(dum.makeSubscription(target, "presence"));
```

NOTIFYs arrive as `onUpdatePending`, `onUpdateActive` or `onUpdateExtension`, by subscription state. You must answer each:

```cpp
void onUpdateActive(resip::ClientSubscriptionHandle h,
                    const resip::SipMessage& notify, bool outOfOrder) override
{
   h->acceptUpdate();
   // use notify.getContents()
}
```

DUM refreshes the subscription. `onTerminated` reports its end; its message pointer can be null. `onRequestRetry` works as for [registrations](DUM-Registration-and-Authentication#registering). Call `end` to unsubscribe.

## Accepting subscriptions

```cpp
master->addSupportedMethod(resip::SUBSCRIBE);
dum.addServerSubscriptionHandler("presence", &handler);
```

In `onNewSubscription`:

```cpp
h->send(h->accept(200));           // or h->send(h->reject(403))
h->setSubscriptionState(resip::Active);
h->send(h->update(&document));     // NOTIFY
```

Call `update` and `send` whenever the state changes, and `end(reason)` to finish. `ServerSubscriptionHandler::getSupportedMimeTypes`, `getDefaultExpires` and related methods say what you accept.

`DialogUsageManager::applyToServerSubscriptions` runs a function on each subscription for one address of record and event.

## Publishing

```cpp
dum.addClientPublicationHandler("presence", &handler);
dum.send(dum.makePublication(target, document, "presence", 3600));
```

Use the handle from `onSuccess` to `update`, `refresh` or `end`. DUM refreshes it.

## Accepting publications

Add PUBLISH to the supported methods, install a `ServerPublicationHandler`, and call `accept` or `reject` in `onInitial`, `onRefresh` and `onUpdate`.

---
_Checked against the reSIProcate master branch, December 2026._
