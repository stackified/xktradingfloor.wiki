# Architecture

XK Trading Floor is split into a static single-page frontend and a separate JSON API.

```
Browser
  |
  |  static files (HTML, JS, CSS, images)
  v
Cloudflare  -->  Bluehost (Apache)             xktradingfloor.com      <- main
                 GitHub Pages (gh-pages)        stackified.github.io/xktradingfloor  <- dev
  |
  |  XHR / fetch to VITE_API_BASE_URL (axios, withCredentials)
  v
Render: Express API  (xktradingfloor-backend.onrender.com/api)
  |-- MongoDB (Mongoose)              users, companies, reviews, blogs, events, spreads, email logs
  |-- Cloudflare R2                   uploaded images and verified-trader proof documents
  |-- Brevo                           transactional email and bulk campaigns
  '-- Myfxbook (scraped)              broker spread data, refreshed on a timer
```

## Frontend (`frontend/`)

- **Entry:** `src/main.jsx` mounts `App.jsx`; routes are declared in `src/routes/Router.jsx` with
  React Router 6 (`BrowserRouter`, so the host rewrites unknown paths to `index.html`).
- **State:** Redux Toolkit store in `src/redux/` with slices for `auth`, `blogs`, `cart`, `mock`
  (mock-mode flag) and `analytics`.
- **Data access:** every API call goes through `src/controllers/api.js`, an axios instance whose base
  URL is `VITE_API_BASE_URL` in production and `/api` (proxied by Vite) in development. A request
  interceptor adds the JWT from the `xktf_user` cookie as a Bearer token. Resource controllers
  (`companiesController.js`, `blogsController.js`, `eventsController.js`, and so on) wrap the endpoints.
- **Response cache:** `src/controllers/responseCache.js` is a small stale-while-revalidate cache for
  public GET data. It shares in-flight requests and keeps recent answers in memory and `localStorage`,
  so returning visitors see content while a sleeping backend wakes up.
- **Mock mode:** an admin-controlled flag (`GET /api/settings/mock-mode`) switches several controllers
  to the local data in `src/models/` instead of the API. Some sections (merch products, podcasts,
  freebies) always use local data.
- **Access control in the UI:** `components/dashboard/ProtectedRoute.jsx` guards dashboard, admin and
  operator routes by role. The server enforces the same rules independently.
- **SEO and performance:** `components/shared/Seo.jsx` (react-helmet-async) sets meta tags,
  `utils/structuredData.js` adds JSON-LD, `scripts/build-sitemap.js` writes the sitemap, and the
  production build prerenders the homepage and blog posts with headless Chrome
  (`scripts/prerender.mjs`, `scripts/prerender-blog.mjs`), then checks hydration
  (`scripts/check-hydration.mjs`). A Vite plugin marks scripts `data-cfasync="false"` so Cloudflare
  Rocket Loader does not delay hydration.

## Backend (`backend/`)

- **Entry:** `bin/www` creates the HTTP server on `PORT`; `app.js` wires middleware, connects to
  MongoDB (`utils/database.js`) and mounts `routes/index.js`.
- **Middleware (`middleware/index.js`):** CORS (reflects the request origin, with credentials),
  `express-useragent`, helmet CSP, compression, and a client-IP helper.
- **Routing (`routes/api/index.js`):** requests pass through in this order:
  1. `/api/auth` - signup, login, password reset
  2. public routers - settings, blogs, companies, events, users, spreads
  3. `authentication.middleware.js` - verifies the JWT (header or `token` cookie) and its token version
  4. protected routers - the signed-in user's company requests, blogs, reviews and profile
  5. `/api/admin` - `authorization([Admin, Operator])`. Company routes also call
     `permissionAuthorization`, which checks the per-user `permissions` document for other roles
- **Models (`models/`):** Mongoose schemas for users, permissions, companies, reviews, blogs and blog
  comments, events, spreads, settings, email campaigns / drafts / logs, and a rate-limit collection.
  Product, podcast and course models and controllers exist but their routes are commented out.
- **Uploads:** `middleware/file-upload.middleware.js` (multer) writes to `public/images/<folder>/<YYYY-MM>/`
  with MIME filtering; controllers then push the file to Cloudflare R2 through `helpers/r2.helper.js`.
- **Email:** `services/email.service.js` renders EJS templates from `emails/templates/` and sends
  through `services/brevo.service.js`. Sends are recorded in the `EmailLog` collection.
- **Spreads:** `services/spreadScraper.service.js` fetches broker pages from Myfxbook with cheerio
  every 4 minutes (disable with `SPREAD_CRON_ENABLED=false`) and stores results through
  `services/spreadStore.service.js`. Admins can trigger a refresh or override values manually.
- **Rate limiting:** `middleware/rateLimit.middleware.js` stores counters in MongoDB so limits survive
  restarts (forgot password, reset password, blog comments).

## Roles

| Role | Can do |
|------|--------|
| Guest | Browse reviews, blog, events, spreads, verified-trader profiles |
| User | Write reviews and blog posts, comment, request a company listing, edit profile, apply to be a verified trader |
| Operator | Operator dashboard and blog/review views in the UI. On the server, operators pass the same `/api/admin` checks as admins |
| Admin | Everything above, plus users, companies, events, settings, spreads, verified-trader decisions and email campaigns |
