# HYPERCINEMA — Netlify deployment

## Netlify build settings
- Base directory: leave blank (repository root)
- Build command: `npm install`
- Publish directory: `public`
- Functions directory: `netlify/functions` (configured in `netlify.toml`)
- Node version: 20 or newer (18+ is supported by this project)

## Required Netlify environment variables
Set these in Site configuration → Environment variables, for the Production and Deploy Preview contexts you use:

- `NODE_ENV=production`
- `DATABASE_URL` — Neon PostgreSQL connection string
- `UGMOV_API_URL=https://movapi.ugbigbrands.com`
- `UGMOV_API_KEY` — your UG MOV API key
- `ADMIN_EMAIL` — super-admin email
- `ADMIN_PASSWORD` — super-admin password
- `ADMIN_SESSION_SECRET` — long random secret, at least 32 characters
- `ADULT_ACCESS_PASSCODE` — adult-section passcode (if that feature is enabled)
- `ADULT_ACCESS_SECRET` — long random secret (if adult access is enabled)
- `MARZPAY_API_KEY` and `MARZPAY_API_SECRET` — if MarzPay payments are enabled
- `MARZPAY_CALLBACK_URL=https://YOUR-DOMAIN/api/payments/webhook` — replace YOUR-DOMAIN with the live domain
- `TMDB_API_KEY` — if TMDB fallback/catalogue features are used

Do not commit `.env` or paste secret values into public build logs. `PORT` is not needed for Netlify Functions.

## What changed for Netlify
- Added a Netlify Functions entry point that adapts the existing Node HTTP backend.
- Added rewrites for `/api/*`, stream/image/download proxy paths, `/search`, `/dashboard`, and health checks.
- Changed administrator login cookies to signed, stateless cookies so a login can be verified across separate serverless invocations. Promoted-admin revocation is checked against the database-backed admin list.
- Kept the existing `public/` frontend and Neon JSONB collection storage.

## Deploy and verify
1. Upload this ZIP's contents to the site repository or extract it into the project root.
2. Set the build settings above and add the environment variables.
3. Deploy.
4. Open `https://YOUR-DOMAIN/health` and confirm the JSON reports `status: ok` and `database: connected`.
5. Test registration/login, admin login, catalogue endpoints, and playback separately.

A successful static deploy does not prove that UG MOV or MarzPay is reachable. Playback and payment flows still depend on those providers and their credentials.
