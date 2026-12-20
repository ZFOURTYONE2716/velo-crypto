# crypto (Velocode package)

Pure-Velo cryptographic primitives for TLS/HTTPS - no external dependency,
no compiler intrinsic beyond the standard library. `pkg:http` imports this
package for its TLS transport; the plaintext path stays independent.

The package is modular - import only what you need:

| module | contents |
|---|---|
| `pkg:crypto` | hex helpers, SHA-256, HMAC, HKDF |
| `pkg:crypto/chacha` | ChaCha20 stream cipher |
| `pkg:crypto/poly1305` | Poly1305 authenticator |
| `pkg:crypto/aead` | ChaCha20-Poly1305 AEAD |
| `pkg:crypto/curve25519` | X25519 key agreement |
| `pkg:crypto/der` | ASN.1 DER reader |
| `pkg:crypto/x509` | X.509 certificate reader |
| `pkg:crypto/rsa` | RSA public key + PKCS#1 v1.5 verify |
| `pkg:crypto/pem` | PEM encode/decode |
| `pkg:crypto/p256` | P-256 ECDSA verification |
| `pkg:crypto/sha512` | SHA-512 |
| `pkg:crypto/ed25519` | Ed25519 verification |
| `pkg:crypto/tls` | TLS 1.3 client handshake |

```velo
import "pkg:crypto" as c
import "pkg:crypto/aead" as aead
import "pkg:crypto/curve25519" as cv

var mac = c.hmac_sha256(key, message)
var subkey = c.hkdf(salt, ikm, info, 32)
var sealed = aead.aead_seal(key, nonce, aad, plaintext)
var shared = cv.x25519(myPrivate, peerPublic)
```

## Implemented and vector-tested

- `crypto` - `sha256_raw` (via `std:hash`), `hmac_sha256` (RFC 4231),
  `hkdf`/`hkdf_extract`/`hkdf_expand` (RFC 5869), `crypto_hex`,
  `crypto_hex_decode`
- `chacha` - `chacha_block`, `chacha20_xor` (RFC 8439 2.3.2)
- `poly1305` - `poly1305` (RFC 8439 2.5.2)
- `aead` - `aead_seal`, `aead_open`, `aead_tag`, `crypto_eq` (round trip,
  wrong-AAD and tampered-ciphertext rejection)
- `curve25519` - `x25519`, `x25519_base` (RFC 7748 5.2 and 6.1 vectors)
- `der` - `der_next`, `der_content`, `der_tlv`, `der_oid`, `der_small_int`
- `x509` - `x509_parse` extracts the TBS bytes, signature algorithm/value,
  SubjectPublicKeyInfo, public key algorithm and subject/issuer CN from a
  real certificate fixture; `x509_verify_rsa` checks the signature against an
  issuer SPKI (self-signed verifies, a wrong issuer is rejected)
- `pem` - `pem_decode`, `pem_encode` (the PEM fixture decodes to the DER
  fixture and round-trips)
- `p256` - `ec_pub_from_spki`, `ecdsa_verify_p256`, `jac_mul`/`jac_add`
  (Jacobian arithmetic over F_p; the EC fixture verifies, a tampered TBS is
  rejected)
- `sha512` - `sha512`, `sha512_hex` (FIPS 180-4 vectors)
- `ed25519` - `ed25519_verify`, `ed_decompress`/`ed_encode`, Edwards
  arithmetic in extended coordinates (RFC 8032 vectors 1 and 2, [L]B =
  identity, tampered message and signature rejected)
- `tls` - `tls_client_handshake(fd, host)`: ClientHello (x25519,
  ChaCha20-Poly1305, SNI), ServerHello, full key schedule and record layer,
  server flight (EncryptedExtensions/Certificate/CertificateVerify/Finished)
  with certificate signature verification, client Finished and application
  keys. Verified against `openssl s_server` on Windows, Linux x64 and
  ARM64. Two conventions matter: the 0 inputs of the key schedule are
  Hash.length zero bytes, not empty strings.
- `rsa` - `rsa_pub_from_spki`, `rsa_verify_pkcs1`, `rsa_verify_pss` (RSASSA-PKCS1-v1_5 with
  SHA-256): the fixture verifies, and a tampered TBS or signature is
  rejected

## Roadmap to TLS

TLS is built in layers; each layer is independently testable:

1. **Primitives** (this package)
   - done: SHA-256, HMAC, HKDF, ChaCha20, Poly1305, ChaCha20-Poly1305,
     X25519
   - next: AES-GCM, Ed25519/ECDSA P-256 verify,
     RSA PKCS#1 v1.5/PSS verify (most certificates are RSA today)
2. **Encoding**: DER reader, X.509 certificate parsing and PEM done.
   Signature verification: RSA PKCS#1 v1.5 + SHA-256, ECDSA P-256 and
   Ed25519 all pass their vectors. Next: the TLS 1.3 handshake.
3. **TLS 1.3 handshake** (RFC 8446): done for the client against
   `openssl s_server` (handshake, record protection, certificate signature
   verification). Certificate trust is left to the caller; a trust store
   and the server side are the next steps.
4. **Transport integration**: `pkg:http` gets `https_get`/`https_serve`
   behind an explicit `tls` flag; nothing in the HTTP codec changes.

Start with TLS 1.3 (simpler handshake than 1.2) and x25519 +
ChaCha20-Poly1305 + Ed25519/Ecdsa-P256 for verification; add RSA and
AES-GCM when the first real certificate requires it.

## Porting references (license-safe)

These are permissive and safe to port with attribution:

- RFC 7748/8439/8446/5869/4231 - algorithm text and test vectors.
- BearSSL (MIT) - compact TLS/ECC reference.
- mbedTLS (Apache-2.0).
- Go `crypto/*` (BSD-3-Clause).
- TweetNaCl (public domain) and curve25519-donna (BSD).

Avoid GPL/AGPL sources (e.g. wolfSSL's GPL branch) and keep the license
notice of anything ported. The vectors above are the ground truth: a port is
correct only when it reproduces them.
