# Validation register — v1.0.1

| Gate | State | Evidence |
|---|---|---|
| Static portal structure | PASS (prior run #31; new revision pending revalidation) | GitHub Actions website validation |
| Homepage and download page | SOURCE UPDATED; DEPLOYMENT PENDING | Homepage and download page now reference the verified DEBUG/TEST artifact; verify the live Cloudflare routes after deployment. |
| Android validation build | PASS | [Codemagic build](https://codemagic.io/app/6b20c0993d162a0192f20881/build/6b20cf0a6ec480f3788efdcd), commit `fa3e9f1c33577c2db335d90e004a4ca9cca896cd` |
| APK production build | DEBUG/TEST PASS; PRODUCTION BLOCKED | `SentinelShieldPRO-1.0.1-debug.apk` generated; not EF-signed |
| Package/version identity | PASS | `com.uzylabs.sentinelshield.prosec`, version 1.0.1, code 10100 |
| Original v1.0.0 APK SHA-256 | VERIFIED | ab9371a35a8f14c086a0a79f719a42a806ce7e40460c99d71b2f6d7cc26a2364 |
| Original v1.0.0 signer certificate | VERIFIED | EF fingerprint recorded in `download/SIGNING-CERTS.txt`; matched against owner-supplied original APK |
| v1.0.1 production signer/private key | BLOCKED | Matching original private key or Android-verified signing lineage not recovered |
| v1.0.1 SHA256 | DEBUG: GENERATED & SELF-CHECKED; PRODUCTION: BLOCKED | Build verified the generated checksum; numeric DEBUG digest not yet copied into public register. |
| Android 17 / API 37.2 emulator install-and-launch smoke test | PENDING | Added to Codemagic workflow on source branch; new emulator run not yet confirmed |\n| Physical-device installation | NOT RUN | Requires supported Android device |
| Upgrade validation | NOT RUN | Requires signed candidate and installed prior application |
| Public DEMO download asset | DEBUG/TEST AVAILABLE; PRODUCTION BLOCKED | [DEMO APK](https://api.codemagic.io/artifacts/c5b62fa5-8e54-4c87-877d-44f51187e19d/09e36d60-70e9-4389-9c6c-661a018750bd/SentinelShieldPRO-1.0.1-debug.apk); direct URL tested signed-out. |
| Cloudflare Pages auto-deploy workflow | CONFIGURED; TOKEN REQUIRED | `.github/workflows/deploy-cloudflare-pages.yml`; repository secret `CLOUDFLARE_API_TOKEN` with Pages:Edit required |\n| Cloudflare Pages public route verification | PENDING | Direct Upload API reports deployment success; public route verification remains blocked by browser/DNS access in this session |

Do not convert a pending or blocked state to PASS without linked evidence. The verified v1.0.0 fingerprint is certificate identity evidence only; it does not recover the private key or authorize a v1.0.1 build.
