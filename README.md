# Sentinel Shield PRO — UZY LABS

Public DEMO / DEBUG download portal for Sentinel Shield PRO.

## Current public artifact

**v1.0.1 DEMO / DEBUG** — available for testing, not a production update.

- Package: `com.uzylabs.sentinelshield.prosec`
- Version: `1.0.1`
- Version code: `10100`
- Minimum Android: API 24 / Android 7.0
- Target SDK: API 37 / Android 17
- File: `SentinelShieldPRO-1.0.1-debug.apk` (88.44 MB)
- [Open the verified Codemagic DEMO build](https://codemagic.io/app/6b20c0993d162a0192f20881/build/6b20cf0a6ec480f3788efdcd) (artifact access may require Codemagic sign-in)
- [Codemagic build evidence](https://codemagic.io/app/6b20c0993d162a0192f20881/build/6b20cf0a6ec480f3788efdcd)

The above build passed Android SDK installation, Gradle compilation, unit tests, lint, package/version identity, APK alignment and DEBUG signature verification. It was built from app source commit `fa3e9f1c33577c2db335d90e004a4ca9cca896cd`.

**Important:** this APK is signed with Android DEBUG signing, not the original EF production certificate. It cannot update the installed EF-signed production app. Do not uninstall the production app to try the DEMO build unless app data is backed up and you understand the consequences. Its build-generated SHA-256 was self-checked, but the numeric digest is not published in the public checksum register yet. An automated public download attempt returned HTTP 401, so a stable public APK mirror has not yet been created.

## Latest Android source candidate

- Branch: [fix/lint-cleanup-test-apk-2026-12-15](https://github.com/MarkoUzelac/Sentinel-shield-pro/tree/fix/lint-cleanup-test-apk-2026-12-15)
- Candidate commit: `5b641ec023eb528e9e1b44233abcfa9f7adc825d`
- Pull request: [#25](https://github.com/MarkoUzelac/Sentinel-shield-pro/pull/25)
- State: source updates are present, but GitHub Actions has not admitted a runner; the candidate branch has not produced a new APK or emulator result.
- The latest successful APK remains v1.0.1 DEBUG from commit `fa3e9f1c33577c2db335d90e004a4ca9cca896cd`; its Codemagic artifact has no confirmed public mirror.

## Emulator validation

The private source branch has a follow-up Codemagic workflow change that adds an Android 17 / API 37.2 ARM64 Google APIs emulator smoke test. It is intended to boot the emulator, install the exact generated APK, launch the package, and save a screenshot and logcat. That new emulator run has not yet been confirmed successful; the existing download above remains the last fully verified build.

## Production release state

**Production download remains disabled.** The original v1.0.0 APK identity was verified against its SHA-256 and EF signer certificate. The private key matching that production certificate has not been recovered. Do not publish a debug, unsigned or mismatched-signer APK as a production update.

## Portal and deployment

This is a static HTML site; no package manager or build step is required. The deployed output is the repository root.

- Homepage: `index.html`
- DEMO page: `demo.html`
- Download page: `download.html`
- Documentation: `readme.html`
- Nested legacy pages remain in `download/` and `readme/`.

GitHub Actions:
- [Website validation](.github/workflows/website-validation.yml)
- [Automatic Cloudflare Pages deployment](.github/workflows/deploy-cloudflare-pages.yml)

The deployment workflow runs on every push to `main` and uses Cloudflare Pages Direct Upload. Add the repository Actions secret `CLOUDFLARE_API_TOKEN` with Cloudflare **Pages:Edit** permission before automatic deployment can succeed. The Cloudflare account ID and Pages project name are already specified in the workflow. Do not paste the token into chat or commit it to the repository.

## Verification and security

See [release process](docs/RELEASE_PROCESS.md), [security](docs/SECURITY.md), [deployment](docs/DEPLOYMENT.md), [validation register](docs/VALIDATION.md), [SHA-256 status](download/SHA256SUMS.txt) and [signing certificate register](download/SIGNING-CERTS.txt).

SHA-256 confirms file integrity; it does not establish publisher identity. The APK signer must independently match the approved production certificate.

## Product separation

Android source remains in the private [MarkoUzelac/Sentinel-shield-pro](https://github.com/MarkoUzelac/Sentinel-shield-pro) repository. Veilward Free is a separate product; its APKs, signing identity and release history must never be reused here.
