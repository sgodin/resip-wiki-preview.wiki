This page has two parts. [Registering](#registering) and [Credentials](#credentials) are what most applications need. [The server side](#server-side-inbound-requests) is only for applications that challenge or accept requests from others, such as a registrar.

## Registering

Install a `ClientRegistrationHandler` and, for challenges, a `ClientAuthManager`:

```cpp
dum.setClientRegistrationHandler(&handler);
dum.setClientAuthManager(std::make_unique<resip::ClientAuthManager>());
profile->setDefaultFrom(aor);
profile->setDigestCredential(realm, user, password);
dum.send(dum.makeRegistration(aor));
```

DUM refreshes the registration until you stop it.

| Callback | Meaning |
|---|---|
| `onSuccess` | Registered or refreshed. Keep the handle |
| `onFailure` | The request failed |
| `onRemoved` | The bindings are removed |
| `onRequestRetry` | Return -1 to give up, 0 to retry now, or a number of seconds to wait |

On the handle: `requestRefresh`, `removeMyBindings`, `removeAll`, `stopRegistering` (stop refreshing, leave the binding) and `end`.

### More than one Contact

`addBinding` registers another Contact with the same registration, and `removeBinding` takes one away. `myContacts` lists yours, `allContacts` everything the registrar has for this address.

```cpp
registration->addBinding(resip::NameAddr("sip:alice@192.0.2.20:5060"));
// later
registration->removeBinding(resip::NameAddr("sip:alice@192.0.2.20:5060"));
```

* In releases up to 1.15.0, give the profile `setOverrideHostAndPort` if you use `addBinding`. DUM leaves the host of its own Contact for the stack to fill in, and in those releases the stack does so only when there is a single Contact, so your first binding is sent without a host. Later code fills in every empty host.
* A successful `removeBinding` is reported by `onRemoved`, not `onSuccess`. The registration goes on for the other bindings.
* Only one change can wait while a REGISTER is outstanding; a second throws `UsageUseException`.

## Credentials

With a plain text password, DUM computes the hash using the realm in the server's challenge. The realm you pass is used to choose among several credentials; if none matches, one of those you set is used.

### Storing a hash instead of the password

You can give DUM the A1 hash, the hash of `user:realm:password`, so that your application never has to store the password. `Helper::createResipA1HashString` builds one string holding the hash for each supported algorithm:

```cpp
#include "resip/stack/Helper.hxx"

// Once, when the user enters the password.  Store a1, not the password.
resip::Data a1 = resip::Helper::createResipA1HashString(user, realm, password);

// Later
profile->setDigestCredential(realm, user, a1, true /* isPasswordA1Hash */);
```

The realm is part of the hash, so it must be exactly the realm the server sends in its challenge.

The string looks like `[MD5]<hex>[SHA-256]<hex>[SHA-512-256]<hex>`; without OpenSSL it holds only MD5. A bare 32 character value is also accepted, as an MD5 hash. See [Digest Authentication SHA256 and SHA512-256 Support](Digest-Authentication-SHA256-and-SHA512%E2%80%90256-Support) for the format.

## Digest algorithms

MD5, SHA-256 and SHA-512-256 are supported (RFC 7616, RFC 8760); the SHA algorithms need a build with OpenSSL (`WITH_SSL`, on by default).

As a client you have nothing to configure: DUM looks at every challenge in the response and answers in the order the server listed them.

For the A1 hash format, challenge configuration and upgrading stored credentials from MD5, see [Digest Authentication SHA256 and SHA512-256 Support](Digest-Authentication-SHA256-and-SHA512%E2%80%90256-Support).

## Server side: inbound requests

The rest of this page is only for requests that other parties send to you. An application that only registers with a server and makes or takes calls can stop here.

### Challenging requests

Derive from `ServerAuthManager` and supply the credential lookup. This is a complete digest server, with a registrar:

```cpp
#include "resip/dum/ServerAuthManager.hxx"
#include "resip/dum/UserAuthInfo.hxx"
#include "resip/dum/RegistrationHandler.hxx"
#include "resip/dum/ServerRegistration.hxx"
#include "resip/dum/InMemoryRegistrationDatabase.hxx"

class MyAuthManager : public resip::ServerAuthManager
{
   public:
      MyAuthManager(resip::DialogUsageManager& dum,
                    const std::map<resip::Data, resip::Data>& a1ByUser) :
         resip::ServerAuthManager(dum, dum.dumIncomingTarget()),
         mA1ByUser(a1ByUser)
      {}

   protected:
      void requestCredential(const resip::Data& user,
                             const resip::Data& realm,
                             const resip::SipMessage&,
                             const resip::Auth&,
                             const resip::Data& transactionToken) override
      {
         // A real application starts a database query here and returns.  The
         // answer is posted when it arrives, from any thread.
         const auto it = mA1ByUser.find(user);
         if (it != mA1ByUser.end())
         {
            mDum.post(new resip::UserAuthInfo(user, realm, it->second, transactionToken));
         }
         else
         {
            mDum.post(new resip::UserAuthInfo(user, realm,
                        resip::UserAuthInfo::UserUnknown, transactionToken));
         }
      }

   private:
      const std::map<resip::Data, resip::Data>& mA1ByUser;
};

class MyRegistrar : public resip::ServerRegistrationHandler
{
   public:
      void onAdd(resip::ServerRegistrationHandle h, const resip::SipMessage&) override { h->accept(); }
      void onRefresh(resip::ServerRegistrationHandle h, const resip::SipMessage&) override { h->accept(); }
      void onRemove(resip::ServerRegistrationHandle h, const resip::SipMessage&) override { h->accept(); }
      void onRemoveAll(resip::ServerRegistrationHandle h, const resip::SipMessage&) override { h->accept(); }
      void onQuery(resip::ServerRegistrationHandle h, const resip::SipMessage&) override { h->accept(); }
};
```

```cpp
// A1 hashes by user name, made with Helper::createResipA1HashString
std::map<resip::Data, resip::Data> a1ByUser;
a1ByUser["alice"] = resip::Helper::createResipA1HashString("alice", "127.0.0.1", "secret");

MyRegistrar registrar;
resip::InMemoryRegistrationDatabase registrations;

master->addSupportedMethod(resip::REGISTER);
dum.setMasterProfile(master);
dum.addDomain("127.0.0.1");                 // the realm we challenge for
dum.setServerAuthManager(std::make_shared<MyAuthManager>(dum, a1ByUser));
dum.setServerRegistrationHandler(&registrar);
dum.setRegistrationPersistenceManager(&registrations);
```

`requestCredential` is asynchronous: answer by posting a `UserAuthInfo` with the transaction token, at once or later. DUM holds the request until then, checks the digest, and either passes the request on or rejects it.

Without a `ServerAuthManager` DUM challenges nothing. With one, it challenges **every** request by default, calls included. These change the policy:

| Override | Decides |
|---|---|
| `requiresChallenge` | Which requests are challenged |
| `isMyRealm` | Which realms are yours. By default the domains added with `addDomain` |
| `authorizedForThisIdentity` | Whether the authenticated user may use that From address |
| `proxyAuthenticationMode` | 407 (proxy) or 401 |
| `onAuthSuccess`, `onAuthFailure` | Logging and accounting |

To offer algorithms other than MD5, list them, in order of preference, in the `challengeDigestTypes` argument of the `ServerAuthManager` constructor. [`UserAgentServerAuthManager`](https://github.com/resiprocate/resiprocate/blob/master/resip/recon/UserAgentServerAuthManager.cxx) in recon is another example.

### Other ways to authenticate callers

DUM includes further checks. Each is a feature that sees incoming requests before your handlers.

| Class | Accepts a request by | Applies to |
|---|---|---|
| `TlsPeerAuthManager` | the names in the peer's TLS certificate | TLS, DTLS and WSS |
| `WsCookieAuthManager` | the signed cookie sent when the WebSocket was opened | WS and WSS |
| `RADIUSServerAuthManager` | digest, checked by a RADIUS server | Any. It is a `ServerAuthManager` |

```cpp
std::set<resip::Data> trustedPeers = { "proxy1.example.com" };
dum.addIncomingFeature(std::make_shared<resip::TlsPeerAuthManager>(dum, dum.dumIncomingTarget(), trustedPeers));
dum.addIncomingFeature(std::make_shared<MyAuthManager>(dum, a1ByUser));    // after it: digest
```

Features run in the order added. `setServerAuthManager` puts its manager at the **front**, so to check certificates first add both with `addIncomingFeature`, as above.

**Certificates.** The TLS transport has to ask for a client certificate: pass `SecurityTypes::Optional` or `SecurityTypes::Mandatory` to `addTransport`.

* A request from a trusted peer is accepted.
* For a From address in one of your domains, a certificate name must match the address or its domain, or be mapped to it by the `CommonNameMappings` constructor argument. A request with no certificate name is passed on unchecked.
* For other From addresses, a certificate is required unless you pass `false` for `thirdPartyRequiresCertificate`.
* Passing this check does not stop a later `ServerAuthManager` from challenging. Override its `requiresChallenge` to skip requests you have accepted, for example when `msg.getTlsPeerNames()` is not empty.

**WebSocket cookies.** `WsCookieAuthManager` checks From and To against the cookie and its expiry, and answers 403 if they do not match. The stack must be given a `WsCookieContextFactory` to read the cookies; repro shows the setup.

**RADIUS.** Needs a build with `RESIP_HAVE_RADCLI`.

### Accepting registrations

To act as a registrar, give DUM a handler and somewhere to store the bindings:

```cpp
resip::InMemoryRegistrationDatabase registrations;
dum.setServerRegistrationHandler(&serverHandler);
dum.setRegistrationPersistenceManager(&registrations);
```

Add REGISTER to the master profile's supported methods. In `onAdd`, `onRefresh`, `onRemove`, `onRemoveAll` and `onQuery`, call `accept` or `reject` on the `ServerRegistrationHandle`. Implement `RegistrationPersistenceManager` to store bindings elsewhere.

#### Registration lifetimes

| `MasterProfile` setting | Default |
|---|---|
| `serverRegistrationDefaultExpiresTime()` | 3600, when the client asks for none |
| `serverRegistrationMinExpiresTime()` | 0. A shorter request is rejected with 423 |
| `serverRegistrationMaxExpiresTime()` | No limit. A longer request is cut to this |

Each returns a reference, so assign to it. For rules per client, override `getGlobalExpires` or `getContactExpires` on the handler.

#### A slow database

`RegistrationPersistenceManager` is called on the DUM thread and has to answer at once. If your store is remote, make `asyncProcessing` return true. DUM then does not use the persistence manager: it asks the handler for the contacts and tells it what to save.

```cpp
class AsyncRegistrar : public resip::ServerRegistrationHandler
{
   public:
      bool asyncProcessing() const override { return true; }

      // 1. A REGISTER arrived.  Read the bindings for aor
      void asyncGetContacts(resip::ServerRegistrationHandle h, const resip::Uri& aor) override
      {
         mStore.read(h, aor);
      }

      // 3. After accept: save the changes, then report the resulting list
      void asyncUpdateContacts(resip::ServerRegistrationHandle h, const resip::Uri& aor,
                               std::unique_ptr<resip::ContactPtrList> contacts,
                               std::unique_ptr<resip::ContactRecordTransactionLog> changes) override
      {
         mStore.write(h, aor, std::move(contacts), std::move(changes));
      }

      void asyncRemoveExpired(resip::ServerRegistrationHandle, const resip::Uri& aor,
                              std::unique_ptr<resip::ContactPtrList> expired) override
      {
         mStore.remove(aor, std::move(expired));
      }

      // 2. onAdd, onRefresh, onRemove, onRemoveAll and onQuery as before

   private:
      MyStore& mStore;
};
```

When a read or write finishes, return to the DUM thread, with a [command](DUM-Threading#calling-dum-from-another-thread), and there call `asyncProvideContacts(std::move(list))` on the handle. That is done twice for a registration that changes something: after `asyncGetContacts`, which leads to `onAdd` and so on, and after `asyncUpdateContacts`, which sends the 200. A query needs only the first. Nothing locks the address of record between the two, so your store has to cope with overlapping registrations.

`MyStore` stands for your own database code. repro's `Registrar` and registration database are a full implementation of the synchronous interface.

---
_Checked against the reSIProcate master branch, December 2026._
