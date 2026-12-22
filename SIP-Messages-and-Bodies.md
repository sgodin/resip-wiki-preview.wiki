# SIP messages and bodies

`SipMessage` represents a request or a response: a start line, headers and an optional body. It can be parsed from the wire or built by your code.

The stack parses lazily: a header is parsed the first time you look at it, and what you never look at is sent on as it arrived.

## Reading and writing headers

`header` takes an access token and returns the right type. The full list is in [Headers and parameters](Headers-and-Parameters).

```cpp
const resip::Data& caller = message.header(resip::h_From).uri().user();
message.header(resip::h_Subject).value() = "Lunch";
message.header(resip::h_To).displayName() = "Speedy Shannon";
```

`header` both reads and writes, and **const decides what a missing header does**:

* On a non-const message, accessing a missing header creates it, empty.
* On a const message, it throws `SipMessage::Exception`.

So test first:

```cpp
if (message.exists(resip::h_Subject))
{
   std::cout << message.header(resip::h_Subject).value() << std::endl;
}
message.remove(resip::h_Subject);   // harmless if it is not there
```

Headers with several values are containers, whether they arrived as one comma-separated line or as several lines:

```cpp
resip::NameAddrs& routes = message.header(resip::h_RecordRoutes);
routes.push_back(resip::NameAddr("<sip:proxy.example.com;lr>"));
for (const resip::NameAddr& route : routes)
{
   std::cout << route.uri().host() << std::endl;
}
```

They offer `begin`, `end`, `empty`, `size`, `front`, `back`, `push_back`, `push_front`, `pop_front`, `reverse`, `erase`, `find` and `clear`.

## Parameters

```cpp
if (message.header(resip::h_To).exists(resip::p_tag))
{
   const resip::Data& tag = message.header(resip::h_To).param(resip::p_tag);
}
message.header(resip::h_To).uri().param(resip::p_transport) = "tcp";
message.header(resip::h_From).remove(resip::p_tag);
```

`param` follows the same rule as `header`: on a non-const object it creates a missing parameter, on a const one it throws.

## Start line and method

```cpp
if (message.isRequest())
{
   resip::MethodTypes method = message.method();
   resip::Uri target = message.header(resip::h_RequestLine).uri();
}
else
{
   int code = message.header(resip::h_StatusLine).statusCode();
}
```

A message you create with `new SipMessage` has neither line until you set one; `Helper`'s builders do that for you.

The stack knows these methods; others are `UNKNOWN`, with the name in `methodStr()`.

| Method | Defined by |
|---|---|
| `INVITE`, `ACK`, `BYE`, `CANCEL`, `OPTIONS`, `REGISTER` | RFC 3261 |
| `SUBSCRIBE`, `NOTIFY` | RFC 6665 (RFC 3265) |
| `REFER` | RFC 3515 |
| `PRACK` | RFC 3262 |
| `UPDATE` | RFC 3311 |
| `MESSAGE` | RFC 3428 |
| `INFO` | RFC 6086 (RFC 2976) |
| `PUBLISH` | RFC 3903 |
| `SERVICE` | Not standardized |

## URIs

| Accessor | What it is |
|---|---|
| `scheme()` | `sip`, `sips`, `tel`, ... |
| `user()` | The user part, without user parameters |
| `userParameters()` | Parameters inside the user part |
| `password()` | |
| `host()`, `port()` | `port()` is 0 when the URI has none |
| `getAor()`, `getAorNoPort()` | `user@host[:port]`, computed, read only |
| `opaque()` | The whole remainder of a URI with a scheme the stack does not parse |
| `hasEmbedded()`, `embedded()`, `removeEmbedded()` | Headers embedded in the URI |

`NameAddr` and `Uri` can be built from text: `resip::NameAddr("Alice <sip:alice@example.com>;tag=1")`.

### Embedded headers

A URI can carry headers (`sip:bob@example.com?Replaces=...`), as `Refer-To` does in an attended transfer. `embedded()` returns them as a `SipMessage`:

