# Validation register — v1.0.1

Updated: 2026-12-14

## Public website

| Gate | State | Evidence |
|---|---|---|
| Static portal structure | PASS | GitHub Actions run [49365924877](https://github.com/MarkoUzelac/sentinel-shield-pro-download/actions/runs/49365924877) on production commit |
| HTML metadata and heading checks | PASS | Same website validation workflow |
| Local asset and link references | PASS | Same website validation workflow |
| Fail-closed APK release gate | PASS | Download page contains no APK URL and displays production verification pending |
| Cloudflare preview deployment | PASS | [Preview deployment](https://website-download-portal-v1-0.sentinel-shield-pro-download.pages.dev) — deployment `a1685973-641f-44b9-bd6c-c18a7ebd6ec1` |
| Cloudflare production deployment | PASS | [Production deployment](https://a9345490.sentinel-shield-pro-download.pages.dev) — deployment `a9345490-0eb9-43e8-a6e0-b7fabde5b0fa` |
| Canonical Pages project | PASS | `sentinel-shield-pro-download.pages.dev` points to production deployment |
| External HTTP/DNS route probe | NOT VERIFIED | Current execution environment cannot resolve `sentinel-shield-pro-download.pages.dev`; this does not prove public DNS is down |
| GitHub Pages source integration | NOT CONFIGURED | Existing Cloudflare project is Direct Upload; Cloudflare API rejects changing its source object in place |

## Android v1.0.1

| Gate | State | Evidence |
|---|---|---|
| Release candidate version | PASS | `1.0.1`, target versionCode `10100` |
| Package ID target | PENDING | `com.uzylabs.sentinelshield.prosec`; must be confirmed from final signed APK |
| Android CI compile | BLOCKED | Hosted runner exits with `startup_failure` before job creation |
| Unit tests | BLOCKED | No job created for candidate SHA |
| Android lint | BLOCKED | No job created for candidate SHA |
| CodeQL | BLOCKED | Hosted runner startup failure |
| Production signing secrets | BLOCKED | Owner must configure signing secrets in private Android repo |
| Pinned production certificate | BLOCKED | Owner must configure `PRODUCTION_CERT_SHA256` and verify actual APK signer |
| Firebase production config | BLOCKED | Required values are owner-controlled and not available to this session |
| Signed APK/AAB | NOT BUILT | No production artifact exists for v1.0.1 |
| SHA256 | NOT AVAILABLE | Must be calculated from final signed APK/AAB |
| Physical-device installation | NOT RUN | Requires supported Android hardware |
| Upgrade validation | NOT RUN | Requires signed prior/current builds on device |
| Public APK release asset | BLOCKED | Requires all production gates above |

## Evidence and tracking

- Android release PR: [PR #19](https://github.com/MarkoUzelac/Sentinel-shield-pro/pull/19)
- Hosted runner issue: [Issue #20](https://github.com/MarkoUzelac/Sentinel-shield-pro/issues/20)
- Public portal repository: [sentinel-shield-pro-download](https://github.com/MarkoUzelac/sentinel-shield-pro-download)

Do not convert blocked, pending, not-run or not-verified states to PASS without evidence on the exact release commit and artifact.
