# Stack architecture

The SIP stack (`resip/stack`) does the parts of SIP below the application: parsing and encoding messages, the transaction layer of RFC 3261, transports, DNS (RFC 3263), and timers. Everything above that, such as dialogs, registrations and call logic, is a **transaction user** (TU). The [Dialog Usage Manager](DUM-Overview) is one TU; [repro](About-Repro) is another.

If you are writing a user agent, start with [DUM](DUM-Overview) and come back here when you need to work with messages or tune the stack. If you are writing a proxy or something unusual, you write a TU of your own: see [Your first stack program](First-Stack-Program).

![Stack architecture](https://github.com/resiprocate/resiprocate/raw/master/resip/stack/doc/ResipArchitecture.png)

*The diagram dates from 2005. The layers are the same; details of threads and classes have changed.*

## The pieces

| Class | Role |
|---|---|
| `SipStack` | The object you create. Owns everything below, and is how you send messages and configure the stack |
| `TransactionUser` | Base class for your code above the stack. Has a queue (FIFO) the stack posts to |
| `TransactionController` | Runs the transaction state machines (`TransactionState`) and their timers |
| `TransportSelector` | Chooses a destination and a transport for each outgoing message |
| `Transport` | One listening socket and its connections: UDP, TCP, TLS, DTLS, WS, WSS |
| `DnsStub`, `DnsResult` | DNS lookups, cache, and the RFC 3263 logic: see [DNS and ENUM](DNS-and-ENUM) |

## What happens to a message

**Incoming.** A transport reads bytes, pre-parses them into a `SipMessage` and queues it for the transaction controller. The controller matches it to a transaction, or creates one. New requests are offered to the TUs, and the first one that accepts it gets it.

**Outgoing.** You call `SipStack::send`. The controller creates a client transaction for a new request, which asks DNS for the destinations. The `TransportSelector` then:

1. determines the full destination from the partial one (a URI, a `Route` header or the `Via` of a request being answered);
2. chooses the transport to send on;
3. fills in what depends on that choice: the host in the top `Via`, a `Contact` or `Record-Route` you left without a host;
4. encodes the message and hands it to the transport.

Provisional responses, retransmissions, the `ACK` to a failed `INVITE` and the `CANCEL` you ask for are the transaction layer's job. The `ACK` to a 2xx is yours (DUM does it for you).

## Who does what

| The stack does | Your transaction user does |
|---|---|
| Parse and encode messages | Decide what to do with each request |
| Retransmit, time out, and absorb retransmissions | Send a final response to **every** request except `ACK`, or the transaction is never freed |
| Resolve names, fail over between destinations | Keep dialog state, `CSeq` numbers and route sets |
| Build the `ACK` for non-2xx responses, and `CANCEL` when asked | Send the `ACK` for a 2xx, and apply loose or strict routing (`Helper::processStrictRoute`) |
| Fill in empty `Via`, `Contact` and `Record-Route` hosts | Authentication, registration, subscriptions |

## Transactions

The stack is transaction-stateful. A response is delivered to the TU that sent the request. If you pass no TU to `send`, or register none, messages go to a fallback queue read with `SipStack::receive` or `receiveAny`; both are deprecated in favour of a `TransactionUser`.

A TU that needs to know when transactions end passes `RegisterForTransactionTermination` to the `TransactionUser` constructor. It then receives a `TransactionTerminated` message with the transaction id (`getTransactionId`) and the side (`isClientTransaction`). Similarly, `RegisterForConnectionTermination` delivers `ConnectionTerminated`, and `RegisterForKeepAlivePongs` delivers `KeepAlivePong`.

## Transport classes

`Transport` is the base class. The concrete ones are:

* `Transport`
  * `InternalTransport`
    * **`UdpTransport`**
      * **`DtlsTransport`**
    * `TcpBaseTransport`
      * **`TcpTransport`**
        * **`WsTransport`** (also `WsBaseTransport`)
      * `TlsBaseTransport`
        * **`TlsTransport`**
        * **`WssTransport`** (also `WsBaseTransport`)

Connection-oriented transports keep a connection object per peer: `ConnectionBase` → `Connection` → **`TcpConnection`** (and **`WsConnection`**) and **`TlsConnection`** (and **`WssConnection`**).

You normally create them with `SipStack::addTransport`. To plug in a transport of your own, derive from `Transport` and pass it to `addTransport(std::unique_ptr<Transport>)`.

## Options and errors

`SipStackOptions` holds what has to be known at construction:

| Member | Purpose |
|---|---|
| `mSecurity` | `Security` object for TLS, DTLS and S/MIME (see [Security and TLS](Security-and-TLS)). The stack owns it |
| `mExtraNameserverList` | DNS servers in addition to the system's |
| `mAsyncProcessHandler` | Woken when something is posted to the stack |
| `mPollGrp` | Event loop to register sockets with: see [Threading and event loop](Threading-and-Event-Loop). Not owned |
| `mSocketFunc` | Called for each socket the stack creates, to set options such as DSCP |
| `mCompression` | SigComp (see [SigComp](SigComp)). The stack owns it |
| `mUseDnsVip` | Prefer a destination that has answered before |

`addTransport` throws `Transport::Exception` if it cannot add the transport, usually because the port is taken. `SipStack::Exception` reports that the stack cannot do what was asked. Parsing errors are covered in [SIP messages and bodies](SIP-Messages-and-Bodies#parsing-and-errors).

## More

* [Your first stack program](First-Stack-Program)
* [SIP messages and bodies](SIP-Messages-and-Bodies) and [Headers and parameters](Headers-and-Parameters)
* [Threading and event loop](Threading-and-Event-Loop)
* [Performance](Performance)
* [Extending the stack](Extending-the-Stack)
* [rutil](rutil-Overview) and [the Data class](Data-Class)
