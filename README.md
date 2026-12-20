# crypto

Pure-Velo cryptographic primitives for TLS and HTTPS. No external
dependency and no compiler intrinsic beyond the Velocode standard library.

Every primitive is implemented in Velo and checked against published RFC
test vectors, so the package can be audited module by module.

## Modules

| import | contents |
|---|---|
| `pkg:crypto` | hex helpers, SHA-256, HMAC, HKDF |
| `pkg:crypto/sha512` | SHA-512 |
| `pkg:crypto/chacha` | ChaCha20 stream cipher |
| `pkg:crypto/poly1305` | Poly1305 authenticator |
| `pkg:crypto/aes` | AES-128 block encryption and AES-GCM (seal/open) |
| `pkg:crypto/aead` | ChaCha20-Poly1305 AEAD |
| `pkg:crypto/curve25519` | X25519 key agreement |
| `pkg:crypto/ed25519` | Ed25519 signing and verification |
| `pkg:crypto/p384` | P-384 ECDSA verification |
| `pkg:crypto/p256` | P-256 ECDSA signing and verification |
| `pkg:crypto/rsa` | RSA keys, PKCS#1 v1.5 and PSS signing/verification |
| `pkg:crypto/der` | ASN.1 DER reader |
| `pkg:crypto/x509` | X.509 certificate reader and signature check |
| `pkg:crypto/pem` | PEM encode/decode |
| `pkg:crypto/tls` | TLS 1.3 client and server handshake (ChaCha20-Poly1305 and AES-128-GCM) |

## Usage

Hashing and key derivation:

```velo
import "pkg:crypto" as c

var mac = c.hmac_sha256(key, message)
var subkey = c.hkdf(salt, ikm, info, 32)
```

Authenticated encryption:

```velo
import "pkg:crypto/aead" as aead

var sealed = aead.aead_seal(key, nonce, aad, plaintext)
var opened = aead.aead_open(key, nonce, aad, sealed)   // "" on a bad tag
```

Key agreement:

```velo
import "pkg:crypto/curve25519" as cv

var publicKey = cv.x25519_base(privateKey)
var shared = cv.x25519(privateKey, peerPublicKey)
```

Signing (keys are DER structures; PEM decoding is in `pkg:crypto/pem`):

```velo
import "pkg:crypto/ed25519" as ed
var sig = ed.ed25519_sign(seed, message)          // 64 bytes, RFC 8032

import "pkg:crypto/rsa" as rsa
var priv = rsa.rsa_priv_from_pkcs8(pkcs8Der)
var sig2 = rsa.rsa_sign_pkcs1(priv, sha256_raw(message))
var sig3 = rsa.rsa_sign_pss(priv, sha256_raw(message), salt)

import "pkg:crypto/p256" as ec
var sig4 = ec.ecdsa_sign_p256(scalar, sha256_raw(message))   // DER, RFC 6979
```

Certificates:

```velo
import "pkg:crypto/pem" as pem
import "pkg:crypto/x509" as x509

var cert = x509.x509_parse(pem.pem_decode(pemText, "CERTIFICATE"))
if x509.x509_verify_rsa(cert, issuerSpki):
    println("chain ok for " + cert.subject)
```

TLS 1.3 client handshake over any connected socket:

```velo
import "pkg:crypto/tls" as tls

var r = tls.tls_client_handshake(fd, "example.com")
if r.ok:
    // r.ckey/r.civ and r.skey/r.siv protect application data
    println("verified " + r.subject)
```

Certificate **trust** is the caller's decision: the handshake verifies the
server's signature and Finished, and exposes `subject`, `issuer` and
`certSpki` for a trust store check.

Serving TLS (x25519 key share, RSA-PSS CertificateVerify):

```velo
import "pkg:crypto/tls" as tls

var cert = tls.TlsSrvCert([leafDer], rsaPriv)
var srv = net_listen(443)
var fd = net_accept(srv)
var r = tls.tls_server_handshake(fd, cert)
if r.ok and r.clientFinOk:
    // r.ckey/r.civ read from the client, r.skey/r.siv write to it
    println("handshake complete")
```

## Correctness

| area | vectors |
|---|---|
| HMAC-SHA256 | RFC 4231 |
| HKDF | RFC 5869 |
| ChaCha20, Poly1305, AEAD | RFC 8439 |
| X25519 | RFC 7748 |
| Ed25519 | RFC 8032 (verification and signing) |
| SHA-512 | FIPS 180-4 |
| ECDSA P-256 | NIST P-256 curve test vectors, signatures verified by openssl |
| RSA | real X.509 fixture (PKCS#1 v1.5 and PSS), signatures verified by openssl |
| DER / X.509 / PEM | real certificate fixtures |
| TLS 1.3 | `openssl s_server` (client) and `openssl s_client` (server), Windows, Linux x64 and ARM64 |

Negative cases are covered too: tampered ciphertext, wrong AAD, modified
certificate data and invalid signatures are all rejected.

## Requirements

- Velocode with the standard library (`std:hash`, `std:net`,
  `std:encoding`, `std:rand`, `std:str`).

## Development

Tests are plain Velo programs in `tests/`, run from the package directory:

```sh
velocode run tests/crypto_smoke.velo
velocode run tests/rsa_smoke.velo
```

`tests/tls_smoke.velo` needs a local TLS 1.3 server:

```sh
openssl s_server -tls1_3 -cert tests/fixtures/test-rsa.pem -key key.pem -accept 19443 -www
```

When porting code from another project, use permissive sources only
(RFCs, BearSSL, mbedTLS, Go crypto, TweetNaCl, curve25519-donna) and keep
the original license notice. The RFC vectors above are the ground truth:
a port is correct only when it reproduces them.
