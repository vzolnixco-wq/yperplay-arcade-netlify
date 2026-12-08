# HyperPlay Arcade – Netlify version

Live domain: **https://hyperplay-arcade-games.netlify.app/**

Poora project ab sirf Netlify par chalta hai (koi alag server / MySQL / SQLite file nahi):

| Kaam | Kahan hota hai |
|---|---|
| Website (HTML/CSS/JS/images) | Netlify CDN (`public/`) |
| Login, register, wallet, requests, chat, admin | Netlify Function `netlify/functions/api.mjs` |
| SEO pages (title, description, logo, sitemap) | Netlify Function `netlify/functions/seo.mjs` (CDN cache ke saath) |
| Database (users, games, requests, audit…) | **Netlify Blobs** – ek compressed (gzip) file, abhi sirf ~15 KB |

## Deploy karne ke steps (sirf ek baar)

1. Is folder ko **PRIVATE** GitHub repository mein push karein (public mat rakhein – `netlify/seed/seed-db.cjs` mein aapke purane user ka data hai).
2. Netlify → *Add new site → Import from Git* → repo select karein. Settings khud `netlify.toml` se aa jayengi (build command `node scripts/build.mjs`, publish `public`).
3. Site settings → *Environment variables* mein ye 3 add karein:
   - `ADMIN_USERNAME` = admin ka username
   - `ADMIN_PASSWORD` = lamba private password (purani `.env` wala ya naya)
   - `SESSION_SECRET` = koi bhi 40+ random characters
   - (optional) `PUBLIC_SITE_URL` = `https://hyperplay-arcade-games.netlify.app`
4. Deploy karein. Pehli request par purana database (users, games, requests, sab kuch) khud Netlify Blobs mein import ho jata hai.
5. Deploy ke baad `netlify/seed/seed-db.cjs` ko repo se delete kar dein (data ab Blobs mein safe hai).
6. Admin panel: `https://hyperplay-arcade-games.netlify.app/admin-world`
7. Google Search Console mein site add karein → `https://hyperplay-arcade-games.netlify.app/sitemap.xml` submit karein.

## Usage / space kam kaise rakha

- Database ek gzip file hai (~15 KB). Har user ~2–3 KB leta hai, yani hazaron users bhi kai saal chalenge.
- Public catalog aur sab SEO pages Netlify CDN par cache hote hain → wapas aane wale visitors ke liye function run nahi hota.
- Pehle har device ka poora browser snapshot server par jata tha (sabse bada bojh) – ab band hai.
- Account sync ab sirf tab hota hai jab data sach mein badla ho (30 sec batch), presence/typing server par nahi jata.
- Background checks 15 sec → 2 min, chat 2.5 sec → 8 sec, aur tab hidden ho to band.
- Read-only requests database par kuch write nahi karti.

## Local test

```
npm install
npm test
```
