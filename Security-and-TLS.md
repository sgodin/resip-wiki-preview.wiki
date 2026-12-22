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

If a domain certificate file holds several certificates, all are sent in the handshake. If it holds one and the matching root is in the store, the root is sent as well.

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

The `SSLType` argument selects the mode. `DynamicTLS`, the default, negotiates the highest version both sides support. `TLSv1` pins the connection to TLS 1.0 and exists for legacy peers. SSL v2 and v3 and compression are switched off by default (`BaseSecurity::OpenSSLCTXSetOptions`). OpenSSL's own security level may remove TLS 1.0 and 1.1 as well, so in practice peers negotiate TLS 1.2 or 1.3.

The default cipher list is `HIGH:-COMPLEMENTOFDEFAULT` (`BaseSecurity::StrongestSuite`). `ExportableSuite` is a weaker list for compatibility. Pass a `CipherList` to the `Security` constructor to use another. With a Diffie-Hellman parameters file (`openssl dhparam -out dh2048.pem 2048`, passed to the `Security` constructor), a TLS server can offer perfect forward secrecy with DH suites; ECDH is available without one.

## How peers are checked

* **As a client, the stack always validates the server's certificate:** it must chain to a root in the store, be in date, and its name must match the domain you connected to. Names are matched against `subjectAltName` first and the common name second.
* **As a server, you decide whether to ask for a client certificate**, with a verification mode, per transport:
  * `None`: clients need not send one and it is not checked if sent.
  * `Optional`: clients need not send one, but one that is sent must be acceptable.
  * `Mandatory`: clients must send one that is acceptable.
* Mutual authentication works in both directions: a client that connects with a domain presents a certificate when the server asks for it.

A TLS handshake proves a certificate is valid, but not that the peer may use the identity in its SIP messages. For that, the stack can compare the certificate to the `From` of each message:

* In **DUM**, `TlsPeerAuthManager` is a feature that does so for each message from a TLS peer. A certificate for a domain permits any user in that domain, and a certificate for a URI (`bob@example.org`) permits only that URI. Subclass it to add checks, for example through a database lookup in `authorizedForThisIdentity`.
* In **repro**, `CertificateAuthenticator` does the same for the proxy.
* **Trusted proxies.** If a proxy you trust relays messages from any domain to your application, do not apply the `From` check to it, or it will reject everything.
* **Devices with certificates that do not name a user.** Some phones carry a factory certificate whose common name is the MAC address. repro maps such names to SIP identities with the `CommonNameMappings` setting: a file with one line per device, a name, one tab, then the permitted `user@domain` identities separated by commas, or just a `domain` to allow any user in it.

  ```
  0004F22B3EB5	alice@example.org
  0004F224A6AC	bob@example.org,eve@example.org
  0004F2266D79	example.com
  ```

* **Email certificates.** A certificate with an email address in `subjectAltName` is not automatically a SIP identity. The `useEmailAsSIP` transport argument, set in repro by `TLSUseEmailAsSIP`, accepts it as one, for every connection on that transport.

## repro settings

| Setting | Meaning |
|---|---|
| `TLSPort`, `Transport<N>Type = TLS` | Where to listen |
| `TLSDomainName`, `Transport<N>TlsDomain` | Domain served |
| `TLSCertificate`, `TLSPrivateKey`, `TLSPrivateKeyPassPhrase` | PEM files, and a pass phrase if the key is encrypted. Also `Transport<N>TlsCertificate` and so on, for each transport |
| `TLSClientVerification`, `Transport<N>TlsClientVerification` | `None`, `Optional` or `Mandatory` |
| `CADirectory`, `CAFile`, `CertificatePath` | Where roots (and, for `CertificatePath`, files in the legacy naming) are loaded from. All that are set are used |
| `TLSConnectionMethod`, `Transport<N>TlsConnectionMethod` | `DynamicTLS` (default) or `TLSv1` |
| `OpenSSLCipherList`, `OpenSSLCTXSetOptions` | Ciphers and the options passed to OpenSSL (setting the latter replaces the defaults) |
| `TlsDHParamsFilename` | Diffie-Hellman parameters |
| `TLSUseEmailAsSIP`, `AllowWildcardCertificates` | Accept email SANs as SIP; accept `*.example.com` |
| `EnableCertificateAuthenticator` | Check `From` against the client certificate |
| `CommonNameMappings` | The mapping file above |

`repro.config` documents each setting in detail. For a complete example of client certificates with a softphone, see [Mutual TLS authentication with Jitsi](ReproMutualTLSAuthenticationJitsi).

## Test certificates

`resip/certs` has scripts to make certificates for testing. `makeCA` creates a CA and `root_cert_fluffyCA.pem`. Then `makeCert example.com` writes `domain_cert_example.com.pem`, `domain_key_example.com.pem` and a signing request, and `makeCert alice@example.com` writes the matching `user_cert_` and `user_key_` files. These are for testing only. Copy the files into the store directory. `Readme.txt` in the same directory shows how to convert certificates and keys from other formats with `openssl`.

## Testing a connection by hand

`openssl s_client -connect host:5061` and `openssl s_server` simulate a TLS peer, and you can paste SIP messages into the session. `gnutls-cli` and `gnutls-serv` do the same.

## S/MIME

DUM can sign and encrypt bodies with S/MIME, using the `user_cert_` and `user_key_` files and the `EncryptionManager` feature in `resip/dum/ssl`. It is rarely used and is not described further here. The body types it works with (`MultipartSignedContents`, `Pkcs7Contents`, `Pkcs8Contents`, `X509Contents`) are in [SIP messages and bodies](SIP-Messages-and-Bodies#body-types); a body that cannot be unwrapped arrives as `InvalidContents`.
