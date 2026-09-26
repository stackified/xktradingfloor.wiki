# Deployment

The frontend and backend deploy separately. Three GitHub Actions workflows live in `.github/workflows/`.

| Target | Trigger | Host | URL |
|--------|---------|------|-----|
| Frontend, production | push to `main` | Bluehost (FTP), fronted by Cloudflare | `xktradingfloor.com` |
| Frontend, staging | push to `dev` (or manual) | GitHub Pages, `gh-pages` branch | https://stackified.github.io/xktradingfloor/ |
| Backend API | outside GitHub Actions | Render | `https://xktradingfloor-backend.onrender.com` |

## Production frontend: `deploy.yml`

1. Checks out the repository and sets up Node.js 22 with the npm cache for `frontend/package-lock.json`.
2. `npm ci` in `frontend/`.
3. `npm run build:prod`: sitemap, Vite build with base `/`, homepage and blog prerender, hydration check.
   The output is `frontend/docs/`.
4. Uploads `frontend/docs/` to Bluehost with `SamKirkland/FTP-Deploy-Action`
   (`dangerous-clean-slate: false`, so files are added or replaced, not wiped).
5. Purges the Cloudflare cache when `CLOUDFLARE_ZONE_ID` and `CLOUDFLARE_API_TOKEN` are configured;
   otherwise the step is skipped.

Secrets used: `BLUEHOST_HOST`, `BLUEHOST_USER`, `BLUEHOST_PASSWORD`, `BLUEHOST_PATH`, and the optional
Cloudflare pair. The production API URL comes from `frontend/.env.production`.

SPA routing on Bluehost is handled by `.htaccess` (root) and `frontend/public/.htaccess`: HTTPS
redirect, rewrite of unknown paths to `index.html`, and compression. `frontend/public/CNAME` holds the
custom domain.

## Staging frontend: `deploy-staging.yml`

1. Same Node.js 22 setup and install.
2. `npm run build:gith` with `VITE_API_BASE_URL` (the `STAGING_API_BASE_URL` secret, falling back to the
   Render API) and `VITE_SITE_URL=https://stackified.github.io/xktradingfloor`.
3. Deletes `frontend/docs/CNAME` so GitHub Pages does not redirect to the production domain.
4. Publishes `frontend/docs/` to the `gh-pages` branch with `peaceiris/actions-gh-pages`.

## Backend on Render

No workflow deploys the backend, and the repository has no Render config file, so the Render service is
configured in the Render dashboard. It runs the `backend/` project (`npm start` runs `node ./bin/www`)
with the variables from `backend/.env.example` set in Render's environment settings.

### Keep-warm job: `keep-backend-warm.yml`

Render's free tier sleeps a service after 15 minutes without traffic, and the first request after that
waits for a cold start. This workflow runs every 10 minutes (and on demand) and requests
`GET /api/settings/mock-mode`, retrying twice, and fails if the response is not 2xx.

Things to know:

- Scheduled workflows only run from the default branch (`main`).
- GitHub disables schedules after 60 days without repository activity; a push re-enables them.
- One always-on free service uses about 720 of Render's 750 free hours per month, so this only works
  while it is the only free service on the account. A paid always-on plan removes the need for it.
- On the frontend, `controllers/responseCache.js` shows cached public data while the API wakes up.

## Releasing

1. Merge feature branches into `dev` and check the staging site.
2. Merge `dev` into `main` to deploy production.
3. Deploy backend changes through Render.
