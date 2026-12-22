# Header and parameter value types

Every header in [Headers and parameters](Headers-and-Parameters) holds one of a small set of value types. The type does the parsing, storage and encoding, so what you can do with a `To` is what you can do with any `NameAddr`. This page describes each type: what it holds, an example, its accessors, and the headers that use it. The type of a parameter works the same way, and is described further down.

A plural type such as `NameAddrs` is an STL-like container of the singular type (`begin`, `end`, `empty`, `size`, `front`, `back`, `push_back`, `push_front`, `reverse`, `clear`). Headers whose type is plural can appear several times, and their tokens are plural too (`h_Contacts`, `h_RecordRoutes`).

## Start line

`h_RequestLine` and `h_StatusLine` give the first line of a message. A message has one or the other, never both, and a new message has neither until you add one.

| Type | Example | Accessors |
|---|---|---|
| `RequestLine` | `INVITE sip:bob@biloxi.com SIP/2.0` | `uri()` (`Uri`), `method()` (`MethodTypes`), `unknownMethodName()` (`Data`), `getSipVersion()` (`Data`, read only) |
| `StatusLine` | `SIP/2.0 200 OK` | `statusCode()` (`int`), `reason()` (`Data`), `getSipVersion()` (`Data`, read only) |

## Header value types

### NameAddr

An optional display name, a URI and parameters. Grammar name: `name-addr`.

Example: `To: Bob <sip:bob@biloxi.com>;tag=1928301774`

| Part | Accessor | Type | Settable |
|---|---|---|---|
| display-name | `displayName()` | `Data` | yes |
| addr-spec | `uri()` | `Uri` | yes |

In `Contact`, `uri()` of a `*` contact is not set and `isAllContacts()` is true; `setAllContacts()` makes one.

Headers: Accept-Contact *(several values)*, Contact *(several values)*, Diversion *(several values)*, From, History-Info *(several values)*, P-Asserted-Identity *(several values)*, P-Associated-URI *(several values)*, P-Called-Party-ID, P-Preferred-Identity *(several values)*, Path *(several values)*, Record-Route *(several values)*, Refer-To, Referred-By, Reject-Contact *(several values)*, Remote-Party-ID *(several values)*, Reply-To, Route *(several values)*, Service-Route *(several values)*, To.

### Uri

A SIP, SIPS or tel URI. It is the value inside a `NameAddr` and the request URI. Grammar name: `addr-spec`.

Example: `sip:alice:secretword@atlanta.com;transport=tcp`

| Part | Accessor | Type | Settable |
|---|---|---|---|
| scheme | `scheme()` | `Data` | yes |
| userinfo (user) | `user()`; the parameters after `;` in the user part are in `userParameters()` | `Data` | yes |
| password | `password()` | `Data` | yes |
| host | `host()` | `Data` | yes |
| port | `port()` | `int` | yes |
| (non-hierarchical part) | `opaque()` | `Data` | yes |
| user@host:port | `getAor()`, and `getAorNoPort()` without the port | `Data` | no |
| headers | `hasEmbedded()`, `embedded()` | `SipMessage` | yes |

