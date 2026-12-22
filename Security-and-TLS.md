# Security and TLS

This page covers TLS for applications built on the stack or DUM and for repro: how the stack finds certificates, how to add a TLS transport, how peers are verified, and how to authenticate clients by certificate. It needs a build with OpenSSL (`USE_SSL`).

## The certificate store

TLS in the stack goes through a `Security` object, which you create and pass to the stack:

```cpp
resip::Security* security = new resip::Security("/etc/myapp/certs");   // or: new resip::Security
resip::SipStackOptions options;
options.mSecurity = security;
resip::SipStack stack(options);
```

With no path, the default is `~/.sipCerts/` on Unix and `C:\sipCerts\` on Windows. The stack owns the object after this. The other arguments to the constructor are the cipher list, the default private key pass phrase, and a Diffie-Hellman parameters file.

Files are read from that directory by name, as PEM:

| File | Holds | Used for |
|---|---|---|
| `root_cert_<name>.pem` | A trusted root CA certificate. `<name>` is not significant | Checking the peer's certificate, in client and server mode |
| `domain_cert_<domain>.pem` | The certificate for a domain you serve, with any intermediate certificates | TLS server |
| `domain_key_<domain>.pem` | The private key for that certificate | TLS server |
| `user_cert_<aor>.pem`, `user_key_<aor>.pem` | A certificate and key for a user | S/MIME |

Roots can come from other places too. `Security::addCADirectory` loads every file in a directory regardless of its name, for example `/etc/ssl/certs` on Debian, and `addCAFile` loads a bundle such as `/etc/ssl/certs/ca-certificates.crt`. Certificates and keys can also be added from memory with `addRootCertPEM`, `addDomainCertPEM` and `addDomainPrivateKeyPEM`, which suits an application that keeps them in a database.

If a domain certificate file holds several certificates, all are sent in the handshake. If it holds one and the matching root is in the store, OpenSSL builds the chain from the store and sends it.

When the directory is loaded, only files with these prefixes and a `.pem` extension are read. If none of them is a root certificate and no `addCADirectory` or `addCAFile` was used, the directory is treated as a directory of root certificates (on Unix, if the path is a file, it is treated as a bundle of roots), so pointing `Security` at `/etc/ssl/certs` works.

A TLS server transport serves one domain, with the certificate and key found for that domain. The same `Security` object also holds the roots for every transport, so roots added later are trusted by transports that already exist. The stack can re-read a transport's certificate and key without a restart: `SipStack::onReload()` (repro calls it on SIGHUP, on Unix) marks each TLS transport, and the next connection uses the new files. A reload that fails is logged and the previous certificate stays in use.

## Adding a TLS transport

`SipStack::addTransport` is the one way to add a TLS transport (DUM's own `addTransport` is deprecated and does not take certificate files). The arguments that matter for TLS, in order:

```cpp
Transport* addTransport(TransportType protocol,            // TLS (also WSS, DTLS)
                        int port,
                        IpVersion version = V4,
                        StunSetting stun = StunDisabled,    // ignored for TLS
                        const Data& ipInterface = Data::Empty,  // an IP address, or empty for all
                        const Data& sipDomainname = Data::Empty,
                        const Data& privateKeyPassPhrase = Data::Empty,
                        SecurityTypes::SSLType sslType = SecurityTypes::DynamicTLS,
                        unsigned transportFlags = 0,
                        const Data& certificateFilename = "",
                        const Data& privateKeyFilename = "",
                        SecurityTypes::TlsClientVerificationMode cvm = SecurityTypes::None,
                        bool useEmailAsSIP = false,
                        /* WS and WSS only: connection validator and cookie factory */
                        ...,
                        const Data& netNs = Data::Empty);   // TCP only
