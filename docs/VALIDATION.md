# Validation register — v1.0.1

| Gate | State | Evidence |
|---|---|---|
| Static portal structure | PENDING | GitHub Actions validation workflow |
| Homepage and download page | PENDING | Preview HTTP checks |
| Android validation build | BLOCKED | GitHub-hosted runner allocation fails with `startup_failure` before jobs are created; Codemagic workflow configured but not yet started |\n| Candidate target SDK | PREPARED | API 37 in the v1.0.1 lint-cleanup branch; not yet verified by a completed build |
| APK production build | BLOCKED | No signed v1.0.1 artifact |
| Package/version identity | PENDING | Must be verified on final v1.0.1 APK/AAB |
| Original v1.0.0 APK SHA-256 | VERIFIED | ab9371a35a8f14c086a0a79f719a42a806ce7e40460c99d71b2f6d7cc26a2364 |
| Original v1.0.0 signer certificate | VERIFIED | EF fingerprint recorded in `download/SIGNING-CERTS.txt`; matched against owner-supplied original APK |
| v1.0.1 production signer/private key | BLOCKED | Matching original private key or Android-verified signing lineage not recovered |
| v1.0.1 SHA256 | BLOCKED | Final production APK required |
| Physical-device installation | NOT RUN | Requires supported Android device |
| Upgrade validation | NOT RUN | Requires signed candidate and installed prior application |
| Public download asset | BLOCKED | Requires verified production APK |
| Cloudflare preview | NOT RUN | Pages project is manually deployed; new preview not published |

Do not convert a pending or blocked state to PASS without linked evidence. The verified v1.0.0 fingerprint is certificate identity evidence only; it does not recover the private key or authorize a v1.0.1 build.