```cpp
resip::NameAddr referTo("<sip:bob@example.com?Replaces=abc%40host%3Bto-tag%3D1%3Bfrom-tag%3D2>");
if (referTo.uri().hasEmbedded() && referTo.uri().embedded().exists(resip::h_Replaces))
{
   resip::CallId& replaces = referTo.uri().embedded().header(resip::h_Replaces);
   std::cout << replaces.value() << std::endl;
}
```

`SipMessage::mergeUri` applies a URI's embedded headers (and method) to a request.

## Bodies

`getContents` returns the body as a `Contents*`, or null. Cast it to the type you expect:

```cpp
if (auto* sdp = dynamic_cast<resip::SdpContents*>(message.getContents()))
{
   for (const resip::SdpContents::Session::Medium& medium : sdp->session().media())
   {
      std::cout << medium.name() << " " << medium.port() << std::endl;
   }
}
```

The message owns the object. `releaseContents` takes it away from the message. To set a body:

```cpp
resip::PlainContents text("Hello");
message.setContents(&text);                                            // copies
message.setContents(std::make_unique<resip::PlainContents>("Hello"));  // takes ownership
```

`Content-Type` follows from the body, and `Content-Length` is computed when the message is encoded.

### Body types

Every class below is in `resip/stack`, derives from `Contents`, and registers itself with the `ContentsFactory`, so a received body of that type arrives as that class. Use `dynamic_cast` on `message.getContents()` or check `message.header(h_ContentType)`.

**Text and bytes**

- `PlainContents`: `text/plain`. Holds the text as a `Data`; `text()` gives access to it.
- `OctetContents`: `application/octet-stream`. Holds the bytes unchanged; use it for binary payloads.
- `GenericContents`: a `PlainContents` for any other text type you give it, with the `Content-Type` you choose. It is not registered with the factory, so received bodies never arrive as this class.
- `InvalidContents`: stands in for a body that could not be used, for example a malformed multipart or S/MIME body that failed to decrypt. It keeps the original bytes, and `getOriginalType()` returns the `Content-Type` that was claimed.

**Session description**

