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

The old wiki had a 2011 table of `testStack` rates on Linux for several event loops. It is not repeated here, because its hardware and kernel are long gone. These are current numbers.

**Setup.** `testStack` runs two stacks in one process and sends registrations from one to the other over loopback. All runs were on one laptop: Intel Core i7-1165G7 (4 cores, 8 threads), 2.8 GHz. Linux is Ubuntu 22.04 under WSL2 (kernel 6.6), g++ 11, Release (`-O3`). 50,000 registrations per run, the default window of 100, `--bind=127.0.0.1`. Each figure is a single run, and repeated runs differ by about 10%.

**Linux, transactions per second**

| Transport | Ports | `common` | `intr` | `fdset` | `epoll` |
|---|---|---|---|---|---|
| UDP | 1 | 16,100 | 19,500 | 22,600 | 23,200 |
| UDP | 100 | 16,000 | 25,000 | n/a | 25,100 |
| UDP | 1,000 | | | | 9,100 |
| UDP | 5,000 | | | | 1,100 |
| TCP | 1 | 23,800 | 39,000 | 39,300 | 39,200 |
| TCP | 100 | 17,100 | 32,100 | n/a | 29,900 |

* `common` is one thread for both stacks and the test, `intr` and `fdset` give each stack its own thread with a `select`-based loop, and `epoll` its own thread with the `epoll` loop ([Threading and event loop](Threading-and-Event-Loop)). Run `testStack --help` for the list.
* The `select`-based loop cannot handle 100 ports, because `select` limits the number of sockets. This is the reason to use `epoll` for large numbers of transports.
* Throughput falls fast above a thousand ports. A run with 10,000 ports did not finish in three minutes.
* Between loops, with one port, the differences are modest. Use `epoll` (or `kqueue`) when you have many sockets or connections, and do not expect a big gain on one port.

**Windows.** The same laptop, Windows 11, Release build with Visual Studio 2022, gives about 185 transactions per second for every combination of transport, loop and window: about 100 times slower than Linux, and unrelated to loop type. The cause is not the event loop. For each message it sends, the Windows build asks the operating system which local address to use (`WinCompat::determineSourceInterface`), and on this machine that call takes about 3.5 ms (it reads the table of local addresses, which here includes several virtual adapters for VPN, WSL and containers). That accounts for most of the 5 ms each transaction takes, and because the stack sends from a single thread, a faster loop does not help. A machine with fewer adapters will do better, but this lookup is the limit on Windows today, and the Linux table is the better guide to what the stack can do.

To produce your own numbers, run `testStack` on the target machine with the options in `testStackFlavors.py`, which sweeps protocol, port count and loop type and writes a CSV (it is a Python 2 script and needs small changes to run under Python 3).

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
