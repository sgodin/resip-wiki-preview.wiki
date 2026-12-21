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
