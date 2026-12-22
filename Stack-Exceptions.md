# Stack exceptions

The stack reports failures it cannot return as a value by throwing. Every exception thrown by resip code derives from `resip::BaseException` (`rutil/BaseException.hxx`), which derives from `std::exception`. A single `catch (resip::BaseException&)` therefore handles all of them, and `catch (std::exception&)` handles those and the standard ones.

```cpp
try
{
   const resip::Uri& uri = message.header(resip::h_To).uri();
   // ...
}
catch (resip::BaseException& e)
{
   std::cerr << e.name() << ": " << e.what() << std::endl;   // e is also streamable: std::cerr << e
}
```

`BaseException` provides `name()`, the class name as a string, `what()` and `getMessage()`, the message, and operator `<<`, which prints the name, message, file and line where it was thrown.

## The exceptions

| Exception | Thrown by | Typical causes |
|---|---|---|
| `ParseException` (rutil) | `ParseBuffer`, and everything built on it: header and parameter parsing, URIs, SDP and other bodies | Malformed data. `getContext()` gives the text near the error |
| `SipMessage::Exception` | `SipMessage` | A required header is missing (`"Missing header Via"`), no Via on a message that needs one, a missing extension header, a response the stack drops as invalid RFC 2543 |
| `ParserCategory::Exception` | `ParserCategory` | A missing unknown (extension) parameter on a `const` access |
| `ExtensionHeader::Exception`, `ExtensionParameter::Exception` | Their constructors | An empty name |
| `Transport::Exception` | `SipStack::addTransport`, transports, `TransportSelector` | The port is in use, a bad interface address, TLS requested without OpenSSL, a transport with the same properties already exists, a failure to find a source address |
| `SipStack::Exception` | `SipStack` | `getUri()` called before any transport exists |
| `DataException` (rutil) | `Data` | A file could not be read, a non-hex digit when decoding hex |
| `ConfigParse::Exception` (rutil) | `ConfigParse` | An unknown option, a bad value, or `--help` requested (the process is meant to stop) |
| `Security::Exception` | `Security` (OpenSSL builds) | A certificate or key could not be loaded or used |
| `DnsUtil::Exception`, `FileSystem::Exception`, `NetNs::Exception` | Their classes | Bad addresses, directory failures, namespace failures |
| `MultipartMixedContents::Exception` | `MultipartMixedContents` | A broken multipart structure |

DUM adds `DumException` (for example creating a session while DUM is shutting down, or sending a `MESSAGE` without a pager handler), `HandleException` for a stale or unset `Handle` ([Handles](DUM-Overview#handles)), `UsageUseException` for calling something in the wrong state, and `Dialog::Exception`, `DialogUsageManager::Exception` and `EncryptionManager::Exception`.

## Reading messages: where parsing really happens

Parsing is lazy ([SIP messages and bodies](SIP-Messages-and-Bodies#parsing-and-errors)). Receiving a message parses the start line and the headers the stack needs, and leaves the rest as text. A malformed header does not fail when the message arrives: it throws `ParseException` when you first read that header, and it throws again each time you read it. Two ways to deal with it:

- Ask first. `message.exists(h_Foo)` is safe, and `isWellFormed()` on a header, parameter or body object tells you whether it parsed. Both are cheap.
- Catch around the reads. Keep the try block as narrow as you can, so you know what failed.

Reading a header that is not there through a `const` message throws `SipMessage::Exception`. Through a non-const message it creates the header. This is why code that only wants to look should hold the message as `const SipMessage&` and use `exists` first.

## What the stack does for you

The stack is written so that a bad message from the network does not stop the process. In the receive path:

- **Framing.** On TCP and TLS, an unusable `Content-Length` closes that connection, since there is no way to find the next message.
- **Basic check.** Before a message goes to the transaction layer, `Transport::basicCheck` runs `Helper::validateMessage`. A request that fails it, other than `ACK`, is answered with a 400 and discarded. A message that cannot even be answered is dropped quietly.
- **Transactions.** `TransactionState` catches exceptions while processing a new message. A request that has already failed gets a 400 where that is allowed, and the message is deleted.
- **The transport thread.** `StackThread` and `EventStackThread` catch `BaseException` around each cycle, log it as an error, and carry on.
- **DUM.** `DialogUsageManager::process` catches `BaseException` around each incoming message, logs `Illegal message rejected` and goes on. A new dialog set that fails to set up answers the request with a 400.

What this means for you: if you build your own `TransactionUser`, wrap your handling of each message in a `catch (BaseException&)`. The message you received comes from anywhere, and the first header you read may be the one that does not parse. If you use DUM, it does that for you for everything it dispatches, but code in your handlers is yours. An exception that leaves a DUM handler lands in the catch above, and the message is dropped without a response.

## When you configure the stack

Exceptions that fire at set-up time are about your configuration, so let them reach `main`:

```cpp
try
{
   stack.addTransport(resip::TCP, 5060);
   }
catch (resip::Transport::Exception& e)
{
   std::cerr << "cannot start: " << e.getMessage() << std::endl;
   return 1;
}
```

`addTransport` logs the failure at error level and rethrows, so the exception always carries the reason. The usual ones are a port already in use, an address that is not an IP address, or TLS asked for in a stack built without OpenSSL.

## Writing code that throws

Derive your own from `BaseException`, implement `name()`, and pass the file and line:

```cpp
class MyException final : public resip::BaseException
{
   public:
      MyException(const resip::Data& msg, const resip::Data& file, int line)
         : BaseException(msg, file, line) {}
      const char* name() const noexcept override { return "MyException"; }
};

throw MyException("something specific", __FILE__, __LINE__);
```

`BaseException` is abstract, so it cannot be caught and rethrown by value as `BaseException`. Catch it by reference, and use a bare `throw;` to rethrow.