- `SdpContents`: `application/sdp`. A full SDP parser and builder: `session()` gives the origin, connection, bandwidth, times and attributes, and each `Medium` has its port, protocol, codecs and attributes. Predefined codecs such as `Codec::ULaw_8000` and `Codec::TelephoneEvent` are static members. See [Invite sessions](DUM-Invite-Sessions#offer-and-answer) for how DUM uses it.
- `TrickleIceContents`: `application/trickle-ice-sdpfrag` (trickle ICE). `addAttribute`, `addMedium` and `getValues` build and read the fragment.

**SIP inside SIP**

- `SipFrag`: `message/sipfrag`. Holds a partial SIP message, as in the status line carried by REFER notifications. `message()` gives the contained `SipMessage`.
- `ExternalBodyContents`: `message/external-body`. Derives from `SipFrag` and is parsed the same way.
- `ApplicationSip`: `application/sip`. Holds a whole SIP message as its body.

**Multipart and S/MIME**

- `MultipartMixedContents`, `MultipartAlternativeContents`, `MultipartRelatedContents`: `multipart/mixed`, `/alternative` and `/related`. `parts()` is a list of owned `Contents`, which may themselves be multipart. `setBoundary` chooses the boundary; one is generated otherwise.
- `MultipartSignedContents`: `multipart/signed`. First part is the signed body and the second the signature, as in S/MIME.
- `Pkcs7Contents` (`application/pkcs7-mime`) and `Pkcs7SignedContents` (`application/pkcs7-signature`): the encrypted or signature part of an S/MIME body.
- `Pkcs8Contents` (`application/pkcs8`) and `X509Contents` (`application/pkix-cert`): a PKCS#8 private key and an X.509 certificate, as bodies in their own right.

See [Security and TLS](Security-and-TLS) and `EncryptionManager` in DUM for how these are produced and consumed.

**Event package bodies**

- `GenericPidfContents`: `application/pidf+xml`, presence. It keeps the XML as a tree of nodes, so extensions such as RPID and data-model elements survive unchanged. `setEntity` sets the presentity and `addNamespace` registers a prefix.
- `DialogInfoContents`: `application/dialog-info+xml` (RFC 4235). `setEntity` and `setVersion` set the document attributes, and each `Dialog` carries its id, call-id and tags, `DialogState`, direction and `Participant`s with their identity and target.
- `MessageWaitingContents`: `application/simple-message-summary` (RFC 3842). `header(mw_voice)`, `mw_fax`, `mw_pager`, `mw_multimedia` and `mw_text` give the new and old message counts for each class, and `header(mw_account)` the account URI.

**Other**

- `CpimContents`: `message/cpim`, the common presence and instant messaging format (RFC 3862). The stack keeps the content as text and does not interpret it.
- `DtmfPayloadContents`: `application/dtmf-relay`. A `DtmfPayload` has the `getButton()` character, `getEventCode()` and `getDuration()` in milliseconds.
- `MediaControlContents`: `application/media_control+xml` (RFC 5168), used to request a video fast update. The parsed `MediaControl` has the stream ids and a `pictureFastUpdate` flag.

A multipart body:

```cpp
resip::MultipartMixedContents mixed;
mixed.parts().push_back(new resip::PlainContents("see attached"));   // mixed deletes it
message.setContents(&mixed);
```

To add a type, see [Extending the stack](Extending-the-Stack#a-new-body-type).

## Headers the stack does not know

Declare an **extension header** once and use it like any other. Its values are `StringCategory`, and there can be several:

```cpp
static const resip::ExtensionHeader h_XFoo("X-Foo");
message.header(h_XFoo).push_back(resip::StringCategory("value"));
if (message.exists(h_XFoo))
{
   for (const resip::StringCategory& value : message.header(h_XFoo))
   {
      std::cout << value.value() << std::endl;
   }
}
```

An **extension parameter** has a `Data` value, which may be empty for a flag. It can go on any header, standard or not:

```cpp
static const resip::ExtensionParameter p_xSession("x-session");
message.header(resip::h_To).param(p_xSession) = "2134";
```

Other implementations may not treat `;` in an extension header as a parameter separator, so parameters there can cause interoperability problems.

## Headers by name

When the header name is only known at run time, for example from configuration:

```cpp
resip::Headers::Type type = resip::Headers::getType(name.data(), static_cast<int>(name.size()));
if (type != resip::Headers::UNKNOWN)
{
   if (const resip::HeaderFieldValueList* values = message.getRawHeader(type))
   {
      for (const resip::HeaderFieldValue& value : *values)
      {
         std::cout << resip::Data(value.getBuffer(), value.getLength()) << std::endl;
      }
   }
}
else
{
   const resip::ExtensionHeader header(name);
   if (message.exists(header))
   {
      for (const resip::StringCategory& value : message.header(header))
      {
         std::cout << value.value() << std::endl;
      }
   }
}
```

## Parsing and errors

`SipMessage::make` parses a message from a buffer, returning null if it cannot:

```cpp
std::unique_ptr<resip::SipMessage> parsed(resip::SipMessage::make(wireData));
```

Because parsing is lazy, a malformed header is reported when you first access it, as `resip::ParseException`. When handling messages from the network, either test or catch:

```cpp
if (message.exists(resip::h_Contacts))
{
   const resip::NameAddr& first = message.header(resip::h_Contacts).front();
   if (first.isWellFormed())
   {
      std::cout << first.uri() << std::endl;
   }
}
```

See [Stack exceptions](Stack-Exceptions) for every exception type and what the stack does with them. `isWellFormed` says whether the value can be parsed. It is not a full syntax check. `parseAllHeaders` parses everything at once, so that errors surface in one place. Building with `PEDANTIC_STACK` makes the stack parse messages fully as they arrive.

## Older RFC 2543 peers

Transactions are matched by the `branch` parameter of the top `Via` (RFC 3261). For a peer that does not send one, the stack computes an id from the top `Via`, the `From` tag, the `To` tag (other than for `INVITE`), the `Call-ID` and the method (`ACK` and `CANCEL` counting as `INVITE`). Nothing is needed from you.