```

It throws `Transport::Exception` if the transport cannot be created: a port in use, an interface that is not an IP address, a certificate or key that cannot be read, or TLS requested in a build without OpenSSL. Each TLS transport serves one domain, with one certificate. The stack does not choose a certificate by the server name a client sends.

The choices are about where the certificate and key come from, and which `sipDomainname` is given.

**1. Files named after the domain, from the store.** The stack looks in the `Security` directory for `domain_cert_<domain>.pem` and `domain_key_<domain>.pem`, or finds them already loaded by `preload` or added in memory (below).

```cpp
stack.addTransport(resip::TLS, 5061, resip::V4, resip::StunDisabled,
                   resip::Data::Empty,       // all interfaces
                   "example.com");
```

**2. Files you name.** With `certificateFilename` and `privateKeyFilename`, any path is used, and no naming convention is needed. The certificate file may hold the whole chain, the server's certificate first. This is how repro's `TLSCertificate` and `TLSPrivateKey` settings work. Either argument may be given alone, and the other is then found by the domain name as in 1.

```cpp
stack.addTransport(resip::TLS, 5061, resip::V4, resip::StunDisabled,
                   resip::Data::Empty, "example.com",
                   resip::Data::Empty,                       // key pass phrase
                   resip::SecurityTypes::DynamicTLS, 0,
                   "/etc/myapp/example.com.chain.pem",
                   "/etc/myapp/example.com.key.pem");
```

Both files are also added to the `Security` store under the domain if it has none for that domain yet, and they are re-read when the stack is reloaded (see the certificate store above).

**3. From memory.** If the certificate and key are not files, for example because they come from a database, add them to the store first and then use form 1:

```cpp
security->addDomainCertPEM("example.com", certificatePem);
security->addDomainPrivateKeyPEM("example.com", keyPem, keyPassPhrase);
stack.addTransport(resip::TLS, 5061, resip::V4, resip::StunDisabled,
                   resip::Data::Empty, "example.com");
```

**4. An encrypted private key.** Give the pass phrase as `privateKeyPassPhrase` in forms 1 and 2 (in 3 it goes with the key). The `Security` constructor also takes a default pass phrase. The header comment in `SipStack.hxx` says the argument is not used; that is out of date.

**5. Without a domain: a client-only transport.** With no `sipDomainname`, the transport uses the shared TLS context of the `Security` object. It has no certificate of its own, so it can connect out to TLS servers (checked against the roots) but cannot accept connections or present a client certificate.

```cpp
stack.addTransport(resip::TLS, 0, resip::V4);   // port 0: choose one
```

**6. A TLS server that asks for client certificates**, which is form 1 or 2 with the verification mode, and optionally `useEmailAsSIP` (see below):

```cpp
stack.addTransport(resip::TLS, 5061, resip::V4, resip::StunDisabled,
                   resip::Data::Empty, "example.com",
                   resip::Data::Empty, resip::SecurityTypes::DynamicTLS, 0,
                   "", "",                                  // files from the store
                   resip::SecurityTypes::Mandatory);
