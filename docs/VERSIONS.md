# Sentinel Shield PRO — version catalogue

This catalogue consolidates the versions that were located across the owner's accessible repositories. It is a release inventory, not a claim that every variant is compatible with every installation.

| Version | Repository / artifact evidence | Package ID | SDK range | Signing / release state |
|---|---|---|---|---|
| 1.0.0 | Private primary repo `MarkoUzelac/Sentinel-shield-pro`; `release/SentinelShieldPRO-1.0.0-release.aab` exists. The manifest references an APK path that is absent from the checked release directory. | `com.uzylabs.sentinelshield.prosec` | min 24; target 36 per manifest | Production/signing records conflict: AEC fingerprint in primary manifest versus EF original installed-app fingerprint in the public portal register. Do not publish a production APK until reconciled. |
| 1.0.1 | Private primary source; Codemagic build `6b20cf0a6ec480f3788efdcd`; source commit `fa3e9f1c33577c2db335d90e004a4ca9cca896cd`. | `com.uzylabs.sentinelshield.prosec` | min 24; target 37 candidate | DEBUG-signed test build. SDK installation, Gradle compilation, unit tests, lint, package/version identity, alignment and debug signature checks were reported as PASS. Public artifact fetch returned HTTP 401; no public mirror. |
| 1.0.2 | Private variant repo `MarkoUzelac/SentinelShieldPro`; `release/SentinelShieldPro-1.0.2.apk`; 6,802,059 bytes. | `com.sentinelshield.pro` | min 26; target 35 | Debug certificate, versionCode 3. Separate package. Not an update for `com.uzylabs.sentinelshield.prosec`; not production or Play upload. |

## Direct artifact records

- 1.0.0 AAB (private source; owner access required): https://github.com/MarkoUzelac/Sentinel-shield-pro/blob/main/release/SentinelShieldPRO-1.0.0-release.aab
- 1.0.1 Codemagic test build: https://codemagic.io/app/6b20c0993d162a0192f20881/build/6b20cf0a6ec480f3788efdcd
- 1.0.2 APK (private source; owner access required): https://github.com/MarkoUzelac/SentinelShieldPro/raw/refs/heads/main/release/SentinelShieldPro-1.0.2.apk

## Compatibility rule

Android package identity and signing identity both matter. The 1.0.2 applicationId differs from the primary PRO package. The 1.0.1 test APK has the primary package ID but uses DEBUG signing, not the original production signer. Neither can be presented as a verified production update to the original installed application.

## Publication rule

A file is listed as a public download only after it exists in the public repository or its public GitHub Release, has a nonzero asset size, has a published SHA-256, and has the expected APK signer. A URL that requires access to a private source repository is an owner-access link, not a public download.