# Random numbers

The stack uses `resip::Random` (`rutil/Random.hxx`) for `Call-ID`s, branch parameters and tags. Your code can too:

```cpp
resip::Data id = resip::Random::getRandomHex(8);        // 16 hex characters
resip::Data secret = resip::Random::getCryptoRandomHex(16);
```

| Function | Source |
|---|---|
| `getRandom`, `getRandomHex`, `getRandomBase64` | Fast general-purpose generator. Fine for identifiers |
| `getCryptoRandom`, `getCryptoRandomHex`, `getCryptoRandomBase64` | For anything an outsider must not guess (needs a build with SSL) |
| `getVersion4UuidUrn` | A random UUID URN, for instance ids |

## Build options

The general-purpose generator is chosen at compile time in `Random.hxx` or your build flags.

| Setting | Behaviour |
|---|---|
| `RESIP_RANDOM_WIN32_RTL` (Windows, on by default) | Uses `RtlGenRandom`, falling back to `rand()` |
| POSIX default | `srandom`/`random`, seeded from `/dev/urandom`. The state is shared with the whole process, so another library calling `srandom` affects it |
| `RESIP_RANDOM_THREAD_MUTEX` | Private state for resip behind a mutex (`random_r`) |
| `RESIP_RANDOM_THREAD_LOCAL` | Private state per thread (`random_r`), no locking |

`random_r` is needed for the last two. In old measurements on Linux the per-thread variant was fastest in every case, including with one thread; `rutil/test/testRandomThread.cxx` and `sweepRandom.sh` let you repeat them.

## Measured speed

A single-purpose test (`Random::getRandom()` and `Random::getCryptoRandomHex(16)` called in a loop), Release build with the default options on Windows 11, 8 logical processors. Millions of calls per second, total across all threads:

| Threads | `getRandom()` | `getCryptoRandomHex(16)` |
|---|---|---|
| 1 | 27 | 2.4 |
| 4 | 74 | 6.0 |

`getRandom()` is cheap enough that it is rarely worth worrying about, and it scales with threads. `getCryptoRandomHex` costs about ten times as much per call (it also builds a string), so do not call it in a tight per-packet path. The older Linux results that this page replaces compared the mutex and thread-local options; to compare them on your system, build once with each option from the table above and run the same loop.
