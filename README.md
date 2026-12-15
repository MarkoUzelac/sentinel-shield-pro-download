# Sentinel Shield PRO — UZY LABS

Public download portal for Sentinel Shield PRO.

## Current release state

**v1.0.1 — candidate under validation; no production APK is published.**

A supplied v1.0.1 APK has been inspected and identified as a **debug/test build**. It has the expected package `com.uzylabs.sentinelshield.prosec`, versionName `1.0.1`, and versionCode `10100`, but it is debuggable and signed with the Android Debug certificate. It is not suitable as a production update and is not hosted by this portal.

| Field | Value |
|---|---|
| Package | `com.uzylabs.sentinelshield.prosec` |
| Version | `1.0.1` |
| Version code | `10100` |
| Minimum Android | API 24 / Android 7.0 |
| Target Android | API 36 / Android 16 |
| Supplied APK SHA-256 | `9e68c01f79286a9cbb2f7f2a2631ef332850d7d0fa58e5926e00c9e0c3c12371` |
| Supplied APK signer SHA-256 | `1502363C0F60A83377B6BDC1F89E8503E256B0BFB36CE0B918ABFF5F6613F6BC` |
| Build type | DEBUG / TEST ONLY |
| Public APK asset | Not published |

**Important:** Do not install the debug APK over the EF-signed production application. Android will reject the signing-certificate mismatch. The download button remains disabled until a production-signed artifact is built, verified and published as a GitHub Release asset.

The original installed v1.0.0 APK was matched to its recorded SHA-256 and EF signer certificate. The matching private key has not been recovered, so v1.0.1 production signing remains blocked. The portal does not fabricate a production checksum, file size, publication date or download URL.

## Portal features

- Responsive UZY LABS dark/phosphor-green design.
- Dedicated home, download and documentation routes.
- Explicit fail-closed release status.
- Visible metadata for the inspected debug candidate, without a public download link.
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

See [Release process](docs/RELEASE_PROCESS.md), [Security](docs/SECURITY.md), [Deployment](docs/DEPLOYMENT.md), and [Validation register](docs/VALIDATION.md). The [signing certificate register](download/SIGNING-CERTS.txt) records the verified original v1.0.0 certificate separately from the still-blocked v1.0.1 production release.

A SHA256 checksum establishes byte integrity, not publisher identity. The APK signer must independently match the approved production certificate. Do not publish debug, unsigned or mismatched-package builds.

## Project separation

This public repository contains only the download portal and public release assets. Android source remains in the private [MarkoUzelac/Sentinel-shield-pro](https://github.com/MarkoUzelac/Sentinel-shield-pro) repository. Veilward Free is a separate product; its APKs, signing identity and release history must never be reused here.

## Support

Report portal defects through GitHub Issues. Do not post passwords, keystores, API keys, personal information or security-sensitive exploit details in public issues.


## v1.0.1 debug candidate

The supplied v1.0.1 APK metadata is verified as DEBUG/TEST only. The binary is not published yet; a public prerelease download link will be added only after the private-source CI build succeeds and the asset is uploaded to this repository. Production download remains disabled until EF signing and upgrade verification pass.