A `Uri` is not itself a header value. It is reached through `NameAddr::uri()` and `RequestLine::uri()`. Parameters go on it with `uri.param(p_transport)` and the other URI parameters in [Parameters](#parameters).

This type is not used by a header directly.

### Token

A single word, with parameters. Grammar name: `token`.

Example: `Accept-Encoding: gzip`   `Event: presence`

| Part | Accessor | Type | Settable |
|---|---|---|---|
|  | `value()` | `Data` | yes |

Headers: Accept-Encoding *(several values)*, Accept-Language *(several values)*, Allow *(several values)*, Allow-Events *(several values)*, Answer-Mode, Content-Disposition, Content-Encoding, Content-ID, Content-Language *(several values)*, Event, MIME-Version, P-Access-Network-Info *(several values)*, P-Charging-Function-Addresses, P-Charging-Vector, P-Media-Authorization *(several values)*, Priority, Priv-Answer-Mode, Proxy-Require *(several values)*, Reason *(several values)*, Refer-Sub, Request-Disposition *(several values)*, Require *(several values)*, Security-Client *(several values)*, Security-Server *(several values)*, Security-Verify *(several values)*, SIP-ETag, SIP-If-Match, Subscription-State, Supported *(several values)*, Unsupported *(several values)*.

### Mime

A MIME type and sub-type, with parameters. Grammar name: `media-type`.

Example: `Content-Type: application/sdp`

| Part | Accessor | Type | Settable |
|---|---|---|---|
| m-type | `type()` | `Data` | yes |
| m-subtype | `subType()` | `Data` | yes |

Headers: Accept *(several values)*, Content-Type.

### Auth

An authentication scheme and its comma-separated parameters. Grammar name: `challenge`.

Example: `Authorization: Digest username="bob", realm="biloxi.com", nonce="dcd98b7102dd", uri="sip:bob@biloxi.com", response="6629fae49393"`

| Part | Accessor | Type | Settable |
|---|---|---|---|
| auth-scheme | `scheme()` | `Data` | yes |

The parameters are separated by commas, and the stack reads those commas as separating parameters, not header values.

Headers: Authentication-Info, Authorization *(several values)*, Proxy-Authenticate *(several values)*, Proxy-Authorization *(several values)*, WWW-Authenticate *(several values)*.

### CSeqCategory

Places the message in order within the dialog. Grammar name: `CSeq`.

Example: `CSeq: 314159 INVITE`

| Part | Accessor | Type | Settable |
|---|---|---|---|
|  | `sequence()` | `unsigned int` | yes |
| Method | `method()` | `MethodTypes` | yes |
|  | `unknownMethodName()` | `Data` | yes |

Headers: CSeq.

### CallId

Identifies the call. Also `CallID`, the same type. Grammar name: `Call-ID`.

Example: `Call-ID: a84b4c76e66710@pc33.atlanta.com`

| Part | Accessor | Type | Settable |
|---|---|---|---|
|  | `value()` | `Data` | yes |

Headers: Call-ID, In-Reply-To, Join, Replaces, Target-Dialog.

### DateCategory

A date and time. Grammar name: `SIP-date`.

Example: `Date: Sat, 13 Nov 2010 23:29:00 GMT`

| Part | Accessor | Type | Settable |
|---|---|---|---|
| wkday | `dayOfWeek()` | `DayOfWeek` | no |
| day | `dayOfMonth()` | `int` | yes |
| month | `month()` | `Month` | yes |
| year | `year()` | `int` | yes |
| hour, minute, second | `hour()`, `minute()`, `second()` | `int` | yes |
|  | `setDatetime(time_t)` |  |  |

Headers: Date.

### GenericUri

A URI that need not be SIP, in angle brackets, with parameters. Grammar name: `absoluteURI`.

Example: `Alert-Info: <http://www.example.com/sounds/moo.wav>`

| Part | Accessor | Type | Settable |
|---|---|---|---|
|  | `uri()` | `Data` | yes |

Headers: Alert-Info *(several values)*, Call-Info *(several values)*, Error-Info *(several values)*, Identity-Info.

### ExpiresCategory

Seconds to expiry, with parameters (`refresher` on `Session-Expires`). Grammar name: `delta-seconds`.

Example: `Expires: 5`

| Part | Accessor | Type | Settable |
|---|---|---|---|
|  | `value()` | `uint32_t` | yes |

Headers: Expires, Min-SE, Session-Expires.

### StringCategory

Unstructured text. Extension headers are always this type. Grammar name: `TEXT-UTF8-TRIM`.

Example: `Organization: Boxes by Bob`

| Part | Accessor | Type | Settable |
|---|---|---|---|
|  | `value()` | `Data` | yes |

Headers: Content-Transfer-Encoding, Cookie *(several values)*, Host, Organization, Origin, Sec-WebSocket-Accept, Sec-WebSocket-Key, Sec-WebSocket-Key1, Sec-WebSocket-Key2, Server, ShouldNotSeeThis *(several values)*, Subject, Timestamp, User-Agent.

### TokenOrQuotedStringCategory

A token or a quoted string.

Example: `User-to-User: 5665756d6d6d;purpose=isdn-uui`

| Part | Accessor | Type | Settable |
|---|---|---|---|
|  | `value()`, and `quotedValue()` for the quoted form | `Data` | yes |

Headers: P-Visited-Network-ID *(several values)*, User-to-User *(several values)*.

### UInt32Category

An unsigned integer, with an optional comment. Grammar name: `1*DIGIT`.

Example: `Max-Forwards: 70`

| Part | Accessor | Type | Settable |
|---|---|---|---|
|  | `value()` | `uint32_t` | yes |
| comment | `comment()` | `Data` | yes |

The RFC does not allow a comment on `Content-Length`, `Max-Forwards` or `Min-Expires`, but the stack accepts one.

Headers: Content-Length, Flow-Timer, Max-Forwards, Min-Expires, Retry-After, RSeq.

### Via

One hop of the path. Each `Via` header line may hold several of these. Grammar name: `via-parm`.

Example: `Via: SIP/2.0/UDP pc33.atlanta.com;branch=z9hG4bK776asdhds`

| Part | Accessor | Type | Settable |
|---|---|---|---|
| protocol-name | `protocolName()` | `Data` | yes |
| protocol-version | `protocolVersion()` | `Data` | yes |
| transport | `transport()` | `Data` | yes |
| sent-by host | `sentHost()` | `Data` | yes |
| sent-by port | `sentPort()` | `int` | yes |

See [Stack architecture](Stack-Architecture) for how `branch`, `rport` and `received` are used.

Headers: Via *(several values)*.

### WarningCategory

A warning code, the host that issued it and text. Grammar name: `warning-value`.

Example: `Warning: 307 isi.edu "Session parameter foo not understood"`

| Part | Accessor | Type | Settable |
|---|---|---|---|
| warn-code | `code()` | `int` | yes |
| warn-agent | `hostname()` | `Data` | yes |
| warn-text | `text()` | `Data` | yes |

Headers: Warning.

### RAckCategory

Acknowledges a reliable provisional response. Grammar name: `RAck`.

Example: `RAck: 776656 1 INVITE`

| Part | Accessor | Type | Settable |
|---|---|---|---|
| response number | `rSequence()` | `unsigned int` | yes |
| CSeq number | `cSequence()` | `unsigned int` | yes |
| Method | `method()`, `unknownMethodName()` | `MethodTypes`, `Data` | yes |

Headers: RAck.

### PrivacyCategory

A list of privacy values separated by semicolons. Grammar name: `Privacy-hdr`.

Example: `Privacy: id;critical`

| Part | Accessor | Type | Settable |
|---|---|---|---|
|  | `value()` | `std::vector<Data>` | yes |

Headers: Privacy.

### IdentityCategory

An opaque signature value and parameters, as used by `Identity`. The stack parses and holds the header but does not calculate or check signatures.

Example: `Identity: ZYNBbHC00VMZr2kZt6VmCvPonWJMGvQTBDqghoWeLxJfzB2a1pxAr3VgrB0SmDDjng1Wu7I=;info=<https://atlanta.example.com/atlanta.cer>`

| Part | Accessor | Type | Settable |
|---|---|---|---|
|  | `value()` | `Data` | yes |

Headers: Identity *(several values)*. Parameters: `info`.

## Parameter value types

Each parameter type has its own storage and syntax, and the type of a parameter is the same on every header (see [Parameters](Headers-and-Parameters#parameters)). All have `value()`, and `param(p_x)` returns the type's value, not the parameter object, so most code never names these classes. Their differences matter when a value does not come out the way you expect.

### DataParameter

A token or a quoted string. Unquoted, it must be one word. Grammar name: `token`.

Example: `;branch=z9hG4bK776asdhds`

`value()` is a `Data`. `isQuoted()` and `setQuoted(bool)` choose how it is written.

Parameters: `access-type`, `alg`, `algorithm`, `app-id`, `boundary`, `ccf`, `cgi-3gpp`, `charset`, `comp`, `content`, `d-alg`, `d-qop`, `directory`, `document`, `ecf`, `encoding`, `ext`, `filename`, `from-tag`, `handling`, `icid-generated-at`, `icid-value`, `id`, `index`, `maddr`, `method`, `micalg`, `mode`, `mp`, `name`, `nc`, `network-user`, `np`, `orig-ioi`, `permission`, `ppt`, `privacy`, `profile-type`, `purpose`, `qop`, `qop`, `rc`, `reason`, `refresher`, `rinstance`, `screen`, `server`, `site`, `size`, `smime-type`, `stale`, `tag`, `term-ioi`, `to-tag`, `transport`, `user`, `utran-cell-id-3gpp`, `ws-src-ip`.

### QuotedDataParameter

Text that is always in quotes. Grammar name: `quoted-string`.

Example: `Authorization: Digest username="bob", realm="biloxi.com", nonce="dcd98b7102dd2f0e8b11d0f600bfb0c093", uri="sip:bob@biloxi.com", qop=auth`

`value()` is a `Data`, without the quotes.

Parameters: `actor`, `cnonce`, `d-ver`, `description`, `domain`, `events`, `expiration`, `extensions`, `language`, `methods`, `mobility`, `model`, `nonce`, `opaque`, `priority`, `protocol`, `pub-gruu`, `realm`, `response`, `schemes`, `sigcomp-id`, `+sip.instance`, `temp-gruu`, `type`, `uri`, `url`, `username`, `vendor`, `version`.

### ExistsParameter

A flag: present or absent, with no `=`.

Example: `Record-Route: <sip:p1.example.com;lr>`

`value()` is a `bool`.

Parameters: `addTransport`, `application`, `control`, `data`, `early-only`, `isfocus`, `lr`, `ob`, `require`, `video`.

### ExistsOrDataParameter

Either a flag or a token or quoted string.

Example: `Reason: SIP ;cause=200 ;text="Call completed elsewhere"`

`value()` is a `Data`; use `exists(p_x)` to test presence.

Parameters: `gr`, `text`.

### UInt32Parameter

An unsigned integer.

Example: `sip:alice@atlanta.com;maddr=239.255.255.1;ttl=15`

`value()` is a `uint32_t`.

Parameters: `cause`, `counter`, `duration`, `effective-by`, `expires`, `limit`, `reg-id`, `retry-after`, `ttl`, `ws-src-port`.

### QValueParameter

A number from 0 to 1 with up to three decimal places. Grammar name: `qvalue`.

Example: `Accept-Language: da, en-gb;q=0.8, en;q=0.7`

`param(p_q)` is a `QValue`, which converts to an `int` from 0 to 1000 (so `q=0.8` is 800).

Parameters: `q`.

### BranchParameter

The Via `branch`. It may start with the RFC 3261 magic cookie, hold stack data, and hold data from the application.

Example: `Via: SIP/2.0/UDP pc33.atlanta.com;branch=z9hG4bK776asdhds`

`hasMagicCookie()`, `getTransactionId()`, `incrementTransportSequence()`, `clientData()`.

Parameters: `branch`.

### UriParameter

A URI (used by `info` on `Identity`).

Example: `;info=<https://atlanta.example.com/atlanta.cer>`

`value()` is a `Uri`.

Parameters: `info`.

### ReceivedParameter, RportParameter

`received` records the address a request arrived from, and `rport` the port. `rport` may be a flag until a server fills it in.

Example: `Via: SIP/2.0/UDP pc33.atlanta.com;rport=5061;received=192.0.2.4`

`RportParameter` also has `hasValue()`.

Parameters: `received`, `rport`.
