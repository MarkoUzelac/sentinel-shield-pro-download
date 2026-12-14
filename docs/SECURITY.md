# Security and release authenticity

The portal is intentionally fail-closed. Until a production artifact is verified, no APK download button or direct asset URL is enabled.

A SHA256 checksum establishes byte integrity relative to the published checksum. It does not establish who built or signed the APK. Authenticity requires independent verification of the APK signing certificate fingerprint against the approved production certificate.

Never commit keystores, passwords, private keys, API keys, Firebase service credentials or other secrets. The Android source repository remains private. Sentinel Shield PRO and Veilward Free are separate products.

Report suspected vulnerabilities privately to the repository owner. Do not include exploit payloads or personal data in public issues.
