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

Derive from `ServerAuthManager` and supply the credential lookup:

```cpp
virtual void requestCredential(const resip::Data& user,
                               const resip::Data& realm,
                               const resip::SipMessage& msg,
                               const resip::Auth& auth,
                               const resip::Data& transactionToken) = 0;
```

It is asynchronous: look up the user's A1 hash, then post a `UserAuthInfo` carrying it, and the transaction token, back to the DUM with `dum.post`. [`UserAgentServerAuthManager`](https://github.com/resiprocate/resiprocate/blob/master/resip/recon/UserAgentServerAuthManager.cxx) in recon is a short example.

Install it with `dum.setServerAuthManager(std::make_shared<MyServerAuthManager>(...))`. Without one, DUM does not challenge anything. Override `requiresChallenge`, `isMyRealm` or `authorizedForThisIdentity` to change the policy.

To offer algorithms other than MD5, list them, in order of preference, in the `challengeDigestTypes` argument of the `ServerAuthManager` constructor.

### Accepting registrations

To act as a registrar, give DUM a handler and somewhere to store the bindings:

```cpp
resip::InMemoryRegistrationDatabase registrations;
dum.setServerRegistrationHandler(&serverHandler);
dum.setRegistrationPersistenceManager(&registrations);
```

Add REGISTER to the master profile's supported methods. In `onAdd`, `onRefresh`, `onRemove`, `onRemoveAll` and `onQuery`, call `accept` or `reject` on the `ServerRegistrationHandle`. Implement `RegistrationPersistenceManager` to store bindings elsewhere.

---
_Checked against the reSIProcate master branch, December 2026._
