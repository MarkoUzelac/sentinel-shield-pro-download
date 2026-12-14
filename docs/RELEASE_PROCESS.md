# Release process — v1.0.1

1. Build from the reviewed Android release commit using tag `v1.0.1`.
2. Run Android unit tests and lint on the exact commit.
3. Build APK and AAB with the owner-controlled production keystore.
4. Verify package `com.uzylabs.sentinelshield.prosec`, versionName `1.0.1`, versionCode `10100`, and non-debuggable release status.
5. Verify APK and AAB signatures against the approved `PRODUCTION_CERT_SHA256`.
6. Calculate SHA256 from the final APK and AAB and verify the checksum file.
7. Perform physical-device install, upgrade, permission, radio, GPS, VPN and privacy tests.
8. Publish only verified assets to a GitHub Release in this public download repository.
9. Update the portal with the actual `browser_download_url`, file size, publication date, checksum and signer fingerprint.
10. Test the public asset URL from a clean browser session.

Never publish debug, unsigned, mismatched-package or unverified artifacts.
