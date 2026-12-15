# Validation register

**Audit date:** 2026-12-15

## Public catalogue / portal

| Gate | State | Notes |
|---|---|---|
| Canonical public repository | PASS | `MarkoUzelac/sentinel-shield-pro-download` is public. |
| Product icon and banner | ADDED | Copied into `assets/images/`; referenced from README and site pages. |
| README / version catalogue | UPDATED | 1.0.0, 1.0.1 and 1.0.2 are distinguished by package ID, artifact and signing state. |
| Static deployment workflow | UPDATED | Allows `.apk` extension and Android APK MIME type for future verified uploads. |
| APK 1.0.2 legacy/test mirror | PASS — REVIEW BRANCH ONLY | Exact 6,802,059-byte APK split into 13 review-branch segments; independently computed SHA-256 matches source register. Browser download reassembles and verifies before saving. DEBUG-signed alternate package, not production. |
| APK 1.0.1 public mirror | BLOCKED | Codemagic artifact fetch returned HTTP 401. |
| APK 1.0.0 public asset | NOT FOUND | Checked private `release/` listing contained the AAB and metadata, not the APK path claimed in the manifest. |
| Production APK availability | LOCKED | No primary-package production APK with reconciled signing identity and upgrade verification was approved. |

## Artifact identity

### Primary PRO line

- Package: `com.uzylabs.sentinelshield.prosec`
- v1.0.1 DEBUG build: build `6b20cf0a6ec480f3788efdcd`; source commit `fa3e9f1c33577c2db335d90e004a4ca9cca896cd`.
- Public build-page evidence reports build, unit tests, lint, package/version identity, APK alignment and DEBUG signer checks as PASS.
- Automated public artifact retrieval returned HTTP 401; this does not prove a public file download works.

### Alternate v1.0.2

- Package: `com.sentinelshield.pro`
- Version code: 3; minSdk 26; targetSdk 35.
- Source-recorded APK SHA-256: `f92f8dfce4536c209723a5b3a48c8eb0ab254e98410484ce2860ad61658960a3`.
- Debug certificate fingerprint is recorded in `download/SIGNING-CERTS.txt`.
- The exact binary is represented by 13 Base64 segments on the review branch. Its independently computed SHA-256 matches the source register. A separate Cloudflare preview performs client-side reassembly and verification. It remains a DEBUG-signed alternate package, not a primary-app update or production release.

## Production gate

Do not enable a production download until all of these are true:

1. Exact APK/AAB file is attached to the public repo or a public GitHub Release.
2. Package ID, versionName, versionCode and minSdk/targetSdk are extracted from that exact file.
3. `sha256sum` is computed from the exact published bytes and added to the checksum register.
4. `apksigner verify` passes; signer fingerprint matches the approved signing identity.
5. The release has passed installation and upgrade validation on a physical Android device.
6. GitHub Actions validation and Cloudflare Pages deployment pass, and the final public URL is tested unauthenticated.

No step is inferred from a source-code manifest alone.