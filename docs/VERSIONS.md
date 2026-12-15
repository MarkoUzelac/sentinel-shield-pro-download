# Sentinel Shield PRO — complete version catalogue

This archive lists every version/candidate found during the December 15, 2026 repository review. Listing a version does not imply that a public installable APK exists.

| Version | Primary/variant package | Artifact and status |
|---|---|---|
| 1.0.4 | `com.uzylabs.sentinelshield.prosec` | Candidate track mentioned in release workflow; no verified APK/AAB + checksum + signer bundle was located in the public download portal. No public download. |
| 1.0.2 | `com.sentinelshield.pro` | Legacy alternate APK source record: 6,802,059 bytes, versionCode 3, minSdk 26, targetSdk 35. Debug-signed. Source is private; not mirrored publicly. Different application ID; cannot update the primary PRO app. |
| 1.0.1 | `com.uzylabs.sentinelshield.prosec` | Codemagic DEBUG build candidate, versionCode 10100; build/unit/lint/alignment checks were reported as passing. Artifact retrieval returned HTTP 401; no public APK mirror. |
| 1.0.0 | `com.uzylabs.sentinelshield.prosec` | Private-source AAB exists (31,383,281 bytes). The source BUILD_MANIFEST refers to an APK path, but the inspected release directory did not contain that APK. AAB is not a directly installable APK. |

## Source artifact evidence

- Primary private source repository: `MarkoUzelac/Sentinel-shield-pro`.
- 1.0.0 AAB: [owner-access source file](https://github.com/MarkoUzelac/Sentinel-shield-pro/blob/main/release/SentinelShieldPRO-1.0.0-release.aab).
- 1.0.0 manifest SHA-256 for the APK path: `2bc39cf999c1dfa5028c63303d1fd7acc67d2b4cf5e5bc5c9cc675c68dc55c46`; the corresponding APK binary was not present in the inspected release listing. Do not treat this as verified public APK checksum.
- 1.0.0 AAB SHA-256 declared in build manifest: `23d3f44a4a24d1c40ec8eea80b0d84796b317b7a417d00a71889b2d5d31183cf`.
- 1.0.0 recorded production certificate SHA-256: `AEC65B73CD4065461A934C17C43F588776F129300FE0AE4309D530C6C4C9B4D5`. This is source verification evidence, not proof that a public APK binary has been published.
- 1.0.1 Codemagic build evidence: https://codemagic.io/app/6b20c0993d162a0192f20881/build/6b20cf0a6ec480f3788efdcd.
- 1.0.2 private APK source: https://github.com/MarkoUzelac/SentinelShieldPro/blob/main/release/SentinelShieldPro-1.0.2.apk.
- 1.0.2 source-declared APK SHA-256: `f92f8dfce4536c209723a5b3a48c8eb0ab254e98410484ce2860ad61658960a3`; recompute from exact bytes before publishing a mirror.
- 1.0.2 debug signer SHA-256: `BE:BF:FA:9C:57:74:66:77:23:79:88:1E:71:46:CA:16:A1:9A:B0:F9:65:58:BF:9A:22:3A:C4:35:4E:75:A5:53`.

## Compatibility and publication rules

Android updates require both an identical application ID and a compatible signing identity. The 1.0.2 alternate package and debug signing prevent it being an update to the primary PRO installation. The 1.0.1 DEBUG candidate is also not a valid production in-place update.

A file is labelled a public download only after it exists in this public repository or a public GitHub Release, has a nonzero asset size, a checksum calculated from the exact published bytes, and a verified APK signer. Private source URLs are owner-access links, not public downloads.

Production publication for the primary package remains locked until the exact signed release binary has passed checksum, signer, physical-device install and upgrade checks.
