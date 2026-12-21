Profiles hold the settings DUM applies to requests and responses.

| Class | Answers |
|---|---|
| `Profile` | How should messages look and be sent? Timers, outbound proxy, user agent name, keepalives |
| `UserProfile` (extends `Profile`) | Who is this? Address of record, credentials, instance id, outbound support |
| `MasterProfile` (extends `UserProfile`) | What does this application support? Methods, content types, schemes, option tags, PRACK mode, validation |

A DUM has exactly one `MasterProfile`.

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

For incoming requests, choose the profile in [`AppDialogSet::selectUASUserProfile`](DUM-Per-Call-State#choosing-a-profile-for-incoming-calls). The default is the master profile.

Profiles are shared with DUM and read on the DUM thread. Do not change one from another thread after handing it over.

## Some defaults

| Setting | Default |
|---|---|
| Registration and subscription time | 3600 s |
| Registration retry after failure | disabled |
| Session timer interval | 1800 s |
| Session timer refresher preference | caller |
| Reliable provisionals (PRACK) | never |

A new `MasterProfile` supports the `sip` scheme and INVITE, ACK, CANCEL, OPTIONS, BYE and UPDATE. Add what else you need, for example:

```cpp
master->addSupportedMethod(resip::MESSAGE);
master->addSupportedMimeType(resip::MESSAGE, resip::Mime("text", "plain"));
master->addSupportedScheme("sips");
```

---
_Checked against the reSIProcate master branch, December 2026._
