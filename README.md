# Sentinel Shield PRO — UZY LABS

Public download portal for Sentinel Shield PRO.

## Current release state

**v1.0.1 — RELEASE VALIDATION IN PROGRESS**

No production APK is currently published. The previous available CI APK was a debug build with a mismatched package identity and is not suitable for public distribution. Do not use it as an installer.

Expected application identity:

- Package: `com.uzylabs.sentinelshield.prosec`
- Version: `1.0.1`
- Version code: `10100`
- Minimum Android: API 24
- Target Android: API 36

The download link remains disabled until a production-signed artifact is built, verified, and published as a GitHub Release asset.

## Security

A checksum verifies file integrity, not publisher identity. A release must also pass APK package/version inspection and signing-certificate verification against the approved production fingerprint.

See [Security](docs/SECURITY.md), [Release process](docs/RELEASE_PROCESS.md), and [Validation](docs/VALIDATION.md).

## Project separation

This public repository contains only the download portal and public release assets. Android source remains in the private `MarkoUzelac/Sentinel-shield-pro` repository. Veilward Free is a separate product and is not part of this portal.
