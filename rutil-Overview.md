# rutil

`rutil` is the utility library under the stack and everything else. You can use it in your own code.

## Logging

```cpp
#include "rutil/Log.hxx"
#include "rutil/Logger.hxx"

#define RESIPROCATE_SUBSYSTEM resip::Subsystem::APP

int main(int argc, char* argv[])
{
   resip::Log::initialize(resip::Log::Cout, resip::Log::Info, argv[0]);
   InfoLog(<< "started with " << argc << " arguments");
}
```

* Levels, from most to least severe: `Crit`, `Err`, `Warning`, `Info`, `Debug`, `Stack`; each has a macro (`CritLog`, `ErrLog`, `WarningLog`, `InfoLog`, `DebugLog`, `StackLog`).
* Destinations include `Cout`, `Cerr`, `File`, `Syslog`, and an `ExternalLogger` of your own.
* `Log::setLevel` changes the level globally or for one `Subsystem`, so you can turn on `Debug` for `resip::Subsystem::TRANSPORT` alone.
* `setMaxByteCount` and `setMaxLineCount` roll log files over.
* `Log::setAsync(true)` hands writing to a background thread, so a slow disk does not stall SIP processing. If the queue fills, lines are dropped, lower levels first, and the log says where. `Crit` lines are never dropped. Call `Log::flush` when you need everything written.

`Log::initialize` also accepts a `ConfigParse`, which reads settings such as `LogType`, `LogLevel`, `LogFilename` and `LogAsync`.

## Configuration files

`ConfigParse` reads `Name = value` files and command line settings; repro and the other servers use it. Derive from it and provide `printHelpText`:

```cpp
class MyConfig : public resip::ConfigParse
{
   public:
      void printHelpText(int argc, char** argv) override {}
};

MyConfig config;
config.parseConfig(argc, argv, "my.config");
int port = config.getConfigInt("Port", 5060);
resip::Data name = config.getConfigData("Name", "example");
bool verbose = config.getConfigBool("Verbose", false);
std::vector<resip::Data> domains;
config.getConfigValue("Domains", domains);    // comma or space separated
```

## Threads and queues

| Class | Purpose |
|---|---|
| `ThreadIf` | Derive and implement `thread`, looping until `isShutdown`. Start with `run`, stop with `shutdown` then `join` |
| `Mutex`, `Lock`, `RWMutex`, `Condition` | Synchronization |
| `Fifo<T>` | Thread-safe queue of pointers; `add`, `getNext` |
| `TimeLimitFifo<T>` | A `Fifo` that can refuse work when too deep or too old; a TU's `mFifo` is one |
| `SelectInterruptor` | Wake a thread blocked in `select` or a poll group |

```cpp
class Worker : public resip::ThreadIf
{
   public:
      resip::Fifo<resip::Data> mWork;

      void thread() override
      {
         while (!isShutdown())
         {
            std::unique_ptr<resip::Data> item(mWork.getNext(100));
            if (item)
            {
               // handle it
            }
         }
      }
};
```

Threads in a reSIProcate program communicate by passing messages through FIFOs rather than by sharing objects: the sender gives up ownership when it adds.

## Parsing text

`ParseBuffer` walks a buffer without copying it. The parser of every header is written with it, and it throws `ParseException` when the text is not as expected.

```cpp
resip::Data input("name = value");
resip::ParseBuffer pb(input);

const char* start = pb.position();
pb.skipToOneOf(" =");
resip::Data key;
pb.data(key, start);          // "name", sharing input's memory

pb.skipToChar('=');
pb.skipChar('=');
pb.skipWhitespace();
start = pb.position();
pb.skipToEnd();
resip::Data value;
pb.data(value, start);        // "value"
```

The `skip...` methods move forward; `eof`, `position` and `data` tell you where you are and what you passed.

## Also here

| | |
|---|---|
| [`Data`](Data-Class) | Strings and buffers |
| [`Random`](Random-Numbers) | Random numbers and UUIDs |
| `Timer` | Millisecond and microsecond clocks |
| `DnsUtil`, `DnsStub` | Addresses and [DNS](DNS-and-ENUM) |
| `FdPollGrp` | Socket event loop: see [Threading and event loop](Threading-and-Event-Loop) |
| `CongestionManager` | Overload handling: see [Performance](Performance) |
| `HashMap`, `LinkedHashMap`, `CircularBuffer`, `FiniteFifo` | Containers |
| `FileSystem`, `ServerProcess` | Files; daemonizing and signals |
