# SigComp

The stack can compress SIP messages with SigComp (RFC 3320), signalled in SIP as in RFC 3486. It uses the Open SigComp library and is not built by default.

SigComp is used mostly in IMS and mobile networks. Few deployments need it. The code is old, and it has not been changed for a long time; try it on your platform before you rely on it. It is an optional part of the build, and the stack's usual tests do not cover it.

## Building

Open SigComp is licensed under the GPL, with an exception for resip itself. If you link it into an application, even through resip, the application must follow the GPL.

Turn it on at configure time:

```
cmake -DUSE_SIGCOMP=ON ...
```

With `USE_CONTRIB=ON` (the default on Windows) the copy in `contrib/opensigcomp` is built. Otherwise (the default elsewhere) CMake looks for an installed `opensigcomp`.

## Using it

Create a `Compression` object and give it to the stack. The stack takes ownership:

```cpp
resip::SipStackOptions options;
options.mCompression = new resip::Compression(resip::Compression::DEFLATE);
resip::SipStack stack(options);
```

The constructor arguments are the algorithm (`NONE` or `DEFLATE`), the state memory size (default 8192), cycles per bit (64), the decompression memory size (8192), and a `sigcompId`, the identifier of this client or server, or of a cluster of servers that share state ([draft-ietf-rohc-sigcomp-sip](https://datatracker.ietf.org/doc/draft-ietf-rohc-sigcomp-sip/)). With `mCompression` unset, SigComp is off.

With compression on, the stack signals it with `comp=sigcomp` in `Contact` URIs and `Via` headers (the `p_comp` and `p_sigcompId` parameters in [Headers and parameters](Headers-and-Parameters)):

* If the URI that a request is routed to has `comp=sigcomp`, the request is sent compressed.
* If the top `Via` of a response has `comp=sigcomp`, the response is sent compressed.

Message decorators receive the `sigcompId` of the peer, so they can tell compressed peers apart ([STUN in the stack](STUN-in-the-Stack) shows a decorator in use).
