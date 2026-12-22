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

## Measured rates

The old wiki had a 2011 table of `testStack` rates on Linux for several event loops. It is not repeated here, because its hardware, kernel and build no longer exist. These are current numbers from `testStack`, run by hand on one machine: Windows 11, 8 logical processors, Release build (Visual Studio 2022), loopback, one port, registrations through two stacks in one process (`--num-runs=3000`, `--window-size=100` unless noted):

| Run | Transactions per second |
|---|---|
| UDP, `--thread-type=common` | 181 |
| UDP, `--thread-type=intr` | 193 |
| UDP, `--thread-type=fdset` | 195 |
| UDP, `--thread-type=poll` | 137 (183 over 20,000 runs) |
| TCP, `--thread-type=fdset` | 183 |
| UDP, `fdset`, window 10 / 1000 | 196 / 106 |

Read these with care. Every configuration lands near 185 per second, whatever the loop, protocol or window, which is a rate set by something other than the stack's own cost: on this Windows machine each transaction takes about 5 ms, and a Linux run of the same test is the better guide to what the stack can do. Treat the table as a record that the test passes and the loops agree with each other. To produce your own, run `testStack` on the target machine with the options in `testStackFlavors.py`, which sweeps protocol, port count and loop type and writes a CSV.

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
