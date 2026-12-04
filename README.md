# GP Studio PH

Photography site: landing page, portfolio (albums per event), services (packages, booking, payment, signed PDF agreement). Installable PWA.
Static front end in `public/`, serverless API in `api/` (Vercel), Neon Postgres for events and photos, Vercel Blob for the image files.

## Deploy on Vercel
1. Push this folder to a GitHub repo and **Import** it in Vercel (Framework preset: *Other*, no build command).
2. In the project's **Storage** tab, create a **Blob** store and connect it (adds `BLOB_READ_WRITE_TOKEN`).
3. In **Storage** (or the Marketplace), add **Neon Postgres** and connect it (adds `DATABASE_URL`). Tables are created automatically on first request.
4. In **Settings → Environment Variables**, add `ADMIN_PASSWORD` (your login) and `ADMIN_SECRET` (any long random string).
5. **Redeploy**, then open the site, scroll to the footer, tap **Admin**, sign in.

## Using it
Admin → create an event (title, category, optional date) → open it → add photos (multi-select or drag and drop). Photos are resized in the browser (max 1800 px) before upload. Set any photo as the album cover. Events with no photos stay hidden from visitors.

## Edit later
- Prices: `base` and `EXTRA_RATE` at the top of `public/app.js`, plus the text in `public/index.html`.
- After changing static files, bump `V` in `public/sw.js` so returning visitors get the update.
- Local dev: `npm i -g vercel`, `vercel link`, `vercel env pull`, `vercel dev`.
