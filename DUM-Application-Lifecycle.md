## Setting up

Do these in order:

1. Create a `Security` object if you use TLS, DTLS or S/MIME (see [Certificates](Certificates)).
2. Create the `SipStack` and add its transports with `SipStack::addTransport`. `DialogUsageManager::addTransport` is deprecated.
3. Create the `DialogUsageManager`.
4. Create a `MasterProfile`, configure it, and call `setMasterProfile`. It can be set only once.
5. Install managers: `setClientAuthManager`, `setServerAuthManager`, `setKeepAliveManager`, `setRedirectManager`.
6. Install [handlers](DUM-Overview#handlers).
7. Install your [`AppDialogSetFactory`](DUM-Per-Call-State), if you have one.
8. Start the stack's thread and begin processing DUM.

The `DialogUsageManager` constructor takes an optional second argument, `createDefaultFeatures`, which is `false` by default. Passing `true` adds DUM's optional message processing: in builds with SSL, S/MIME encryption and signing of message bodies. It has nothing to do with TLS or DTLS transports: for those, give the `SipStack` a `Security` object (step 1) and add a TLS or DTLS transport.

See [Your first user agent](First-User-Agent) for all of this in code.

## Processing

DUM does nothing until you call `process`. Every handler callback runs inside that call, on your thread.

```cpp
while (running)
{
   dum.process(100);   // wait up to 100 ms for an event and handle one
}
```

`process()` with no argument does not wait; it handles one event and returns `true` if more are queued. See [Threading](DUM-Threading) for the alternatives.

## Timers

To run code on the DUM thread later, post a `DumCommand` through the stack. When the time comes, DUM calls `executeCommand`.

```cpp
class CallTimeout : public resip::DumCommandAdapter
{
   public:
      CallTimeout(resip::InviteSessionHandle call) : mCall(call) {}
      void executeCommand() override
      {
         if (mCall.isValid()) mCall->end();
      }
      resip::Message* clone() const override { return new CallTimeout(*this); }
      EncodeStream& encodeBrief(EncodeStream& strm) const override { return strm << "CallTimeout"; }
   private:
      resip::InviteSessionHandle mCall;
};

// in 30 seconds
stack.post(std::make_unique<CallTimeout>(call), 30, &dum);
```

Hold handles, not pointers, in a command: the call may be gone when it runs. `SipStack::postMS` takes milliseconds.

## Shutting down

1. End your usages: end calls and subscriptions, and end or remove registrations.
2. Call `dum.shutdown(&handler)`.
3. Keep calling `dum.process` until `DumShutdownHandler::onDumCanBeDeleted` is called.
4. Stop the stack thread, then destroy the DUM, then the stack.

```cpp
if (call.isValid()) call->end();
if (registration.isValid()) registration->end();
dum.shutdown(&shutdownHandler);
while (!shutdownHandler.done)
{
   dum.process(100);
}
```

DUM does not end your usages for you, and shutdown does not complete while any remain. If it hangs, run with debug logging and look for the usages DUM is waiting for.

`forceShutdown` does not wait. Calls are not hung up and registrations are not removed.

Destroying the DUM deletes any dialog sets left, which runs your `AppDialogSet` destructors. Anything those destructors use must still exist.

## Common mistakes

* Processing only one side: with no stack thread, your loop must call `stack.process` as well as `dum.process` (see [Threading](DUM-Threading#everything-in-one-thread))
* Calling DUM from more than one thread without protection (see [Threading](DUM-Threading))
* Copying a message returned by a `make...` method, instead of sending the pointer itself
* Expecting `InviteSession::end` to cancel every branch of a forked INVITE (see [Invite sessions](DUM-Invite-Sessions#ending-a-call))
* Not installing a transport: nothing is sent, or requests fail with 503

---
_Checked against the reSIProcate master branch, December 2026._
