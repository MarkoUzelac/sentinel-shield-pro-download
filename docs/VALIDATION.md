# Validation register — v1.0.1

| Gate | State | Evidence |
|---|---|---|
| Static portal structure | PENDING | GitHub Actions validation workflow |
| Homepage and download page | PENDING | Preview HTTP checks |
| Android validation build | BLOCKED | GitHub-hosted runner allocation fails with `startup_failure` before jobs are created |
| Uploaded v1.0.1 debug APK identity | VERIFIED | Package `com.uzylabs.sentinelshield.prosec`, versionName `1.0.1`, versionCode `10100`, target SDK 36 |
| Uploaded v1.0.1 APK debuggable flag | VERIFIED | `debuggable=true`; test-only |
| Uploaded v1.0.1 APK signer | VERIFIED | Android Debug certificate SHA-256: `1502363C0F60A83377B6BDC1F89E8503E256B0BFB36CE0B918ABFF5F6613F6BC` |
| Uploaded v1.0.1 APK file SHA-256 | VERIFIED | `9e68c01f79286a9cbb2f7f2a2631ef332850d7d0fa58e5926e00c9e0c3c12371` |
| Uploaded unit-test report | VERIFIED | 89 tests, 0 failures, 0 skipped |
| Uploaded lint report | VERIFIED | 0 errors, 56 warnings; priority remediation remains open |
| Original v1.0.0 APK SHA-256 | VERIFIED | `ab9371a35a8f14c086a0a79f719a42a806ce7e40460c99d71b2f6d7cc26a2364` |
| Original v1.0.0 signer certificate | VERIFIED | EF fingerprint recorded in `download/SIGNING-CERTS.txt`; matched against owner-supplied original APK |
| v1.0.1 production signer/private key | BLOCKED | Matching original private key or Android-verified signing lineage not recovered |
| v1.0.1 production SHA256 | BLOCKED | Final production APK required |
| Physical-device installation | NOT RUN | Requires supported Android device |
| Upgrade validation | NOT RUN | Requires EF-signed candidate and installed prior application |
| Public test APK asset | NOT PUBLISHED | Inspected metadata is shown on the portal; binary is not hosted |
| Public production download asset | BLOCKED | Requires verified production APK |
| Cloudflare preview | NOT RUN | Pages project is manually deployed; new preview not published |

The supplied APK is a DEBUG/TEST artifact, not a production release. Its package/version identity matches the candidate, but its Android Debug signer does not match the EF production signer. Do not install it over an EF-signed installation. The debug APK is not linked or published from the portal.

Do not convert a pending or blocked state to PASS without linked evidence. The verified v1.0.0 fingerprint is certificate identity evidence only; it does not recover the private key or authorize a v1.0.1 production build.
