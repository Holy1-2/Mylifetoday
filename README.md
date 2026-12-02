# My Life Today — public site

## Article cache and new articles

Articles are stored in Firebase/Firestore. The public React app fetches the published catalogue live on every page load, so search and article pages use the newest Firestore data.

`data/articles-cache.json` and `data/media-cache.json` are **build-time SEO cache** files only. `npm run build` runs `vite build && node generate-sitemap.js`; the generator reads all `status == 'published'` documents from Firebase, rewrites those cache files, prerenders the HTML pages, and rebuilds `sitemap.xml`.

Therefore:

- A newly published article is found immediately by live search and by its direct URL. Vercel's fallback rewrite in `vercel.json` loads the React app for slugs that were not in the last prerender, so the app can resolve the article from Firebase.
- The prerendered HTML and sitemap are refreshed on the next build/deploy. After publishing, redeploy the client (or trigger its deploy hook) if you want crawlers and the static homepage snapshot to include the new article immediately.
- The build must have the `VITE_FIREBASE_*` environment variables. The generator refuses to build an empty/stale sitemap when they are missing unless `SEO_ALLOW_STALE_CACHE=true` is set explicitly.

## Commands

```bash
npm install
npm run dev
npm run typecheck
npm run lint
npm run build
```