```

**7. Several domains or ports.** Call `addTransport` again with another port and domain. The two share the `Security` object, its roots and its cipher list, but each has its own certificate and key.

Other arguments:

* `sslType`: `DynamicTLS` or `TLSv1`, see [TLS versions and ciphers](#tls-versions-and-ciphers).
* `transportFlags`: a bit mask. `RESIP_TRANSPORT_FLAG_SYMMETRIC_CONNECTIONS` binds client connections to the listening port so connections are reused; `RESIP_TRANSPORT_FLAG_NOBIND` accepts no inbound connections; the others (`RXALL`, `TXALL`, `TXNOW`, `OWNTHREAD`) tune the event loop and are described in `Transport.hxx`.
* `WSS` (secure WebSocket) takes the same TLS arguments, and `DTLS` takes the same except the mode, the client verification mode and `useEmailAsSIP`. A DTLS transport needs a build with DTLS support.
* To add a transport you have made yourself, pass a `std::unique_ptr<Transport>` to the other `addTransport` overload. The stack takes ownership.
* To remove a transport, pass its key (`transport->getKey()`) to `SipStack::removeTransport`.

## WinSecurity: trusting the Windows root store

On Windows, `resip/stack/ssl/WinSecurity.hxx` provides `WinSecurity`, a subclass of `Security` for clients. It exists so that a Windows application trusts the certificate authorities Windows trusts, without copying roots into a directory.

```cpp
#ifdef _WIN32
#include "resip/stack/ssl/WinSecurity.hxx"
#endif
...
resip::SipStackOptions options;
#ifdef _WIN32
options.mSecurity = new resip::WinSecurity;      // same arguments as Security
#else
options.mSecurity = new resip::Security;
#endif
```

What it changes, compared with `Security`:

* **Roots.** When the store is loaded, every certificate in the `Root` system store opened with `CertOpenSystemStore` (the trusted root certification authorities of the account running the program, as `certmgr.msc` shows them) is added as a trusted root. Then the files in the certificate directory are loaded exactly as for `Security`, so roots and domain certificates in `C:\sipCerts\` still work, and add to what the system trusts. A root you add to Windows later is not seen until the next start.
* **Nothing else.** `WinSecurity` does not read domain certificates, private keys or user certificates from the Windows stores. The code to do so is not enabled, and the header warns the class is appropriate only for client TLS connections. A TLS server still needs `domain_cert_` and `domain_key_` files or the certificate and key given to `addTransport`, as above. S/MIME user certificates also come only from files.
* **Other stores.** Only the `Root` store is read. The intermediate `CA` store is not, so a server whose certificate chain is incomplete, and which relies on Windows to supply an intermediate, fails to validate.
* **The cipher list default.** The `WinSecurity` constructors default to `ExportableSuite`, where `Security` defaults to `StrongestSuite`. Pass `BaseSecurity::StrongestSuite` as the cipher list if you want the same default on both. With current OpenSSL the practical difference is small, see [TLS versions and ciphers](#tls-versions-and-ciphers).
* **Persistence.** `Security` can write added certificates back to its directory (`onWritePEM`). `WinSecurity` does not.

Use it for a Windows softphone or other client that connects to servers with certificates from public CAs. Use plain `Security` when you run a server, when you use your own CA (put its root in the directory, or load it with `addCAFile`), or when the application should trust only the roots you name rather than whatever is installed on the machine. repro does not use `WinSecurity`: it builds `Security` from its settings, so on Windows its roots come from `CertificatePath`, `CADirectory` and `CAFile`.

## TLS versions and ciphers

The `SSLType` argument selects the mode. `DynamicTLS`, the default, uses OpenSSL's `TLS_method()` and negotiates the highest version both sides support, up to what the OpenSSL you built against offers (TLS 1.3 with OpenSSL 1.1.1 and later). `TLSv1` sets both the minimum and the maximum protocol version to TLS 1.0, so 1.1, 1.2 and 1.3 are never used. It exists for legacy peers. SSL v2 and v3 and compression are switched off by default (`BaseSecurity::OpenSSLCTXSetOptions` is `SSL_OP_NO_SSLv2 | SSL_OP_NO_SSLv3 | SSL_OP_NO_COMPRESSION`); `OpenSSLCTXSetOptions` and `OpenSSLCTXClearOptions` are static members you can change before creating the stack, and repro has settings for both.

What OpenSSL itself allows depends on its version and configuration, and the stack does not override that:

| OpenSSL | Effect |
|---|---|
| 1.1.1 | TLS 1.0 and 1.1 are enabled at the default security level, so `TLSv1` mode works and `DynamicTLS` can still fall to 1.0 or 1.1 with an old peer |
| 3.0 and later | At the default security level (1 or higher), TLS 1.0 and 1.1 are refused, so `TLSv1` mode fails to connect and `DynamicTLS` negotiates TLS 1.2 or 1.3. Some distributions raise the minimum further in `openssl.cnf` |

To talk to a peer that only speaks TLS 1.0 or 1.1 with OpenSSL 3, lower the security level, for example with `@SECLEVEL=0` in the cipher list (`OpenSSLCipherList`). This weakens every connection on that context, so use it only when you have to.

The default cipher list is `HIGH:-COMPLEMENTOFDEFAULT` (`BaseSecurity::StrongestSuite`). `ExportableSuite` (`HIGH:RC4-SHA:-COMPLEMENTOFDEFAULT`) is a legacy list: RC4 is not built into OpenSSL 1.1.0 and later by default, so it adds nothing there. Pass a `CipherList` to the `Security` constructor, or set `OpenSSLCipherList` in repro, to use another. The cipher list applies to TLS 1.2 and below. The TLS 1.3 cipher suites are not set by the stack, so OpenSSL's defaults apply.

TLS 1.3 and the ECDHE suites in 1.2 give forward secrecy without further setup. The Diffie-Hellman parameters file (`openssl dhparam -out dh2048.pem 2048`, passed as the last `Security` constructor argument, or `TlsDHParamsFilename` in repro) is only needed for the finite-field DHE suites in TLS 1.2 and below. It is read for OpenSSL 1.1.1 and for 3.x (which uses a different API), and a message is logged if the file is not given or cannot be read.

## How peers are checked

* **As a client, the stack always validates the server's certificate:** it must chain to a root in the store and be in date, and its name must match the domain you connected to. A failure is reported as a transport failure to the application (`CertValidationFailure` or `CertNameMismatch`) and logged at error level with the reason.
* **Which names a certificate has.** The stack reads the `subjectAltName` entries: DNS names, URI entries (the host part is used), IP addresses, and email addresses only if `useEmailAsSIP` is set. The common name is used only when there are none of these. A name matches the domain if it is equal, ignoring case. If `BaseSecurity::setAllowWildcardCertificates(true)` is set (`AllowWildcardCertificates` in repro), a name such as `*.example.com` also matches one label in front of `example.com`, following RFC 6125: the wildcard must be the whole left-most label, at least two labels must follow it, and it never matches an IP address.
* **SNI.** As a client, the stack sends the target domain as the TLS server name unless it is an IP address. A server transport records the name the client sent and logs it.
* **As a server, you decide whether to ask for a client certificate**, with a verification mode, per transport:
  * `None`: no certificate is requested.
  * `Optional`: a certificate is requested. Clients may leave it out, but one that is sent must chain to a root in the store, or the handshake fails.
  * `Mandatory`: a certificate is requested, and the handshake fails without a valid one.
* The roots that validate client certificates are the same ones used to validate servers, so the CA that issued your clients' certificates must be in the store.
* A client presents a certificate when its transport was created with a domain, and the store has that domain's certificate and key. Both sides then authenticate each other.
* The names in a client certificate are read the same way as for servers. They are attached to every message received on the connection (`SipMessage::getTlsPeerNames()`), and that is what the checks below use.

A TLS handshake proves a certificate is valid, but not that the peer may use the identity in its SIP messages. For that, the stack can compare the certificate to the `From` of each message:

* In **DUM**, `TlsPeerAuthManager` is a feature that does so for each request from a TLS peer (not ACK or CANCEL; for REFER with a `Referred-By`, that header is checked instead of `From`). A certificate name equal to the `From` address (`bob@example.org`) or to its host (`example.org`) permits the request. The comparison is exact, case sensitive. Otherwise the request is answered with 403, or with 400 if the `From` is malformed. Subclass it to change the rules, for example `authorizedForThisIdentity` for a database lookup (it can answer asynchronously), or `requiresAuthorization`.
  * A request whose `From` is in one of your domains, on a connection with no certificate (verification mode `Optional`), is let through, so use `Mandatory` if every client must prove an identity. If the `From` is in a domain that is not yours, the request is rejected with 403 when there is no certificate, unless you constructed the manager with `thirdPartyRequiresCertificate` false.
  * Messages that do not arrive over TLS are not looked at.
* In **repro**, `CertificateAuthenticator` does the same for the proxy. It is installed by `EnableCertificateAuthenticator`.
* **Trusted proxies.** If a proxy you trust relays messages from any domain to your application, its certificate name goes in the trusted peers set that `TlsPeerAuthManager` is constructed with, and its messages skip the check. In repro, add the name as a TLS peer name in the Access Lists of the web interface. A trusted node is marked, so later steps treat it as trusted too.
* **Devices with certificates that do not name a user.** Some phones carry a factory certificate whose common name is the MAC address. repro maps such names to SIP identities with the `CommonNameMappings` setting: a file with one line per device, a name, one tab, then the permitted `user@domain` identities separated by commas, or just a `domain` to allow any user in it.

  ```
  0004F22B3EB5	alice@example.org
  0004F224A6AC	bob@example.org,eve@example.org
  0004F2266D79	example.com
  ```

* **Email certificates.** An email address in the common name is used as it is. An email address in `subjectAltName` is not automatically a SIP identity. The `useEmailAsSIP` transport argument, set in repro by `TLSUseEmailAsSIP`, accepts it as one, for every connection on that transport.

## repro settings

| Setting | Meaning |
|---|---|
| `TLSPort`, `Transport<N>Type = TLS` | Where to listen |
| `TLSDomainName`, `Transport<N>TlsDomain` | Domain served |
| `TLSCertificate`, `TLSPrivateKey`, `TLSPrivateKeyPassPhrase` | PEM files, and a pass phrase if the key is encrypted. Also `Transport<N>TlsCertificate` and so on, for each transport |
| `TLSClientVerification`, `Transport<N>TlsClientVerification` | `None`, `Optional` or `Mandatory` |
| `CADirectory`, `CAFile`, `CertificatePath` | Where roots (and, for `CertificatePath`, files in the legacy naming) are loaded from. All that are set are used. Without `CertificatePath`, the default store directory is used |
| `TLSConnectionMethod`, `Transport<N>TlsConnectionMethod` | `DynamicTLS` (default) or `TLSv1` |
| `OpenSSLCipherList`, `OpenSSLCTXSetOptions`, `OpenSSLCTXClearOptions` | Ciphers, and the options set and cleared on the OpenSSL contexts (setting `OpenSSLCTXSetOptions` replaces the defaults) |
| `TlsDHParamsFilename` | Diffie-Hellman parameters |
| `TLSUseEmailAsSIP`, `AllowWildcardCertificates` | Accept email SANs as SIP; accept `*.example.com` |
| `EnableCertificateAuthenticator` | Check `From` against the client certificate |
| `CommonNameMappings` | The mapping file above |

`repro.config` documents each setting in detail. For a complete example of client certificates with a softphone, see [Mutual TLS authentication with Jitsi](ReproMutualTLSAuthenticationJitsi).

## Test certificates

`resip/certs` has scripts to make certificates for testing. `makeCA` creates a CA and `root_cert_fluffyCA.pem`. Then `makeCert example.com` writes `domain_cert_example.com.pem`, `domain_key_example.com.pem` and a signing request, and `makeCert alice@example.com` writes the matching `user_cert_` and `user_key_` files. These are for testing only. Copy the files into the store directory. `Readme.txt` in the same directory shows how to convert certificates and keys from other formats with `openssl`.

## Troubleshooting

Handshake failures are logged at error level with the reason, for example the verification error (`certificate has expired`, `unable to get local issuer certificate`) with the depth and subject of the certificate that failed, the name mismatch with the names the certificate has, and, on a server, the SNI the client sent. A successful handshake is logged once at info level with the TLS version, cipher, peer address and the names in the peer's certificate. A server that gets a connection closed with no TLS error when client verification is on usually means the client has no certificate to send.

## Testing a connection by hand

`openssl s_client -connect host:5061 -servername example.com` and `openssl s_server` simulate a TLS peer, and you can paste SIP messages into the session. `gnutls-cli` and `gnutls-serv` do the same.

## S/MIME

DUM can sign and encrypt bodies with S/MIME, using the `user_cert_` and `user_key_` files and the `EncryptionManager` feature in `resip/dum/ssl`. It is rarely used and is not described further here. The body types it works with (`MultipartSignedContents`, `Pkcs7Contents`, `Pkcs8Contents`, `X509Contents`) are in [SIP messages and bodies](SIP-Messages-and-Bodies#body-types); a body that cannot be unwrapped arrives as `InvalidContents`.
