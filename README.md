<p align="center"><img src="assets/images/sentinel-shield-pro-banner.jpg" alt="Sentinel Shield PRO banner" width="100%"></p>
<p align="center"><img src="assets/images/sentinel-shield-pro-icon.png" alt="Sentinel Shield PRO app icon" width="112"></p>
<h1 align="center">SENTINEL SHIELD PRO</h1>
<p align="center"><strong>UZY LABS · Android security and cellular-signal intelligence</strong></p>
<p align="center">
<a href="https://github.com/MarkoUzelac/sentinel-shield-pro-download/actions/workflows/website-validation.yml"><img alt="Website validation" src="https://github.com/MarkoUzelac/sentinel-shield-pro-download/actions/workflows/website-validation.yml/badge.svg?branch=main"></a>
<a href="https://github.com/MarkoUzelac/sentinel-shield-pro-download/actions/workflows/deploy-cloudflare-pages.yml"><img alt="Cloudflare Pages deployment" src="https://github.com/MarkoUzelac/sentinel-shield-pro-download/actions/workflows/deploy-cloudflare-pages.yml/badge.svg?branch=main"></a>
<img alt="Public catalogue" src="https://img.shields.io/badge/catalogue-public-success?style=flat-square">
<img alt="Production status" src="https://img.shields.io/badge/production-download-locked-red?style=flat-square">
<img alt="Android" src="https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white&style=flat-square">
</p>

> **Release integrity notice:** this repository is the public product catalogue, documentation and download portal. It does not publish private Android source code, environment files, signing keystores or credentials.

## Downloads

**The public APK mirror is not yet complete.** The buttons below point to the existing source artifacts and are explicitly labelled where GitHub authentication is required. They must not be interpreted as public unauthenticated downloads.

| Version | Android package | Artifact | Download / evidence | Status |
|---|---|---|---|---|
| 1.0.0 | `com.uzylabs.sentinelshield.prosec` | AAB exists in private source repository; matching public APK was not found | [AAB record — repository access required](https://github.com/MarkoUzelac/Sentinel-shield-pro/blob/main/release/SentinelShieldPRO-1.0.0-release.aab) | Not mirrored; signer records need reconciliation |
| 1.0.1 | `com.uzylabs.sentinelshield.prosec` | DEBUG APK, 88.44 MB | [Open Codemagic build](`https://codemagic.io/app/6b20c0993d162a0192f20881/build/6b20cf0a6ec480f3788efdcd`) | Build checks passed; artifact endpoint returned HTTP 401 |
| 1.0.2 | `com.sentinelshield.pro` | APK, 6,802,059 bytes | [Download APK — source repository access required](`https://github.com/MarkoUzelac/SentinelShieldPro/raw/refs/heads/main/release/SentinelShieldPro-1.0.2.apk`) | Debug-signed legacy variant; different package |

### Important: v1.0.2 is not an update to the installed PRO app

Version 1.0.2 uses package ID `com.sentinelshield.pro`, while the primary PRO line uses `com.uzylabs.sentinelshield.prosec`. The 1.0.2 APK is signed with an Android debug certificate. It is not a production release, not a Play upload key and not an in-place update for the primary package.

**Production downloads stay locked** until an APK/AAB is built from the primary source line, verified against the correct production signing identity, and tested as an upgrade. Do not uninstall a production installation just to test a separately signed debug build.

## Product scope

Sentinel Shield PRO is an Android application with a focus on device privacy, cellular visibility, RF/signal workflows, location-aware radar presentation and local security utilities. Availability of radio and sensor data depends on Android version, permissions, carrier implementation and device hardware.

## Release verification

- Primary PRO package: `com.uzylabs.sentinelshield.prosec`
- Primary minimum Android: API 24 / Android 7.0
- Primary v1.0.1 debug candidate: versionCode 10100; build source commit `fa3e9f1c33577c2db335d90e004a4ca9cca896cd`
- Alternate v1.0.2 package: `com.sentinelshield.pro`; versionCode 3; minSdk 26; targetSdk 35
- v1.0.2 source-declared APK SHA-256: `f92f8dfce4536c209723a5b3a48c8eb0ab254e98410484ce2860ad61658960a3`
- v1.0.2 debug signer SHA-256: `BE:BF:FA:9C:57:74:66:77:23:79:88:1E:71:46:CA:16:A1:9A:B0:F9:65:58:BF:9A:22:3A:C4:35:4E:75:A5:53`

See [version history](docs/VERSIONS.md), [validation register](docs/VALIDATION.md), [checksum register](download/SHA256SUMS.txt) and [signing certificate register](download/SIGNING-CERTS.txt).

## Website

- Live portal: https://sentinel-shield-pro-download.pages.dev/
- Download page: https://sentinel-shield-pro-download.pages.dev/download.html
- GitHub repository: https://github.com/MarkoUzelac/sentinel-shield-pro-download

The static portal is deployed to Cloudflare Pages. The deployment workflow now recognises `.apk` files and serves them using the Android package MIME type when a verified binary is placed in the repository.

## Public / private boundary

This repository intentionally contains public-facing release documentation, the product icon, banner and portal HTML. The Android source repositories remain private. Never copy `.env` files, keystores, passwords, private API keys, Firebase service-account credentials or signing secrets into this repository.

## Croatian

Ovo je javni katalog i portal za Sentinel Shield PRO. Javni mirror APK datoteke 1.0.2 još nije dovršen; trenutna poveznica vodi na izvorni privatni repozitorij i zahtijeva pristup. Verzija 1.0.2 ima drugi Android package i debug-potpis — nije produkcijska nadogradnja glavne aplikacije.