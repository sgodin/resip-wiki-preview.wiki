## Setting up

Do these in order:

1. Create a `Security` object if you use TLS, DTLS or S/MIME (see [Security and TLS](Security-and-TLS)).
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

## Errors and exceptions

Failures on the network are reported through callbacks. Exceptions mean that the application asked for something that cannot be done. All derive from `resip::BaseException`.

| Exception | Typical cause |
|---|---|
| `HandleException` | Using a handle whose object is gone, or that was never set |
| `UsageUseException`, `DialogUsage::Exception` | A call that the usage's state does not allow, such as a second offer while one is outstanding |
| `DialogUsageManager::Exception` | A `make...` method without the handler or setting it needs |
| `DumException` | Other misuse inside DUM |

Where an exception goes if you let one out of your code:

| Thrown from | Result |
|---|---|
| A call you make outside a callback | You catch it |
| A callback for a received message | DUM catches and logs it. The message is left partly handled. A new request is answered 400, and an outgoing call that is being set up is ended |
| A `DumCommand` or a timer, with your own process loop | It comes out of `dum.process` |
| The same, with `DumThread` | Caught and logged |
| A `DumFeature` | Not allowed: a feature must not throw |

Do not let exceptions leave callbacks. Check `isValid` before using a stored handle, and catch around anything that depends on the state of a usage:

```cpp
try
{
   call->provideOffer(offer);
}
catch (const resip::BaseException& e)
{
   // not now: try again after the current offer is answered
}
```

## Common mistakes

* Processing only one side: with no stack thread, your loop must call `stack.process` as well as `dum.process` (see [Threading](DUM-Threading#everything-in-one-thread))
* Calling DUM from more than one thread without protection (see [Threading](DUM-Threading))
* Copying a message returned by a `make...` method, instead of sending the pointer itself
* Expecting `InviteSession::end` to cancel every branch of a forked INVITE (see [Invite sessions](DUM-Invite-Sessions#ending-a-call))
* Not installing a transport: nothing is sent, or requests fail with 503

---
_Checked against the reSIProcate master branch, December 2026._
