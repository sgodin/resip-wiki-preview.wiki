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

To avoid holding the password, pass a precomputed A1 hash with `isPasswordA1Hash` set to `true`. The realm then must match the challenge. A 32 character value is taken as an MD5 hash. To cover SHA algorithms too, build the value with `Helper::createResipA1HashString(user, realm, password)`.

## Digest algorithms

MD5, SHA-256 and SHA-512-256 are supported (RFC 7616, RFC 8760); the SHA algorithms need a build with OpenSSL (`WITH_SSL`, on by default).

As a client, DUM looks at every challenge in the response and answers in the order the server listed them.

As a server, list the algorithms to offer, in order of preference, in the `challengeDigestTypes` argument of `ServerAuthManager`. An empty list means MD5 only.

## Challenging requests (server side)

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

## Accepting registrations

To act as a registrar, give DUM a handler and somewhere to store the bindings:

```cpp
resip::InMemoryRegistrationDatabase registrations;
dum.setServerRegistrationHandler(&serverHandler);
dum.setRegistrationPersistenceManager(&registrations);
```

Add REGISTER to the master profile's supported methods. In `onAdd`, `onRefresh`, `onRemove`, `onRemoveAll` and `onQuery`, call `accept` or `reject` on the `ServerRegistrationHandle`. Implement `RegistrationPersistenceManager` to store bindings elsewhere.

---
_Checked against the reSIProcate master branch, December 2026._
