# Signing key

`rikkahub-clean.p12` is a **public debug-style signing key**, committed on purpose so that every
build of this fork shares one identity and a new APK installs straight over the previous one.

| | |
|---|---|
| File | `rikkahub-clean.p12` (PKCS#12) |
| Alias | `rikkahub-clean` |
| Store and key password | `rikkahub-clean` |
| Subject | `CN=RikkaHub clean (debug key), O=rikkahub-clean, C=IN` |
| SHA-256 fingerprint | `29:59:DE:1B:9D:02:7B:B2:D1:3C:47:C4:B4:51:5E:72:D6:AC:F4:12:B4:90:5D:DA:87:C3:58:5B:8D:26:06:DF` |
| Valid until | 2054-04-17 |
| Key | RSA 4096, `digitalSignature`, `CA:FALSE` |

## What this means

- **Updates install in place.** The same key signs every build, so you do not uninstall between
  releases.
- **The signature proves nothing about who built the APK.** The private key is in this public
  repository, so anyone can sign a file with it. Trust the release only because you downloaded it
  from this repository and its `SHA256SUMS.txt` matches — not because the signature is present.
- Signing with a debug *key* does not make the app debuggable. Builds are release builds:
  minified and not debuggable.

## Replacing it

Either drop your own keystore in this directory under the same filename and password, or add the
`KEYSTORE_B64` / `KEYSTORE_PASS` / `KEYSTORE_ALIAS` repository secrets, which take precedence over
this file. Either way the signing identity changes, so the first install after switching needs an
uninstall of the old copy.
