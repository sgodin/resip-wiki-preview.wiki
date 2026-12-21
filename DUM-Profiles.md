Profiles hold the settings DUM applies to requests and responses.

| Class | Answers |
|---|---|
| `Profile` | How should messages look and be sent? Timers, outbound proxy, user agent name, keepalives |
| `UserProfile` (extends `Profile`) | Who is this? Address of record, credentials, instance id, outbound support |
| `MasterProfile` (extends `UserProfile`) | What does this application support? Methods, content types, schemes, option tags, PRACK mode, validation |

A DUM has exactly one `MasterProfile`.

For SHA-256 and SHA-512-256 credentials, see [Digest Authentication SHA256 and SHA512-256 Support](Digest-Authentication-SHA256-and-SHA512%E2%80%90256-Support).

A simple application with a single user can do everything with that one `MasterProfile`. As soon as there is more than one user, account or registration, give each its own `UserProfile`, and keep the `MasterProfile` for what the application as a whole supports.

## One identity

Configure the `MasterProfile` and call `setMasterProfile`. Every `make...` method without a profile argument uses it.

```cpp
auto master = std::make_shared<resip::MasterProfile>();
master->setDefaultFrom(resip::NameAddr("sip:alice@example.com"));
master->setDigestCredential("example.com", "alice", "secret");
dum.setMasterProfile(master);
```

## Many identities

Create a `UserProfile` per identity, giving it a base profile to inherit from:

```cpp
auto proxySettings = std::make_shared<resip::Profile>(master);
proxySettings->setOutboundProxy(resip::Uri("sip:proxy1.example.com"));

auto bob = std::make_shared<resip::UserProfile>(proxySettings);
bob->setDefaultFrom(resip::NameAddr("sip:bob@example.com"));
bob->setDigestCredential("example.com", "bob", "secret");

dum.send(dum.makeRegistration(resip::NameAddr("sip:bob@example.com"), bob));
```

A setting not made on a profile is taken from its base, and so on up the chain. Each `setX` has an `unsetX` that restores this.

Only the settings declared in `Profile` are inherited. Credentials and other `UserProfile` settings must be set on each `UserProfile`.

## Choosing the profile for incoming requests

For requests you send, you pass the profile to the `make...` method. For requests you receive, DUM asks the [`AppDialogSet`](DUM-Per-Call-State) through `selectUASUserProfile`. The default answer is the master profile. A simple override picks the account named in the To header:

```cpp
std::shared_ptr<resip::UserProfile> Call::selectUASUserProfile(const resip::SipMessage& msg)
{
   const resip::Data toAor = msg.header(resip::h_To).uri().getAor();
   for (const Account& account : mUserAgent.accounts())
   {
      if (resip::isEqualNoCase(toAor, account.profile->getDefaultFrom().uri().getAor()))
      {
         return account.profile;
      }
   }
   return mUserAgent.masterProfile();
}
```

