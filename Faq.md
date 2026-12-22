# FAQ

Answers to questions that come up often on the mailing lists. They apply to the stack and to DUM.

## Nothing is happening, or all I receive is 503

You have not added any transports. The stack cannot send or receive until you call `SipStack::addTransport` (see [Your first stack program](First-Stack-Program)). With DUM, add them to the stack before you start `process`.

## Why does `addTransport` throw?

It throws `Transport::Exception` if the transport cannot be created or bound. The usual cause is a port that is already in use. Other causes are an interface that is not an IP address, and TLS asked for in a build without OpenSSL. See [Stack exceptions](Stack-Exceptions).

## My application fails at random

Check the threading rules first. The stack and DUM can be run from more than one thread, but each object has rules about which. See [DUM threading](DUM-Threading) and [Threading and event loop](Threading-and-Event-Loop). Most such problems are a handler, or something it started, used from the wrong thread.

## How do I turn a `NameAddr` or `Uri` into a `Data`?

`Data::from` works on anything that can be written to a stream:

```cpp
resip::NameAddr na;
resip::Data d = resip::Data::from(na);
```

## Why does `dynamic_cast<MyContents*>(message.getContents())` return null?

There are three reasons:

1. The message has no body.
2. It has a body of a different MIME type than the class you cast to.
3. It has a body of the type you want, but the header for that class was not included in the file with the cast. Each body class registers itself with the factory when its header is included. Without that, the body arrives as the default type. Include the header (for example `resip/stack/SdpContents.hxx`).

See [SIP messages and bodies](SIP-Messages-and-Bodies#bodies).

## Reading a header threw an exception

Headers are parsed when you first read them, so a bad header from the network surfaces as `ParseException` in your code, not when the message arrives. Check with `message.exists(h_X)` and `isWellFormed()`, or catch `BaseException` around the reads. See [Stack exceptions](Stack-Exceptions). Reading a missing header from a `const` message throws `SipMessage::Exception`, while a non-const message creates it.

## I need the stack in one thread. What is the loop?

Call `SipStack::process(timeoutMs)` repeatedly from your own thread. It waits up to `timeoutMs` for network activity, does whatever work is ready (timers, queued messages) and returns whether it did any. It returns sooner when there is work waiting. To be woken early when your own code adds work, give the stack's `FdPollGrp` (`getPollGrp()`) a `SelectInterruptor` and call `interrupt()`. `getTimeTillNextProcessMS()` tells you how long you could wait at most. The older `buildFdSet`, `select`, `process(FdSet&)` sequence still exists and is deprecated. The other options, including `EventStackThread`, are in [Threading and event loop](Threading-and-Event-Loop).

## In DUM I end a client INVITE session and nothing is cancelled

`makeInviteSession` returns a `std::shared_ptr<SipMessage>`. Pass that same pointer to `DialogUsageManager::send`. DUM keeps its own record of the request, and it changes it (the `Via` branch among other things) as it sends. If you send a copy, DUM's record is out of date, and a later CANCEL is built from the wrong data.

```cpp
std::shared_ptr<resip::SipMessage> invite = dum.makeInviteSession(target, &offer, appDialogSet);
dum.send(invite);   // the same object, not a copy
```

## Where do I report a problem or ask a question?

Use the mailing lists and the issue tracker linked from the sidebar. See [Support options](Paid-Support-Options) for paid help.
