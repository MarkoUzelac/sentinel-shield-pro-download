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

> **Release integrity notice:** this repository is the public product catalogue, documentation and download portal. It does not publish private Android source code, environment files, signing keystores or credentials.

## All releases

The [complete download archive](https://sentinel-shield-pro-download.pages.dev/download.html) lists every located version and explicitly distinguishes public downloads from owner-only source artifacts.

| Version | Android package | Artifact evidence | State |
|---|---|---|---|
| 1.0.4 | `com.uzylabs.sentinelshield.prosec` | Candidate record only; no verified APK/AAB + checksum + signer bundle in this public portal | Candidate / no public download |
| 1.0.1 | `com.uzylabs.sentinelshield.prosec` | DEBUG Codemagic build; artifact retrieval previously returned HTTP 401 | Test build / no public APK |
| 1.0.2 | `com.sentinelshield.pro` | DEBUG-signed APK, 6,802,059 bytes; owner-access source file | Legacy alternate package / not an update to primary PRO |
| 1.0.0 | `com.uzylabs.sentinelshield.prosec` | Private-source AAB exists; APK is mentioned in build manifest but was absent from inspected release directory | Original production records / no public APK |

### Compatibility and safety

- The primary PRO package is `com.uzylabs.sentinelshield.prosec`.
- Version 1.0.2 uses a different application ID, `com.sentinelshield.pro`, and a DEBUG certificate. It installs as a separate application and is not an update for the primary PRO app.
- Version 1.0.1 is a DEBUG candidate. It must not be used as an in-place update over a production-signed installation.
- Version 1.0.0's AAB is not a directly installable APK. Source signing records indicate an RSA-4096 release certificate; later candidate device/upgrade validation remains necessary.
- Version 1.0.4 is listed as a candidate only. No verified distributable binary has been published to this portal.

## Integrity registers

- [Version history](docs/VERSIONS.md)
- [Validation register](docs/VALIDATION.md)
- [SHA-256 checksum register](download/SHA256SUMS.txt)
- [Signing certificate register](download/SIGNING-CERTS.txt)
- [Release process](docs/RELEASE_PROCESS.md)
- [Security policy](docs/SECURITY.md)

## Product scope

Sentinel Shield PRO is an Android application with a focus on device privacy, cellular visibility, RF/signal workflows, location-aware radar presentation and local security utilities. Availability of radio and sensor data depends on Android version, permissions, carrier implementation and device hardware.

## Website

- Live portal: https://sentinel-shield-pro-download.pages.dev/
- [All releases and downloads](https://sentinel-shield-pro-download.pages.dev/download.html)
- GitHub repository: https://github.com/MarkoUzelac/sentinel-shield-pro-download

The static portal is deployed to Cloudflare Pages. The deployment workflow recognises `.apk` files and serves them using the Android package MIME type when a verified binary is placed in the repository.

## Public / private boundary

This repository intentionally contains public-facing release documentation, the product icon, banner and portal HTML. The Android source repositories remain private. Never copy `.env` files, keystores, passwords, private API keys, Firebase service-account credentials or signing secrets into this repository.

## Croatian

Ovo je javni katalog svih pronađenih verzija Sentinel Shield PRO. Trenutačno nema potvrđenog javnog APK mirrora. Verzija 1.0.2 je debug-potpisana i koristi drugi Android package; 1.0.0 AAB nije instalacijski APK. Produkcijska nadogradnja ostaje zaključana dok se ne objavi točan binarni artefakt i potvrde checksum i potpis.
