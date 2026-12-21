**`DialogUsageManager` and everything it owns are not thread safe.** Call them from one thread. Handler callbacks run on the thread that calls `process`.

## Recommended: a stack thread and a DUM thread

This is what [`basicClient`](https://github.com/resiprocate/resiprocate/blob/master/resip/dum/test/basicClientUserAgent.cxx) does: the stack runs in an `EventStackThread`, and your thread runs DUM.

```cpp
std::unique_ptr<resip::FdPollGrp> pollGrp(resip::FdPollGrp::create());
resip::EventThreadInterruptor interruptor(*pollGrp);
resip::SipStack stack(nullptr, resip::DnsStub::EmptyNameserverList, &interruptor,
                      false, nullptr, nullptr, pollGrp.get());
resip::EventStackThread stackThread(stack, interruptor, *pollGrp);
resip::DialogUsageManager dum(stack);
// ... configure ...
stack.run();
stackThread.run();

while (running)
{
   dum.process(100);
}

stackThread.shutdown();
stackThread.join();
```

The interruptor wakes the stack thread as soon as DUM has something to send.

## Everything in one thread

The simplest programs, tests especially, can run the stack and DUM in the same loop. Do not start the stack's thread:

```cpp
while (running)
{
   stack.process(10);        // wait up to 10 ms for network events
   while (dum.process()) {}  // then handle everything queued for DUM
}
```

## DUM in its own thread

`DumThread` runs the DUM process loop for you: construct it with the DUM, then `run`, and later `shutdown` and `join`. Callbacks then run on that thread, and the rest of your application must reach DUM as below. [`repro`](https://github.com/resiprocate/resiprocate/blob/master/repro/ReproRunner.cxx) uses it.

## Calling DUM from another thread

Post the work to the DUM thread.

Several classes have `...Command` methods that do this, for example `provideOfferCommand`, `endCommand` and `acceptCommand` on sessions, and `AppDialogSet::endCommand`. `DialogUsageManager::sendCommand` sends a request you built; building it with a `make...` method is **not** safe from another thread.

For anything else, write a `DumCommand`:

```cpp
class PlaceCall : public resip::DumCommandAdapter
{
   public:
      PlaceCall(resip::DialogUsageManager& dum, const resip::NameAddr& target)
         : mDum(dum), mTarget(target) {}
      void executeCommand() override
      {
         mDum.send(mDum.makeInviteSession(mTarget, nullptr));   // no offer
      }
      EncodeStream& encodeBrief(EncodeStream& strm) const override { return strm << "PlaceCall"; }
   private:
      resip::DialogUsageManager& mDum;
      resip::NameAddr mTarget;
};

dum.post(new PlaceCall(dum, target));   // DUM takes ownership
```

`DumCommandAdapter` does not implement `clone`. A command you give to `dum.post` does not need it; one you post with a delay through the stack does.

For delayed commands, see [Timers](DUM-Application-Lifecycle#timers).

## Sending your own messages to DUM

A `DumCommand` carries the code to run. If the sender should not depend on DUM, send plain data instead: derive from `ExternalMessageBase`, post it in the same way, and register an `ExternalMessageHandler` to receive it on the DUM thread.

```cpp
class CallRequest : public resip::ExternalMessageBase
{
   public:
      CallRequest(const resip::NameAddr& target) : mTarget(target) {}
      resip::Message* clone() const override { return new CallRequest(*this); }
      std::ostream& encode(std::ostream& strm) const override { return strm << "CallRequest " << mTarget; }
      std::ostream& encodeBrief(std::ostream& strm) const override { return encode(strm); }

      resip::NameAddr mTarget;
};

class Requests : public resip::ExternalMessageHandler
{
   public:
      void onMessage(resip::ExternalMessageBase* message, bool& handled) override
      {
         if (auto* request = dynamic_cast<CallRequest*>(message))
         {
            // place the call to request->mTarget
            handled = true;      // no other handler sees it
         }
      }
};

dum.addExternalMessageHandler(&requests);
dum.post(new CallRequest(target));        // from any thread
```

DUM deletes the message afterwards.

## Alternative: a lock

`process` accepts a `Mutex` or `RecursiveMutex` that it holds while handling an event. If every other DUM call takes the same lock, you can call DUM directly from other threads.

---
_Checked against the reSIProcate master branch, December 2026._
