<p align="center"><img src="assets/images/sentinel-shield-pro-banner.jpg" alt="Sentinel Shield PRO banner" width="100%"></p>
<p align="center"><img src="assets/images/sentinel-shield-pro-icon.png" alt="Sentinel Shield PRO app icon" width="112"></p>
<h1 align="center">SENTINEL SHIELD PRO</h1>
<p align="center"><strong>UZY LABS · Android security and cellular-signal intelligence</strong></p>
<p align="center">
<a href="https://github.com/MarkoUzelac/sentinel-shield-pro-download/actions/workflows/website-validation.yml"><img alt="Website validation" src="https://github.com/MarkoUzelac/sentinel-shield-pro-download/actions/workflows/website-validation.yml/badge.svg?branch=main"></a>
<a href="https://github.com/MarkoUzelac/sentinel-shield-pro-download/actions/workflows/deploy-cloudflare-pages.yml"><img alt="Cloudflare Pages deployment" src="https://github.com/MarkoUzelac/sentinel-shield-pro-download/actions/workflows/deploy-cloudflare-pages.yml/badge.svg?branch=main"></a>
<img alt="Public catalogue" src="https://img.shields.io/badge/catalogue-public-success?style=flat-square">
<img alt="APK mirror" src="https://img.shields.io/badge/public%20APK-mirror%20pending-orange?style=flat-square">
<img alt="Android" src="https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white&style=flat-square">
</p>

> **Release integrity notice:** this is the public product catalogue and download portal. Android source code, environment files, signing keystores and credentials remain private.

## All releases

The [complete release archive](https://sentinel-shield-pro-download.pages.dev/download.html) covers every located version.

| Version | Package ID | Artifact status |
|---|---|---|
| 1.0.4 | `com.uzylabs.sentinelshield.prosec` | Candidate record only; no verified APK/AAB + checksum + signer bundle published in this portal |
| 1.0.2 | `com.sentinelshield.pro` | DEBUG-signed legacy APK record, 6,802,059 bytes; separate package; owner-access source only |
| 1.0.1 | `com.uzylabs.sentinelshield.prosec` | DEBUG Codemagic build candidate; artifact retrieval previously returned HTTP 401 |
| 1.0.0 | `com.uzylabs.sentinelshield.prosec` | Private-source AAB exists; APK is mentioned in manifest but was absent from inspected release directory |

### Compatibility and safety

- 1.0.2 uses a different application ID and cannot update the primary PRO app.
- 1.0.1 is DEBUG-signed and must not be used as an in-place production update.
- 1.0.0 AAB is not a directly installable APK. Source signing records indicate RSA-4096 release signing, but no public APK binary was verified.
- 1.0.4 remains a candidate until its distributable artifact, checksum and signer are verified.

## Integrity registers

- [Version history](docs/VERSIONS.md)
- [Validation register](docs/VALIDATION.md)
- [SHA-256 checksum register](download/SHA256SUMS.txt)
- [Signing certificate register](download/SIGNING-CERTS.txt)
- [Release process](docs/RELEASE_PROCESS.md)
- [Security policy](docs/SECURITY.md)

## Website

- Live portal: https://sentinel-shield-pro-download.pages.dev/
- [All releases and downloads](https://sentinel-shield-pro-download.pages.dev/download.html)
- GitHub repository: https://github.com/MarkoUzelac/sentinel-shield-pro-download

The deploy workflow supports APK files using Android's package MIME type. An APK becomes a public download only after the actual binary is committed or attached to a public GitHub Release and verified.

## Public / private boundary

This repository contains public-facing release documentation, branding and portal files. Never copy `.env` files, keystores, passwords, private API keys, Firebase service-account credentials or signing secrets into it.

## Croatian

Ovo je javni katalog svih pronađenih verzija. Trenutačno nema potvrđenog javnog APK mirrora. Verzija 1.0.2 je debug-potpisana i koristi drugi Android package; 1.0.0 AAB nije instalacijski APK. Produkcijska nadogradnja ostaje zaključana dok se ne objavi točan binarni artefakt i potvrde checksum i potpis.
