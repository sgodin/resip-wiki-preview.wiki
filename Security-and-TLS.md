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

```cpp
stack.addTransport(resip::TLS, 5061, resip::V4, resip::StunDisabled,
                   resip::Data::Empty,       // interface: all
                   "example.com");           // the domain this transport serves
```

`addTransport` throws `Transport::Exception` if the transport cannot be created (a port in use, or TLS requested in a build without OpenSSL). The arguments after the domain are, in order: a private key pass phrase, the TLS mode, transport flags, a certificate file, a private key file, the client verification mode, and `useEmailAsSIP` (see below). Passing the certificate and key files avoids relying on file names in the store.

For the domain given, the store needs a matching certificate and key (or the two file arguments). A TLS client needs roots that can validate the servers it connects to.

DUM's `addTransport` is deprecated. Use the stack's.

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
