An application with more than one call, or more than one subscription, needs to know which one each callback is about. DUM's answer is the `AppDialogSet`: a class you derive from, holding your state for one [dialog set](DUM-Overview#concepts). DUM attaches it to every usage in that set.

This is the pattern [`basicClient`](https://github.com/resiprocate/resiprocate/blob/master/resip/dum/test/basicClientUserAgent.cxx) uses, and the recommended way to structure a DUM application.

## One object per call

```cpp
class Call : public resip::AppDialogSet
{
   public:
      Call(resip::DialogUsageManager& dum) : resip::AppDialogSet(dum) {}

      void onNewSession(resip::ServerInviteSessionHandle h, const resip::SipMessage& msg);
      void onOffer(resip::InviteSessionHandle h, const resip::SdpContents& offer);
      // ... one method per callback you care about
   private:
      resip::InviteSessionHandle mSession;
};
```

## Dispatching callbacks to it

Your one `InviteSessionHandler` becomes a thin dispatcher. Every handle gives you its `AppDialogSet`, so look it up and forward the call:

```cpp
void MyUserAgent::onOffer(resip::InviteSessionHandle h,
                          const resip::SipMessage& msg,
                          const resip::SdpContents& offer)
{
   dynamic_cast<Call*>(h->getAppDialogSet().get())->onOffer(h, offer);
}
```

No maps from Call-ID to state, and no searching: the state travels with the handle. The same works for subscription, registration and out-of-dialog handles. If some dialog sets are not `Call` objects, check the result of the `dynamic_cast` before using it.

## Creating the objects

**Outgoing:** create it yourself and pass it to the `make...` method.

```cpp
Call* call = new Call(dum);
dum.send(dum.makeInviteSession(target, &offer, call));
```

**Incoming:** DUM asks your `AppDialogSetFactory`.

```cpp
class CallFactory : public resip::AppDialogSetFactory
{
   public:
      resip::AppDialogSet* createAppDialogSet(resip::DialogUsageManager& dum,
                                              const resip::SipMessage& msg) override
      {
         if (msg.method() == resip::INVITE) return new Call(dum);
         return resip::AppDialogSetFactory::createAppDialogSet(dum, msg);
      }
};

dum.setAppDialogSetFactory(std::make_unique<CallFactory>());
```

## Ownership

DUM owns the object. It deletes it when the dialog set ends, so never delete it yourself and do not keep a plain pointer past that point. To track live calls, register in the constructor and unregister in the destructor, as `BasicClientCall` does. To end a call from outside, call `AppDialogSet::end`.

## Choosing a profile for incoming calls

Override `selectUASUserProfile` to say which [identity and settings](DUM-Profiles) an incoming request gets:

```cpp
std::shared_ptr<resip::UserProfile> selectUASUserProfile(const resip::SipMessage& msg) override;
```

## Per-dialog state

A forked request creates one dialog set with several dialogs. If each branch needs its own state, derive from `AppDialog` too and return it from `AppDialogSet::createAppDialog`. Reach it with `handle->getAppDialog()`. Most applications need only the `AppDialogSet`.

---
_Checked against the reSIProcate master branch, December 2026._
