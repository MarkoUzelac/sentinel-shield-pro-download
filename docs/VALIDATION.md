# Validation register — v1.0.1

| Gate | State | Evidence |
|---|---|---|
| Static portal structure | PENDING | GitHub Actions validation |
| Homepage and download page | PENDING | Preview HTTP checks |
| APK production build | BLOCKED | No signed v1.0.1 artifact |
| Package/version identity | PENDING | apkanalyzer or aapt output for final APK |
| APK signer fingerprint | BLOCKED | Owner-controlled production key and actual APK |
| SHA256 | BLOCKED | Final production APK required |
| Physical-device installation | NOT RUN | Requires supported Android device |
| Upgrade validation | NOT RUN | Requires installed prior signed package |
| Public download asset | BLOCKED | Requires verified APK |
| Cloudflare preview | NOT RUN | Pages project integration and deployment access required |

Do not convert a pending or blocked state to PASS without linked evidence.
