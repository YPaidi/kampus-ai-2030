# Kampus AI 2030 (PWA)

Penerang tidak rasmi bahagian pendidikan tinggi dalam Pelan Tindakan AI Nasional 2026–2030.

## Fail
- index.html — app (BM/EN, kampus piksel, Untuk anda, Pelan, Kuiz)
- manifest.webmanifest — maklumat pemasangan PWA
- sw.js — service worker untuk luar talian
- icons/ — ikon 192, 512, maskable, apple-touch

## Cara terbitkan (perlu HTTPS supaya PWA boleh dipasang)
- GitHub Pages: muat naik semua fail ke repo, Settings → Pages → Deploy from branch.
- Netlify / Cloudflare Pages / Vercel: seret folder ini ke papan pemuka (drag & drop).
- Uji di komputer: `npx http-server .` lalu buka http://localhost:8080

Apabila mengemas kini fail, tukar `CACHE = 'kampus-ai-v1'` dalam sw.js ke v2, v3… supaya pengguna dapat versi baharu.
