# Sentinel Shield PRO — UZY LABS

Public download portal for Sentinel Shield PRO.

## Current release state

**v1.0.1 — RELEASE VALIDATION IN PROGRESS**

The public portal is prepared for v1.0.1. No production APK is currently published. The previously available CI APK was a debug build with a mismatched package identity and is not suitable for public distribution.

| Field | Expected value |
|---|---|
| Package | `com.uzylabs.sentinelshield.prosec` |
| Version | `1.0.1` |
| Version code | `10100` |
| Minimum Android | API 24 / Android 7.0 |
| Candidate target SDK | API 37 / Android 17 (not yet built) |
| Release state | Validation in progress |

The download button remains disabled until a production-signed artifact is built, verified and published as a GitHub Release asset. The original installed v1.0.0 APK has now been matched to its recorded SHA-256 and EF signer certificate. The private key matching that certificate has not been recovered, so v1.0.1 remains blocked. The portal does not fabricate a new APK checksum, file size, publication date or download URL.

## TEST channel status

The v1.0.1 DEBUG/TEST build passed in Codemagic build [6b20cf0a6ec480f3788efdcd](https://codemagic.io/app/6b20c0993d162a0192f20881/build/6b20cf0a6ec480f3788efdcd), on PR #25 commit `fa3e9f1c33577c2db335d90e004a4ca9cca896cd`. Android SDK 37.2 installation, Gradle compilation, unit tests, lint, package/version identity, APK alignment and DEBUG signer verification passed. The public TEST APK is [available here](https://api.codemagic.io/artifacts/c5b62fa5-8e54-4c87-877d-44f51187e19d/09e36d60-70e9-4389-9c6c-661a018750bd/SentinelShieldPRO-1.0.1-debug.apk) (88.44 MB).

This is a DEBUG-signed artifact and cannot update the EF-signed production installation. The build generated and self-checked its SHA-256, but the numeric digest is not yet in the public checksum register. Production signing/release remains blocked until the original EF private key or an Android-verified signing lineage is available.

## Portal features

- Responsive UZY LABS dark/phosphor-green design.
- Dedicated home, download and documentation routes.
- Explicit fail-closed release status.
- SHA256 and signing-certificate status documents.
- Static SEO metadata, robots.txt and sitemap.xml.
- Cloudflare Pages headers and redirects.
- GitHub Actions validation workflow.

## Local development

This is a static HTML site; no package manager or build step is required. Serve the repository root with any static HTTP server. The deployed output directory is the repository root.

## Validation

GitHub Actions workflow: [Website validation](.github/workflows/website-validation.yml).

It checks required files, fail-closed release status, metadata, headings and local references.

## Release verification

See [Release process](docs/RELEASE_PROCESS.md), [Security](docs/SECURITY.md), [Deployment](docs/DEPLOYMENT.md), and [Validation register](docs/VALIDATION.md). The [signing certificate register](download/SIGNING-CERTS.txt) records the verified original v1.0.0 certificate separately from the still-blocked v1.0.1 release.

A SHA256 checksum establishes byte integrity, not publisher identity. The APK signer must independently match the approved production certificate. Do not publish debug, unsigned or mismatched-package builds.

## Project separation

This public repository contains only the download portal and public release assets. Android source remains in the private [MarkoUzelac/Sentinel-shield-pro](https://github.com/MarkoUzelac/Sentinel-shield-pro) repository. Veilward Free is a separate product; its APKs, signing identity and release history must never be reused here.

## Support

Report portal defects through GitHub Issues. Do not post passwords, keystores, API keys, personal information or security-sensitive exploit details in public issues.
