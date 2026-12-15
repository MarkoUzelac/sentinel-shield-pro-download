# Cloudflare Pages deployment

- Repository: `MarkoUzelac/sentinel-shield-pro-download`
- Project: `sentinel-shield-pro-download`
- Framework preset: None / static HTML
- Build command: None
- Build output directory: repository root
- Production branch: `main`

## Automatic production deployment

The workflow `.github/workflows/deploy-cloudflare-pages.yml` is configured to run after every push to `main`, and can also be started manually from GitHub Actions. It uses Cloudflare Pages Direct Upload: content-hashed static assets are uploaded, registered, and deployed with the triggering Git commit metadata.

One repository secret is required:

- `CLOUDFLARE_API_TOKEN` — a Cloudflare API token with **Pages:Edit** permission for the account containing this project.

The account ID and project name are already set in the workflow. Do not store the API token in source control or chat. Until the secret exists, the workflow deliberately fails closed with a clear missing-secret message rather than silently skipping deployment.

## Deployment verification

After the first successful workflow run, verify the deployment URL and canonical Pages hostname. Check the root routes `/`, `/demo.html`, `/download.html`, and `/readme.html`, plus `/robots.txt`, `/sitemap.xml`, `/download/SHA256SUMS.txt` and `/download/SIGNING-CERTS.txt`.

The stable root-level HTML pages are intentional fallbacks because the previous Pages deployment returned 404 for nested `/download/` and `/readme/` routes. Nested pages remain available as legacy copies, but the primary navigation uses root-level HTML files.

Do not configure a catch-all SPA fallback. Preserve correct static content types and the separation between DEMO/DEBUG and production download states.
