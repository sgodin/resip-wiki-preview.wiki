| Specification | Covers |
|---|---|
| [RFC 6665](https://www.rfc-editor.org/rfc/rfc6665) | SUBSCRIBE, NOTIFY and event packages |
| [RFC 3903](https://www.rfc-editor.org/rfc/rfc3903) | PUBLISH |
| [RFC 3856](https://www.rfc-editor.org/rfc/rfc3856), [RFC 3863](https://www.rfc-editor.org/rfc/rfc3863) | The `presence` package and the PIDF document |
| [RFC 3842](https://www.rfc-editor.org/rfc/rfc3842) | The `message-summary` (voicemail waiting) package |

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

### Subscription lifetimes

Override these on your `ServerSubscriptionHandler` to set what you grant:

| Methods | Effect on a SUBSCRIBE |
|---|---|
| `hasDefaultExpires`, `getDefaultExpires` | Used when there is no `Expires` header. **Without a default, such a request is rejected with 400**, and there is none unless you supply it |
| `hasMinExpires`, `getMinExpires` | A shorter time is rejected with 423 |
| `hasMaxExpires`, `getMaxExpires` | A longer time is cut to this |

```cpp
bool hasDefaultExpires() const override { return true; }
uint32_t getDefaultExpires() const override { return 3600; }
bool hasMaxExpires() const override { return true; }
uint32_t getMaxExpires() const override { return 7200; }
```

For any other rule, override `getExpires`.

## Publishing

```cpp
dum.addClientPublicationHandler("presence", &handler);
dum.send(dum.makePublication(target, document, "presence", 3600));
```

Use the handle from `onSuccess` to `update`, `refresh` or `end`. DUM refreshes it.

## Accepting publications

```cpp
master->addSupportedMethod(resip::PUBLISH);
master->addSupportedMimeType(resip::PUBLISH, resip::Mime("application", "pidf+xml"));
dum.addServerPublicationHandler("presence", &handler);
```

A PUBLISH creates a `ServerPublication`, identified by an entity tag (ETag) that the publisher quotes in later requests.

| Callback | When | What to do |
|---|---|---|
| `onInitial` | First PUBLISH of a document | Check it, then accept or reject |
| `onUpdate` | New body for an existing publication | The same |
| `onRefresh` | Publisher extends the lifetime, no body | Accept or reject |
| `onRemoved` | Publisher withdraws it (`Expires: 0`) | Nothing: DUM sends the 200 |
| `onExpired` | Not refreshed in time | Nothing |

For the first three, answer on the handle. As with subscriptions, `accept` only builds the response; `send` sends it:

```cpp
void onInitial(resip::ServerPublicationHandle h, const resip::Data& etag,
               const resip::SipMessage& publish, const resip::Contents* contents,
               const resip::SecurityAttributes* attrs, uint32_t expires) override
{
   if (!contents)
   {
      h->send(h->reject(400));
      return;
   }
   // store or check the document
   h->send(h->accept(200));
}
```

DUM adds the ETag, runs the expiry timer and answers 412 to an unknown ETag. To change the lifetime you grant, set the `Expires` header of the response before sending it.

### Passing publications on to subscribers

When you accept a new or changed document, DUM calls `onPublished` on the `ServerSubscriptionHandler` for each subscription with the same event and address of record. Send the NOTIFY there:

```cpp
void onPublished(resip::ServerSubscriptionHandle subscription,
                 resip::ServerPublicationHandle publication,
                 const resip::Contents* contents,
                 const resip::SecurityAttributes* attrs) override
{
   if (contents)
   {
      subscription->send(subscription->update(contents));
   }
}
```

To keep documents beyond the life of a publication object, for instance to give new subscribers the current state or to share it between servers, install a `PublicationPersistenceManager` with `setPublicationPersistenceManager`. `InMemorySyncPubDb` in DUM is an implementation.

---
_Checked against the reSIProcate master branch, December 2026._