[Choosing a profile for incoming calls](DUM-Per-Call-State#choosing-a-profile-for-incoming-calls) has a fuller lookup that also uses the connection and the registered Contact.

Profiles are shared with DUM and read on the DUM thread. Do not change one from another thread after handing it over.

## Settings in `Profile`

These can be set on any profile and are inherited. Times are in seconds.

| Setting | Default | What it does |
|---|---|---|
| `setDefaultRegistrationTime` | 3600 | Requested registration lifetime |
| `setDefaultMaxRegistrationTime` | 0, no limit | Longest lifetime accepted |
| `setDefaultRegistrationRetryTime` | 0, no retry | Retry a failed registration after this long |
| `setDefaultSubscriptionTime` | 3600 | Requested subscription lifetime |
| `setDefaultPublicationTime` | 3600 | Requested publication lifetime |
| `setDefaultStaleCallTime` | 180 | Give up on an outgoing call with no final response |
| `setDefaultStaleReInviteTime` | 40 | The same for a re-INVITE |
| `setDefaultSessionTime`, `setDefaultSessionTimerMode` | 1800, caller refreshes | [Session timers](DUM-Invite-Sessions#session-timers) |
| `set1xxRetransmissionTime` | 60 | Repeat interval for provisional responses |
| `set1xxRelResubmitTime` | 150 | The same for reliable provisionals |
| `setKeepAliveTimeForDatagram`, `setKeepAliveTimeForStream` | 30, 180 | [Keepalives](DUM-Client-Outbound#keepalives); 0 disables |
| `setOutboundProxy` | none | Where to send requests |
| `setForceOutboundProxyOnAllRequestsEnabled` | off | Use the proxy for in-dialog requests too. This departs from RFC 3261 |
| `setExpressOutboundAsRouteSetEnabled` | off | Express the outbound proxy as a Route header |
| `setOverrideHostAndPort` | none | Host and port to put in Via and Contact |
| `setFixedTransportPort`, `setFixedTransportInterface` | none | Send from a particular transport |
| `setRportEnabled` | on | Add `rport` to Via |
| `setRinstanceEnabled` | on | Add `rinstance` to the Contact |
| `setUserAgent` | none | The User-Agent header |
| `setProxyRequires` | none | The Proxy-Require header |
| `setUserAgentCapabilities`, `setMethodsParamEnabled` | none, off | Contact parameters describing what you support |
| `setAdvertisedCapabilities` | | Which headers (Allow, Supported and so on) to include |
| `setOutboundDecorator` | none | [Change messages as they are sent](DUM-Customizing-Messages#outbound-decorators) |

The message reliability (PRACK) modes are `MasterProfile` settings, so they are not listed. See [`Profile.hxx`](https://github.com/resiprocate/resiprocate/blob/master/resip/dum/Profile.hxx) for the rest.

## Checking incoming requests

The `MasterProfile` also controls what DUM rejects before your handlers see it. Unsupported methods, schemes, option tags and content types are refused.

| `MasterProfile` setting | Default |
|---|---|
| `validateContentEnabled()` (Content-Type and Content-Encoding) | on |
| `validateContentLanguageEnabled()` | off |
| `validateAcceptEnabled()` (Accept) | off |

Each returns a reference, so assign to it: `master->validateAcceptEnabled() = true;`. To be told when a request is rejected, implement `RequestValidationHandler` and install it with `setRequestValidationHandler`.

## GRUU

To use a GRUU (RFC 5627), set an instance id and `profile->gruuEnabled() = true`. DUM takes the public and temporary GRUUs from the registration response and stores them in the profile. New dialogs then use the public GRUU as their Contact.

An [anonymous profile](#anonymous-calls) uses the temporary GRUU instead, so that the Contact does not reveal who you are.

## What a registration adds to the profile

A successful registration changes the profile it was sent with, or the `MasterProfile`:

* **Service-Route** (RFC 3608). DUM stores it, and uses it as the route of new requests sent with that profile. A response without the header clears it. It is not applied to REGISTER. In releases up to 1.15.0 it is also not applied to a request whose Contact is a GRUU.
* **GRUUs**, as above.
* The [outbound flow](DUM-Client-Outbound), when outbound is in use.

So register and place calls with the same `UserProfile`.

## Anonymous calls

`getAnonymousUserProfile` returns a copy of a profile whose From is `"Anonymous" <sip:anonymous@anonymous.invalid>`, keeping its credentials and other settings:

```cpp
auto anonymous = bob->getAnonymousUserProfile();
dum.send(dum.makeInviteSession(target, anonymous, &offer));
```

Make the copy after registering, so that it has the GRUUs. DUM changes only the From, and the Contact if there is a temporary GRUU. Add the `Privacy` header (RFC 3323) yourself, and `P-Preferred-Identity` (RFC 3325) if your provider needs it.

## IMS authentication user name

IMS registrars expect the private user identity in the first request, before they challenge it. `setImsAuthUser` makes DUM add an `Authorization` header with an empty response to the requests it creates:

```cpp
profile->setImsAuthUser("001010123456789@ims.example.com", "ims.example.com");
profile->setDigestCredential("ims.example.com", "001010123456789@ims.example.com", "secret");
```

## Supported methods and types

A new `MasterProfile` supports the `sip` scheme and INVITE, ACK, CANCEL, OPTIONS, BYE and UPDATE. Add what else you need, for example:

```cpp
master->addSupportedMethod(resip::MESSAGE);
master->addSupportedMimeType(resip::MESSAGE, resip::Mime("text", "plain"));
master->addSupportedScheme("sips");
```

---
_Checked against the reSIProcate master branch, December 2026._
