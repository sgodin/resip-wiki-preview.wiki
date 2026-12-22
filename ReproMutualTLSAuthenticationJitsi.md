# Mutual TLS authentication with Jitsi and repro

repro can trust a user because of the client certificate that user's softphone presents when it connects over TLS. No password is needed, or you can keep digest authentication on as well. This page sets it up with [Jitsi](https://jitsi.org), a free softphone that can use client certificates. The repro side applies to any client that can.

For how the stack handles certificates, see [Security and TLS](Security-and-TLS).

## How it works

1. The TLS transport asks every client for a certificate (`TLSClientVerification = Mandatory`) and checks it against the root certificates repro trusts.
2. repro reads the names from the certificate: the `subjectAltName` entries if it has any usable ones, otherwise the common name.
3. `CertificateAuthenticator` compares those names to the `From` address of each request. A name equal to the whole address (`alice@example.com`) permits that address. A name equal to the domain (`example.com`) permits any user in the domain. Requests that fail get a 403.

Because of step 2, the way the certificate is made decides what it permits:

* A certificate whose common name is `alice@example.com` and which has no `subjectAltName` permits only that address.
* A certificate with an email address in `subjectAltName` is used the same way when `TLSUseEmailAsSIP = true`.
* A certificate with a `sip:` URI in `subjectAltName`, such as the ones made by `makeCert alice@example.com` in `resip/certs`, is read as its host, so it permits the whole domain. Use these for proxy-to-proxy trust, not for users.

## Requirements

* A repro with TLS (built with OpenSSL), and a domain certificate for the server. See the [certificate store](Security-and-TLS#the-certificate-store).
* The root certificate of the CA that issues the client certificates must be one repro trusts. Put it in `CADirectory` or `CAFile`, or name it `root_cert_<name>.pem` in the certificate directory.
* A client that supports TLS 1.2 or later. With OpenSSL 3, repro does not accept TLS 1.0 or 1.1 at its default settings, see [TLS versions and ciphers](Security-and-TLS#tls-versions-and-ciphers). Older instructions for this setup told you to limit Jitsi to TLS 1.0, which no longer works.

## repro settings

```
TLSPort = 5061
TLSDomainName = example.com
TLSCertificate = /etc/repro/certs/example.com.pem
TLSPrivateKey = /etc/repro/certs/example.com.key.pem
TLSClientVerification = Mandatory
TLSUseEmailAsSIP = true
CAFile = /etc/repro/certs/client-ca.pem

UDPPort = 0
TCPPort = 0

RecordRouteUri = sip:example.com;transport=tls
EnableCertificateAuthenticator = true
DisableAuth = true
```

* Setting `UDPPort` and `TCPPort` to 0 turns off the other transports, so nobody can reach the proxy without a certificate. If you use the `Transport<N>` form, set `Transport1Type = TLS`, `Transport1TlsDomain` and `Transport1TlsClientVerification = Mandatory` and leave the port settings out.
* `DisableAuth = true` turns off digest authentication, so the certificate is the only credential. Leave it out to demand a password as well.
* `TLSUseEmailAsSIP` is only needed for certificates that keep the address in an email `subjectAltName`.
* To map certificates that name something other than a SIP address, such as a MAC address, see `CommonNameMappings` in [Security and TLS](Security-and-TLS#how-peers-are-checked).
* In the web interface, add your domain under Domains. The web interface is protected by `HttpAdminUserFile`; see `repro.config`.

Start repro and watch the log: each connection logs the TLS version, the cipher and the names in the client's certificate, and a failure says why.

## A client certificate for Jitsi

Any CA works as long as repro trusts its root. For testing you can make one with OpenSSL:

```
openssl req -x509 -newkey rsa:4096 -nodes -days 365 -subj "/CN=Test client CA" -keyout client-ca.key -out client-ca.pem
openssl req -newkey rsa:4096 -nodes -subj "/CN=alice@example.com" -keyout alice.key -out alice.csr
openssl x509 -req -in alice.csr -CA client-ca.pem -CAkey client-ca.key -CAcreateserial -days 365 -out alice.pem
openssl pkcs12 -export -in alice.pem -inkey alice.key -certfile client-ca.pem -out alice.p12
```

Copy `client-ca.pem` to the repro server, as the `CAFile` above. `alice.p12` is what you load into Jitsi. The certificate has the address in the common name and nothing else, so it permits only that address.

## Setting up Jitsi

The menus differ between Jitsi versions, and these steps have not been repeated with a current build.

1. In the options, open the TLS configuration and add the certificate: the keystore file (`alice.p12`), the type `PKCS12`, and its password.
2. Add a SIP account. The SIP id is `alice@example.com`, with the password empty. Under the advanced settings, connection tab, pick the client TLS certificate you just added, and use TLS as the transport.
3. If Jitsi warns that it does not trust the server's certificate, the CA that signed the server's certificate is not one Jitsi's Java runtime trusts. For testing you can accept it. For real use, use a server certificate from a public CA, or add your CA to the Java trust store.
4. Jitsi may ask for the keystore password when it connects.

When it works Jitsi shows you as online and the web interface lists the registration.

## If it does not work

* Run repro in the foreground with logging, for example `repro repro.config --LoggingType=cout --LogLevel=DEBUG`. A failed handshake logs the reason on the error level. With `Mandatory` verification, a client that has no certificate to send just closes the connection, and the log says so.
* "Certificate name mismatch" in the client's log is about the server certificate: the domain Jitsi connects to has to be a name in it.
* A 403 with "Authentication Failed for peer cert" means the handshake worked, but none of the certificate's names equals the `From` address or its domain. The log lists the names that were found.
* Check with `openssl s_client -connect example.com:5061 -servername example.com -cert alice.pem -key alice.key` which confirms the server accepts the certificate without Jitsi in the way.
