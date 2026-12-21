# Performance

Measure before and after any change. `resip/stack/test/testStack` runs two stacks against each other and reports a transaction rate; its options include the protocol (`--protocol`), the number of ports (`--numports`), the window (`--window-size`), `--invite`, the thread and poll model (`--thread-type`), transport flags (`--tf`) and `--use-congestion-manager`. `testStackFlavors.py` runs it over a set of combinations. Treat differences under about 10% as noise, and remember that a real application does work that this test does not.

## What usually matters

**Event loop.** Use `EventStackThread` with the `"event"` poll group. `select` limits the number of sockets and slows as it grows; see [Threading and event loop](Threading-and-Event-Loop).

**Logging.** Keep the level at `Info` or above in production. `Debug` and `Stack` format whole messages. Turn on asynchronous logging ([rutil](rutil-Overview#logging)) if writing the log could stall the threads.

**Do not block.** Database queries and other slow work in the thread that reads your TU's queue delay every message behind them. Hand them to worker threads and post the result back.

**DNS.** Lookups are asynchronous and cached. For short TTLs, consider `setDnsCacheTTL` ([DNS and ENUM](DNS-and-ENUM#the-cache)).

**Threads.** `SipStack::run` and `RESIP_TRANSPORT_FLAG_OWNTHREAD` spread the work over more threads. That helps some loads and not others, because the threads pass messages to each other through locked queues.

**Transport flags.** `RESIP_TRANSPORT_FLAG_RXALL`, `TXALL` and `TXNOW` change how eagerly a transport reads and writes. Try them with your load.

**Memory.** A parsed `SipMessage` uses much more memory than its encoded form, and a busy server holds many. An allocator such as tcmalloc or jemalloc is an easy experiment.

## Overload: the congestion manager

Without one, queues grow without limit when work arrives faster than you can do it. A `CongestionManager` lets the stack refuse work instead:

```cpp
resip::GeneralCongestionManager congestion(resip::GeneralCongestionManager::WAIT_TIME, 200);
stack.registerTransactionUser(user);
stack.setCongestionManager(&congestion);   // before processing starts
```

It watches each queue by `SIZE`, `TIME_DEPTH` (age of the oldest item) or `WAIT_TIME` (expected time for a new item, recommended, in milliseconds), against the tolerance you give:

| Load relative to tolerance | Behaviour |
|---|---|
| Up to 80% | Normal |
| 80% to 100% | Refuse new work |
| Above 100% | Refuse everything not needed to avoid leaking state |

`updateFifoTolerances` adjusts one queue, and `logCurrentState` or `encodeCurrentState` report them. Register your TUs before `setCongestionManager`; a TU with queues of its own overrides `setCongestionManager` to register them too. The manager must outlive the stack's use of it.

## Statistics

The stack counts messages and retransmissions and logs a summary periodically. `setStatisticsInterval` sets how often, `pollStatistics` asks for one now, and `setExternalStatsHandler` delivers them to your code.
