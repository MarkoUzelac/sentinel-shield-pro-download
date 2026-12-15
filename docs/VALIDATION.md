# Validation register

**Audit date:** 2026-12-15

## Public catalogue / portal

| Gate | State | Notes |
|---|---|---|
| Canonical public repository | PASS | `MarkoUzelac/sentinel-shield-pro-download` is public. |
| Product icon and banner | PRESENT | Public portal assets are referenced by README and site pages. |
| Consolidated version catalogue | UPDATED IN REVIEW BRANCH | Versions 1.0.0–1.0.4 are distinguished by package, artifact and signing state. |
| v1.0.2 legacy/test mirror | PASS — REVIEW PREVIEW | Exact 6,802,059-byte DEBUG-signed APK is represented by 13 segments; browser reassembles and checks the recorded SHA-256 before download. This is not a primary production build. |
| v1.0.1 public APK | BLOCKED | Codemagic artifact fetch returned HTTP 401; no unauthenticated public APK asset was verified. |
| v1.0.0 public APK | NOT FOUND | The checked private release folder contained the AAB and metadata, not the APK path previously claimed in an older README. |
| v1.0.4 production APK/AAB | LOCKED / NOT BUILT HERE | No v1.0.4 binary, checksum or validated signer is present in the public catalogue. |
| Production download status | LOCKED | Primary package signer records conflict and physical-device upgrade evidence is outstanding. |

## v1.0.4 candidate checks

- Candidate package: `com.uzylabs.sentinelshield.prosec`
- Candidate versionName: `1.0.4`
- Derived versionCode: `10004`
- Candidate scope supplied by owner: forensic CSV/JSON export with SHA-256 information; Evidence & Reports export dialog; animated signal chart with PathMeasure/Phosphor styling; IMSI Quick Settings TileService.
- Inspected source configuration: JDK 17; Gradle Wrapper 9.3.1; AGP 9.1.1; Kotlin 2.4.21; compileSdk 36.1; minSdk 24; targetSdk 36.
- The inspected primary source revision contained the chart component and PathMeasure/Phosphor references, but GitHub code search did not find `ForensicDataExporter` or `ImsiScannerTileService`. The updated source release workflow explicitly checks both identifiers and TileService manifest declarations before a production build.
- The workflow file has been staged in a private source branch. This register does not claim that GitHub Actions has run or passed.

## Signing identity — unresolved

The original primary installation signer is recorded as EF:D2:10:81:1D:FD:78:F9:BA:9D:22:D1:6C:A2:25:59:A0:81:BB:B9:76:E4:8F:B6:0D:98:F1:F1:48:D8:FD:43 in the existing portal record. The primary source manifest separately records AEC65B73CD4065461A934C17C43F588776F129300FE0AE4309D530C6C4C9B4D5. These values differ and must not be treated as interchangeable.

The workflow requires the protected `PRODUCTION_CERT_SHA256` variable to match the actual existing keystore signer. Do not set it until the original APK and keystore lineage are confirmed.

## Required production gates

1. The exact APK/AAB is generated from the intended source commit.
2. Package ID, versionName, versionCode and SDK information are extracted from that binary.
3. Unit tests and Android lint pass on the same source revision.
4. v1.0.4 feature inventory passes, including TileService manifest declarations.
5. The existing production keystore signs the APK/AAB; both fingerprints match the approved signer record.
6. SHA-256 checksums are generated from the exact published bytes.
7. Physical-device installation and upgrade validation pass.
8. GitHub Actions validation, Cloudflare Pages deployment and unauthenticated public URL checks pass.

No gate is inferred from source-code descriptions or screenshots alone.