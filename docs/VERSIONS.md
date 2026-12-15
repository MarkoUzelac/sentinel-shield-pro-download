# Sentinel Shield PRO — version catalogue

This public catalogue records the versions located in the owner's accessible repositories. It is an artifact inventory, not a claim that every build is compatible with every installation.

| Version | Android package | Version code / SDK | Artifact and evidence | Signing / release state |
|---|---|---|---|---|
| **1.0.4** | `com.uzylabs.sentinelshield.prosec` | planned code 10004; minSdk 24; compileSdk 36.1; targetSdk 36 in the inspected primary build configuration | Candidate release scope: forensic CSV/JSON export, SHA-256 integrity information, signal chart animation and IMSI Quick Settings tile | **RELEASE CANDIDATE / DOWNLOAD LOCKED.** The current primary source inspection did not find `ForensicDataExporter` or `ImsiScannerTileService`; release feature gate is designed to fail until they exist and are registered. No public APK/AAB checksum or release signature is approved. |
| 1.0.2 | `com.sentinelshield.pro` | code 3; minSdk 26; targetSdk 35 | 6,802,059-byte APK in alternate private source repository; mirrored as 13 Base64 segments on the legacy review branch | DEBUG certificate. Separate package. Not an update for `com.uzylabs.sentinelshield.prosec`; not production or a Play upload key. |
| 1.0.1 | `com.uzylabs.sentinelshield.prosec` | code 10100; minSdk 24; targetSdk 37 candidate | Private primary source; Codemagic build `6b20cf0a6ec480f3788efdcd`; source commit `fa3e9f1c33577c2db335d90e004a4ca9cca896cd` | DEBUG/test build. Build/unit-test/lint/package/version/alignment/debug-signature checks were reported as passed. Public artifact fetch returned HTTP 401; no public APK mirror. |
| 1.0.0 | `com.uzylabs.sentinelshield.prosec` | minSdk 24; targetSdk 36 per inspected manifest/configuration | Private primary repository contains `release/SentinelShieldPRO-1.0.0-release.aab`; matching APK was not found in the checked release folder | Signing records conflict: source manifest AEC fingerprint vs EF fingerprint recorded for original installed APK. Do not publish an update until signing lineage is reconciled. |

## Direct artifact records

- 1.0.4: no public artifact yet. Track the [private Android CI workflow](https://github.com/MarkoUzelac/Sentinel-shield-pro/actions/workflows/release.yml) and this public portal's release register.
- 1.0.0 AAB (private source; owner access required): https://github.com/MarkoUzelac/Sentinel-shield-pro/blob/main/release/SentinelShieldPRO-1.0.0-release.aab
- 1.0.1 Codemagic build evidence: https://codemagic.io/app/6b20c0993d162a0192f20881/build/6b20cf0a6ec480f3788efdcd
- 1.0.2 legacy DEBUG mirror (review preview): https://sentinel-apk-legacy-test.sentinel-shield-pro-download.pages.dev/download/legacy/

## Compatibility and installation rule

Both Android package identity and signing identity matter. Version 1.0.2 has a different applicationId. Version 1.0.1 has the primary package ID but is DEBUG-signed, not the original production signer. Neither is a verified production update to the original installed application.

## Publication rule

A production file is listed as publicly downloadable only after it exists as a public APK/GitHub Release asset, has a nonzero asset size, has an independently calculated SHA-256, passes signature verification against the approved production signer, and passes device installation/upgrade testing. A private-repository URL is an owner-access link, not a public download.