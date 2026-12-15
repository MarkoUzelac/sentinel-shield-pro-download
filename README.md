<p align="center"><img src="assets/images/sentinel-shield-pro-banner.jpg" alt="Sentinel Shield PRO banner" width="100%"></p>
<p align="center"><img src="assets/images/sentinel-shield-pro-icon.png" alt="Sentinel Shield PRO app icon" width="112"></p>
<h1 align="center">SENTINEL SHIELD PRO</h1>
<p align="center"><strong>UZY LABS · Android security and cellular-signal intelligence</strong></p>
<p align="center">
<a href="https://github.com/MarkoUzelac/sentinel-shield-pro-download/actions/workflows/website-validation.yml"><img alt="Website validation" src="https://github.com/MarkoUzelac/sentinel-shield-pro-download/actions/workflows/website-validation.yml/badge.svg?branch=main"></a>
<a href="https://github.com/MarkoUzelac/sentinel-shield-pro-download/actions/workflows/deploy-cloudflare-pages.yml"><img alt="Cloudflare Pages deployment" src="https://github.com/MarkoUzelac/sentinel-shield-pro-download/actions/workflows/deploy-cloudflare-pages.yml/badge.svg?branch=main"></a>
<img alt="Public catalogue" src="https://img.shields.io/badge/catalogue-public-success?style=flat-square">
<img alt="v1.0.4" src="https://img.shields.io/badge/v1.0.4-release%20candidate-orange?style=flat-square">
<img alt="Android" src="https://img.shields.io/badge/platform-Android-3DDC84?logo=android&logoColor=white&style=flat-square">
</p>

> **Release integrity:** this is the public product catalogue, documentation and download portal. The Android source remains private. No keystores, signing passwords, private API keys, Firebase service-account files or source environment files belong in this repository.

## Official portal

- **Live portal:** https://sentinel-shield-pro-download.pages.dev/
- **Download catalogue:** https://sentinel-shield-pro-download.pages.dev/download.html
- **Version history:** [docs/VERSIONS.md](docs/VERSIONS.md)
- **Validation register:** [docs/VALIDATION.md](docs/VALIDATION.md)
- **Checksums:** [download/SHA256SUMS.txt](download/SHA256SUMS.txt)
- **Signing certificate register:** [download/SIGNING-CERTS.txt](download/SIGNING-CERTS.txt)
- **Public releases:** [GitHub Releases](https://github.com/MarkoUzelac/sentinel-shield-pro-download/releases)

## Version catalogue

| Version | Package ID | Artifact / state | Public download |
|---|---|---|---|
| **1.0.4** | `com.uzylabs.sentinelshield.prosec` | Release candidate · versionCode 10004 · source/CI/signing gates pending | **Locked** — no verified public APK/AAB yet |
| 1.0.2 | `com.sentinelshield.pro` | `SentinelShieldPro-1.0.2.apk` · 6,802,059-byte DEBUG-signed legacy APK · versionCode 3 · minSdk 26 / targetSdk 35 | [Legacy test mirror](https://sentinel-apk-legacy-test.sentinel-shield-pro-download.pages.dev/download/legacy/) |
| 1.0.1 | `com.uzylabs.sentinelshield.prosec` | DEBUG/test build from Codemagic; artifact fetch returned HTTP 401 | [Build evidence](https://codemagic.io/app/6b20c0993d162a0192f20881/build/6b20cf0a6ec480f3788efdcd) — owner access may be required |
| 1.0.0 | `com.uzylabs.sentinelshield.prosec` | Private-source AAB exists; matching APK was not found in checked release folder | [AAB record](https://github.com/MarkoUzelac/Sentinel-shield-pro/blob/main/release/SentinelShieldPRO-1.0.0-release.aab) — private repository access required |

### v1.0.4 — release candidate, not yet downloadable

The requested candidate feature scope includes:

- Forensic CSV and JSON export with SHA-256 integrity information.
- Evidence & Reports export-format selection.
- Progressive `PathMeasure` signal-chart animation and Phosphor styling.
- Quick Settings tile for the IMSI scanner.

The primary source branch currently requires verification of the `ForensicDataExporter` and `ImsiScannerTileService` implementation and manifest registration. The private source workflow enforces these checks before a signed production package can be published. These requested features are not a substitute for source inspection, CI results or device testing.

**No v1.0.4 APK or AAB download link is enabled yet.** The release must pass source feature checks, tests, lint, package/version checks, production signer verification, SHA-256 generation and physical-device installation/upgrade testing.

### Important — 1.0.2 is not an update to the primary PRO app

Version 1.0.2 uses `com.sentinelshield.pro`; the primary PRO line uses `com.uzylabs.sentinelshield.prosec`. The 1.0.2 APK is signed with a DEBUG certificate. It is a separately identified legacy/test build, not a production release and not an in-place update for the primary package. Do not uninstall the primary production app to test it.

## Product scope

Sentinel Shield PRO is an Android application with a focus on device privacy, cellular visibility, RF/signal workflows, location-aware radar presentation and local security utilities. Availability of radio and sensor data depends on Android version, permissions, carrier implementation and device hardware.

## Release verification policy

A file is listed as a public production download only after:

1. The exact APK/AAB exists as a public repository or GitHub Release asset.
2. Package ID, versionName, versionCode and SDK information are inspected from that binary.
3. Its SHA-256 is computed from the exact published bytes.
4. APK/AAB signature verification passes and matches the approved signing identity.
5. The release passes physical-device installation and upgrade validation.
6. Website validation, deployment and unauthenticated public URL checks pass.

### Signing identity note

The available records show conflicting fingerprints for the original primary installation and the primary source's manifest. The mismatch must be resolved against the existing production keystore and original installed APK before enabling an update. A certificate fingerprint is public identity metadata; it is not a private key. Never publish keystore files or passwords.

## Related repositories

- **Private Android source:** [MarkoUzelac/Sentinel-shield-pro](https://github.com/MarkoUzelac/Sentinel-shield-pro)
- **Public download catalogue:** [MarkoUzelac/sentinel-shield-pro-download](https://github.com/MarkoUzelac/sentinel-shield-pro-download)

## Croatian

Ovo je javni katalog i portal za Sentinel Shield PRO. Verzija 1.0.4 trenutačno je release kandidat, bez potvrđenog javnog APK/AAB download linka. Verzija 1.0.2 dostupna je samo kao zasebna DEBUG/legacy aplikacija s drugim package ID-em — nije nadogradnja primarne produkcijske aplikacije. Izvorni Android kod i signing ključevi ostaju privatni.