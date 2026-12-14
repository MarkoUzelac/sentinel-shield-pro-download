# Cloudflare Pages deployment

## Project

- Pages project: `sentinel-shield-pro-download`
- Production hostname: https://sentinel-shield-pro-download.pages.dev
- Production branch: `main`
- Repository: `MarkoUzelac/sentinel-shield-pro-download`
- Framework preset: None / static HTML
- Build command: None
- Output directory: repository root

## Current deployment mode

The existing Pages project was created as a **Direct Upload** project. Cloudflare rejects changing its `source` object in place, so it is not currently connected to GitHub for automatic deployments. The website repository remains the source of truth; deployments are uploaded from the reviewed repository commit through the Cloudflare Pages Direct Upload API.

Do not delete or recreate the current project just to enable Git integration. If automatic Git deployments are required later, create a separate Pages project, validate its preview, and migrate the production hostname only after explicit approval.

## Verified deployments

- Preview branch: `website/download-portal-v1.0.1`
- Preview URL: https://website-download-portal-v1-0.sentinel-shield-pro-download.pages.dev
- Preview deployment ID: `a1685973-641f-44b9-bd6c-c18a7ebd6ec1`
- Production commit: `63a79c4e6d127555f194760c9f0cffe1f37c3e25`
- Production deployment ID: `a9345490-0eb9-43e8-a6e0-b7fabde5b0fa`
- Cloudflare deployment stage: `success`

## Verification limitations

The Cloudflare API confirms that preview and production deployments completed successfully. External HTTP/DNS probes from the execution environment could not resolve the `pages.dev` hostname, so public client-side route availability must still be confirmed from a normal browser/network.

Verify these paths:
- `/`
- `/download/`
- `/readme/`
- `/download/SHA256SUMS.txt`
- `/download/SIGNING-CERTS.txt`
- `/robots.txt`
- `/sitemap.xml`

Do not configure a catch-all SPA fallback; static text files must retain their correct content types. Keep production APK download disabled until the signed artifact is verified.
