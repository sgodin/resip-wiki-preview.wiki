An application with more than one call, or more than one subscription, needs to know which one each callback is about. DUM's answer is the `AppDialogSet`: a class you derive from, holding your state for one [dialog set](DUM-Overview#concepts). DUM attaches it to every usage in that set.

This is the pattern [`basicClient`](https://github.com/resiprocate/resiprocate/blob/master/resip/dum/test/basicClientUserAgent.cxx) uses, and the recommended way to structure a DUM application.

## One object per call

```cpp
class Call : public resip::AppDialogSet
{
   public:
      Call(MyUserAgent& userAgent);

      void onNewSession(resip::ServerInviteSessionHandle h, const resip::SipMessage& msg);
      void onOffer(resip::InviteSessionHandle h, const resip::SdpContents& offer);
      // ... one method per callback you care about
   private:
      MyUserAgent& mUserAgent;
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
Call* call = new Call(*this);      // in a MyUserAgent method
dum.send(dum.makeInviteSession(target, &offer, call));
```

**Incoming:** DUM asks your `AppDialogSetFactory`.

```cpp
class CallFactory : public resip::AppDialogSetFactory
{
   public:
      CallFactory(MyUserAgent& userAgent) : mUserAgent(userAgent) {}
      resip::AppDialogSet* createAppDialogSet(resip::DialogUsageManager& dum,
                                              const resip::SipMessage& msg) override
      {
         if (msg.method() == resip::INVITE) return new Call(mUserAgent);
         return resip::AppDialogSetFactory::createAppDialogSet(dum, msg);
      }
   private:
      MyUserAgent& mUserAgent;
};

dum.setAppDialogSetFactory(std::make_unique<CallFactory>(userAgent));
```

## Ownership

DUM owns every `AppDialogSet`, including the ones you create with `new`. It deletes the object when the dialog set ends, for example after the call is hung up or fails. So never delete it yourself.

That raises a question: how do you find your calls again, to list them or hang them all up, without holding a pointer to a deleted object? Let each object add itself to a list when it is constructed and take itself off when it is destroyed. The list then holds exactly the calls that still exist. `basicClient` does this.

```cpp
class MyUserAgent
{
   public:
      void registerCall(Call* call)   { mCalls.insert(call); }
      void unregisterCall(Call* call) { mCalls.erase(call); }

      // Call on the DUM thread only
      void endAllCalls()
      {
         std::set<Call*> calls = mCalls;   // iterate a copy: ending a call changes the set
         for (Call* call : calls) call->end();
      }
   private:
      std::set<Call*> mCalls;
};

Call::Call(MyUserAgent& userAgent) :
   resip::AppDialogSet(userAgent.dum()),
   mUserAgent(userAgent)
{
   mUserAgent.registerCall(this);
}

Call::~Call()
{
   mUserAgent.unregisterCall(this);
}
```

`registerCall`, `unregisterCall` and `endAllCalls` all run on the DUM thread and the set has no lock. From another thread, post a command that calls `endAllCalls` (see [Threading](DUM-Threading#calling-dum-from-another-thread)).

`AppDialogSet::end` ends everything in the dialog set, and cancels a call that has not been answered. Destroying the DUM runs these destructors too, so the `MyUserAgent` must outlive it.

## Choosing a profile for incoming calls

With more than one account, DUM has to know which [profile](DUM-Profiles) an incoming request belongs to, for its credentials, identity and settings. Override `selectUASUserProfile`; DUM calls it after your factory has created the object.

```cpp
std::shared_ptr<resip::UserProfile> Call::selectUASUserProfile(const resip::SipMessage& msg)
{
   return mUserAgent.profileFor(msg);
}
```

The lookup itself is up to you. This one tries the most reliable evidence first, assuming you keep a list of accounts, each with its profile and registration handle:

```cpp
std::shared_ptr<resip::UserProfile> MyUserAgent::profileFor(const resip::SipMessage& msg)
{
   // 1. It arrived over the connection that an account registered on (client outbound)
   const resip::Tuple& source = msg.getSource();
   for (const Account& account : mAccounts)
   {
      const resip::Tuple& flow = account.profile->getClientOutboundFlowTuple();
      if (source.getFlowKey() != 0 && flow.getFlowKey() == source.getFlowKey() &&
          flow.getType() == source.getType())
      {
         return account.profile;
      }
   }

   // 2. The Request-URI is a Contact that an account registered
   const resip::Uri& requestUri = msg.header(resip::h_RequestLine).uri();
   for (Account& account : mAccounts)
   {
      if (!account.registration.isValid()) continue;
      for (const resip::NameAddr& contact : account.registration->myContacts())
      {
         if (contact.uri() == requestUri) return account.profile;
      }
   }

   // 3. The To header is an account's address of record
   const resip::Data toAor = msg.header(resip::h_To).uri().getAor();
   for (const Account& account : mAccounts)
   {
      if (resip::isEqualNoCase(toAor, account.profile->getDefaultFrom().uri().getAor()))
      {
         return account.profile;
      }
   }

   // 4. Nothing matched
   return mMasterProfile;
}
```

The first two matter when the same address of record is registered through two proxies, or when a proxy rewrites To. Only dialog sets created by your class use this method: if your factory returns the default `AppDialogSet` for other methods, those requests get the master profile.

## Per-dialog state

A forked request creates one dialog set with several dialogs, all served by the same `AppDialogSet`. [Invite sessions](DUM-Invite-Sessions#forking) shows how to handle that. If each branch also needs its own state, derive from `AppDialog` too and return it from `AppDialogSet::createAppDialog`. Reach it with `handle->getAppDialog()`. Most applications need only the `AppDialogSet`.

For an incoming request, if the data is not known when the object is created, store it later, for example in `onNewSession`.

---
_Checked against the reSIProcate master branch, December 2026._
