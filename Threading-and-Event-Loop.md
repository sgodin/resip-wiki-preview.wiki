# Threading and event loop

The stack does no work unless something gives it cycles. You choose how.

`SipStack` is safe to call from other threads for sending and posting: the request is queued and the stack's thread is woken.

## A thread for the stack (usual)

`EventStackThread` runs one or more stacks in their own thread, using the best socket API of the platform. `EventStackSimpleMgr` sets one up in a few lines:

```cpp
resip::EventStackSimpleMgr eventMgr("event");
resip::SipStackOptions options;
eventMgr.setOptions(options);
resip::SipStack stack(options);
// add transports, register transaction users
eventMgr.getThread().addStack(stack);
eventMgr.getThread().run();
// ...
eventMgr.getThread().shutdown();
eventMgr.getThread().join();
```

The argument names the poll implementation:

| Name | Uses | Notes |
|---|---|---|
| `"event"` (or empty) | The best available | Recommended |
| `"epoll"` | `epoll` | Linux; many thousands of sockets |
| `"kqueue"` | `kqueue` | BSD and macOS |
| `"poll"` | `poll`/`WSAPoll` | Thousands of sockets |
| `"fdset"` | `select` | Everywhere, but limited by `FD_SETSIZE` (about 1000 sockets, 64 by default on Windows) |

`FdPollGrp::getImplList` returns those your build has.

To do your own work in that thread, derive from `EventStackThread` and override `afterProcess` and `getTimeTillNextProcessMS`.

## Your own loop

Call `process` with the longest time you are willing to wait:

```cpp
while (running)
{
   stack.process(25);
   // your work
}
```

It handles sockets, DNS, transactions and timers, and returns sooner when there is work. A message sent from another thread during the wait is picked up when the wait ends, unless something interrupts it: give the stack an `AsyncProcessHandler` (a `SelectInterruptor` registered with its poll group) for that.

To drive several stacks from one poll group, pass it in `SipStackOptions::mPollGrp`, then wait on it yourself for no longer than each stack's `getTimeTillNextProcessMS`, and call `processTimers`.

## Older interfaces

`StackThread`, `InterruptableStackThread`, `buildFdSet` and `process(FdSet&)` are deprecated. They are limited by `select`.

## More threads inside the stack

By default all of the stack runs in the thread that gives it cycles. `SipStack::run` additionally starts three threads, for DNS, the transaction layer and the transports:

```cpp
stack.run();
// still give the stack cycles (timers, statistics, shutdown)
// ...
stack.shutdownAndJoinThreads();
```

Call `run` before you start the thread that gives the stack cycles, not after. `run` creates the internal threads and, while doing so, switches the DNS resolver and the transports over to poll groups of their own and removes the transaction layer from the stack's interruptor. None of that is locked against a thread already running the stack, so starting your thread first is a data race. Every program in this wiki calls `run` first.

A single transport can also have a thread of its own: pass `RESIP_TRANSPORT_FLAG_OWNTHREAD` in the `transportFlags` of `addTransport`.

More threads do not always mean more throughput. Measure: see [Performance](Performance).

## Your transaction user's thread

The stack only queues messages for a TU. Your code takes them off `mFifo` in whatever thread you like, as in [Your first stack program](First-Stack-Program). For DUM, see [DUM threading](DUM-Threading).

To send yourself a message later, use `SipStack::post` or `postMS` with an `ApplicationMessage` and your TU.

## Shutting down

1. `requestTransactionUserShutdown(tu)` if you want the TU to stop receiving connection and keepalive events.
2. `unregisterTransactionUser(tu)`, and keep processing the TU's queue until `TransactionUserMessage::TransactionUserRemoved` arrives.
3. `SipStack::shutdown` to stop new transactions and let the existing ones finish.
4. `shutdownAndJoinThreads` if you called `run`, then stop and join your stack thread.

Do steps 1 and 2 before `shutdownAndJoinThreads`: the transaction controller has to be running to handle them.

`SipStack::onReload` rereads files such as certificates, for use from a `SIGHUP` handler's main loop.
