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

**Setup.** `testStack` runs two stacks in one process and sends registrations from one to the other over loopback. All runs were on one laptop: Intel Core i7-1165G7 (4 cores, 8 threads), 2.8 GHz. Linux is Ubuntu 22.04 under WSL2 (kernel 6.6), g++ 11, Release (`-O3`). 50,000 registrations per run, the default window of 100, `--bind=127.0.0.1`. Each figure in the first two tables is a single run, and repeated runs differ by about 10%.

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

**Linux, TCP, transactions per second**

| Ports | `common` | `intr` | `fdset` | `epoll` |
|---|---|---|---|---|
| 1 | 23,800 | 39,000 | 39,300 | 39,200 |
| 100 | 17,100 | 32,100 | n/a | 29,900 |

* A port count is the number of listening ports on each of the two stacks. Each port has both a UDP and a TCP transport in each stack, so 10,000 ports is 40,000 sockets before any connections.
* The `select`-based loops cannot handle 100 ports (`n/a`), because `select` limits the number of sockets. Counts of 1,000 and more are in the next section, for `epoll` only.
* With one port, the differences between loops are modest. `common` is slower because a single thread does everything; the others are within noise of each other. Use `epoll` (or `kqueue`) when you have many sockets or connections.

**Thousands of ports.** A separate set of runs measured how the rate falls as ports are added, with the stack as it was on master (commit e8578aa53) and with a change that stops each pass of the event loop visiting transports that have nothing to do. The change is not in a release yet, so treat the "Fixed" column as what to expect once it is. All figures come from one method: `epoll`, 10,000 registrations per run, the median of three runs (lowest to highest in brackets), builds run back to back, a fresh network namespace for each run and `ulimit -n 1000000`.

| | Ports | Master | With the change |
|---|---:|---:|---:|
| UDP | 1 | 22,272 (20,920–22,676) | 22,988 (21,692–23,202) |
| UDP | 100 | 27,701 (24,752–28,818) | 27,322 (26,810–29,240) |
| UDP | 1,000 | 7,536 (7,418–8,460) | 26,738 (24,096–27,174) |
| UDP | 5,000 | 838 (708–847) | 25,575 (23,641–25,641) |
| UDP | 10,000 | 344 (287–360) | 22,075 (18,904–23,202) |
| TCP | 1 | 33,784 (29,940–34,602) | 32,154 (28,902–33,333) |
| TCP | 100 | 30,120 (25,063–31,153) | 30,960 (27,027–33,557) |
| TCP | 1,000 | 7,937 (6,443–8,482) | 23,585 (21,645–25,510) |
| TCP | 5,000 | 694 (548–708) | 15,773 (14,306–16,750) |
| TCP | 10,000 | 221 (196–222) | 11,001 (10,638–11,236) |

* With one or a hundred ports there is no measurable difference.
* On master the rate falls steeply with the number of transports, idle or not: about 28,000 a second at 100 UDP ports, 7,500 at 1,000, 840 at 5,000 and 340 at 10,000. With the change the UDP rate falls only from about 27,000 to 22,000 over the same range.
* TCP still drops at high port counts with the change (11,000 at 10,000 ports against 31,000 at 100). The likely reason is connection setup, since transactions rotate across the ports and so open a new connection to each; this was not profiled.
* The large counts need the open file limit raised well above the default (about 280,000 descriptors are estimated for 10,000 ports), and ports that nothing else on the machine is using; the 10,000-port runs bind about 40,000 consecutive ports, so use a clean network namespace. With the limit at 65,536, the 5,000-port TCP run stalled after about 2,800 transactions.
* Only `epoll` was measured. Connection garbage collection was off, which is the default.

**Why many ports were slow.** At 5,000 UDP ports the test used 12.2 seconds of user CPU and 1.1 seconds of system time for 5,000 transactions (two busy threads). The time was in the stack, not in the kernel or in WSL: a sample of stack traces taken while it ran showed it in `TransportSelector::getTimeTillNextProcessMS`, `TransportSelector::process` and `InternalTransport::hasDataToSend`, with a lock taken on each. Each pass of the event loop visited every transport, whether or not it had anything to do, so the cost of a transaction grew with the number of transports even though the poll group only reports the sockets that are ready. With the change, a transport asks to be processed when it has work, and the loop serves only those.

**Windows.** The same laptop, Windows 11, Release build with Visual Studio 2022, same test settings. Before the source-interface change described below, every combination gave about 185 transactions per second, whatever the transport, loop or window. The cause was not the event loop or the network: for every message the stack asked Windows for the interface a destination is reached through, using the IP Helper functions, and on this machine (seven adapters with VPN, WSL and container interfaces) that took about 3.5 ms. The Linux code uses a connected UDP socket for the same answer, which takes microseconds. Windows now tries that first (`TransportSelector::lookupRouteSource`) and falls back to IP Helper if it fails; on Windows 11 it returned the same address as the system's route lookup in every case tried. The figures are transactions per second after the change. The loop called `event` is the poll group the stack picks on Windows, which uses `WSAPoll` and has no 64-socket limit like `select`.

| Transport | Ports | `common` | `intr` | `fdset` | `event` | `event`, with the change |
|---|---|---|---|---|---|---|
| UDP | 1 | 6,716 | 11,871 | 12,413 | 12,538 | 12,072 |
| UDP | 100 | n/a | n/a | n/a | 14,376 | 13,416 |
| UDP | 1,000 | | | | 1,716 | 2,185 |
| UDP | 5,000 | | | | | 50 |
| TCP | 1 | 10,917 | 24,378 | 23,585 | 21,150 | 22,967 |
| TCP | 100 | n/a | n/a | n/a | 12,008 | 12,997 |
| TCP | 1,000 | | | | 970 | 1,152 |
| TCP | 5,000 | | | | | 35 |

The last column is the build with the per-pass change from the previous section, `event` loop only; the 5,000-port runs used 1,000 (UDP) and 500 (TCP) registrations instead of 50,000, because they take minutes. UDP at 2,000 and 3,000 ports gave 662 and 320 (5,000 registrations each). All are single runs, within about 10%.

The `select`-based loops (`common`, `intr` and `fdset`) cannot handle 100 ports, as on Linux. With one port Windows is about half the Linux rate for UDP and about two thirds for TCP. With thousands of ports it is far slower: the change that took Linux from 840 to 25,000 transactions a second at 5,000 UDP ports gains only about 25% on Windows, which stays under 2,500 at 1,000 ports and falls to about 50 at 5,000. The poll group Windows uses (`WSAPoll`) has no efficient equivalent of `epoll`: each wait copies the whole list of sockets and the call itself, then the stack's scan of the result, take time in proportion to the number of sockets, whether or not they are ready. So a stack with thousands of listening sockets is slow on Windows however the stack itself is arranged.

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
