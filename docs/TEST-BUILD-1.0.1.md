# Sentinel Shield PRO v1.0.1 — supplied debug artifact

This record describes the APK supplied for inspection. It is not a production release.

- Package: `com.uzylabs.sentinelshield.prosec`
- Version: `1.0.1`
- Version code: `10100`
- minSdk: 24
- targetSdk / compileSdk: 36
- Debuggable: `true`
- Size: 90,687,954 bytes
- APK SHA-256: `9e68c01f79286a9cbb2f7f2a2631ef332850d7d0fa58e5926e00c9e0c3c12371`
- Signer certificate SHA-256: `1502363C0F60A83377B6BDC1F89E8503E256B0BFB36CE0B918ABFF5F6613F6BC`
- Signer subject: `CN=Android Debug, O=Android, C=US`

## Test evidence supplied alongside the APK

- Unit tests: 89 passed, 0 failed, 0 skipped.
- Lint: 0 errors, 56 warnings.

These reports are uploaded evidence but do not prove that the APK and reports were produced from the same commit. The APK's embedded manifest and signer were inspected directly.

## Distribution decision

The APK is DEBUG/TEST ONLY and is not uploaded to the public download portal. Its signer does not match the EF production certificate. Android will reject it as an update over the EF-signed production installation. Do not uninstall the production app to test this build unless the user explicitly accepts possible local-data loss.

The official production download remains disabled until the original EF signing key (or valid Android signing lineage) is recovered and the final signed build passes package, signer, checksum and device-upgrade validation.
