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

**What the columns are.** The `--thread-type` option of `testStack` selects how the stacks and the test are scheduled:

| Column | Threads | How the stack waits for work |
|---|---|---|
| `common` | One thread runs both stacks and the test | A single `select` over the sockets of both stacks, which is woken when either side has something to do |
| `intr` | Each stack has its own thread (`InterruptableStackThread`, the older style) | Every time round the loop the thread asks the stack and every transport to add their sockets to a new `FdSet`, calls `select`, then gives the result back to the stack, which offers it to every transport and connection to see if it has work |
| `fdset` | Each stack has its own thread (`EventStackThread`, the current style) | The same `select` system call, but through a poll group (`FdPollGrp`) that keeps the registered sockets between calls, copies its saved set instead of rebuilding it, and calls back only the sockets that are ready |
| `epoll` | As `fdset` | The same poll group, with the Linux `epoll` system call in place of `select` |

So `intr` and `fdset` both wait with `select`, and the real difference is the bookkeeping around it. `intr` rebuilds and re-walks the whole set on every pass, which costs time in proportion to the number of transports and connections. `fdset` and `epoll` register a socket once and are told about the ones that are ready. `epoll` additionally avoids the `select` limit of 1,024 sockets per process and the linear scan of the set inside the kernel, which is why only it survives large counts. In `common` and `intr`, a thread also needs a `SelectInterruptor` (a socket pair) to be woken when the other side posts work; `fdset` and `epoll` use an equivalent in the poll group. New code should use `EventStackThread`, which is the `fdset` and `epoll` column; `intr` is kept for comparison, and the test itself calls it obsolete.

**Linux, UDP, transactions per second**

| Ports | `common` | `intr` | `fdset` | `epoll` |
|---|---|---|---|---|
| 1 | 16,100 | 19,500 | 22,600 | 23,200 |
| 100 | 16,000 | 25,000 | n/a | 25,100 |
| 1,000 | | | | 9,100 |
| 5,000 | | | | 1,100 |
| 10,000 | | | | 456 |

**Linux, TCP, transactions per second**

| Ports | `common` | `intr` | `fdset` | `epoll` |
|---|---|---|---|---|
| 1 | 23,800 | 39,000 | 39,300 | 39,200 |
| 100 | 17,100 | 32,100 | n/a | 29,900 |
| 1,000 | | | | 8,544 |
| 5,000 | | | | 994 |
| 10,000 | | | | 411 |

* A port count is the number of listening ports on each of the two stacks. Each port has both a UDP and a TCP transport, so 10,000 ports is 40,000 sockets before any connections, and the TCP runs add a connection per port in use. Blank cells were not run, because `select` cannot handle them.
* The `select`-based loops cannot handle 100 ports (`n/a`), because `select` limits the number of sockets.
* The rate falls quickly with the number of ports: about 25,000 transactions a second at 100 ports, 9,000 at 1,000 and 1,100 at 5,000 for UDP. If you need thousands of listening sockets, expect to be well below the single-port rate.
* With one port, the differences between loops are modest. `common` is slower because a single thread does everything; the others are within noise of each other. Use `epoll` (or `kqueue`) when you have many sockets or connections.
* The large TCP and UDP counts need the open file limit raised well above the default (about 280,000 descriptors are estimated for 10,000 ports, and `ulimit -n 1000000` was used), and ports that nothing else on the machine is using. With the limit at 65,536, the 5,000-port TCP run stalled after about 2,800 transactions and never finished. The 10,000-port runs were done in a clean network namespace, because the test binds about 40,000 consecutive ports.

**Why many ports are slow.** At 5,000 UDP ports the test used 12.2 seconds of user CPU and 1.1 seconds of system time for 5,000 transactions (two busy threads), and at 1,000 ports 1.1 and 0.3 seconds. The time is in the stack, not in the kernel or in WSL, and a sample of stack traces taken while it ran shows it in the same places every time: `TransportSelector::getTimeTillNextProcessMS`, `TransportSelector::process` and `InternalTransport::hasDataToSend`, with a lock taken on each. Each pass of the event loop visits every transport, whether or not it has anything to do, so the cost of a transaction grows with the number of transports even when the poll group only reports the sockets that are ready. A configuration with a few transports does not notice it.

**Windows.** The same laptop, Windows 11, Release build with Visual Studio 2022, same test settings. Before the source-interface change described below, every combination gave about 185 transactions per second, whatever the transport, loop or window. The cause was not the event loop or the network: for every message the stack asked Windows for the interface a destination is reached through, using the IP Helper functions, and on this machine (seven adapters with VPN, WSL and container interfaces) that took about 3.5 ms. The Linux code uses a connected UDP socket for the same answer, which takes microseconds. Windows now tries that first (`TransportSelector::lookupRouteSource`) and falls back to IP Helper if it fails; on Windows 11 it returned the same address as the system's route lookup in every case tried. The figures are transactions per second after the change. The loop called `event` is the poll group the stack picks on Windows, which uses `WSAPoll` and has no 64-socket limit like `select`.

| Transport | Ports | `common` | `intr` | `fdset` | `event` |
|---|---|---|---|---|---|
| UDP | 1 | 6,716 | 11,871 | 12,413 | 12,538 |
| UDP | 100 | n/a | n/a | n/a | 14,376 |
| UDP | 1,000 | | | | 1,716 |
| TCP | 1 | 10,917 | 24,378 | 23,585 | 21,150 |
| TCP | 100 | n/a | n/a | n/a | 12,008 |
| TCP | 1,000 | | | | 970 |

The `select`-based loops (`common`, `intr` and `fdset`) cannot handle 100 ports, as on Linux. Compared with Linux on the same machine, one port is about half the rate for UDP and about two thirds for TCP, and large port counts fall off in the same way. Single runs, 50,000 registrations each, within about 10%.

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
