# Chef Brand Frontend

A premium, minimalist frontend for a chef brand website built with HTML5, Tailwind CSS (CDN), and vanilla JavaScript.

Recommended structure (browser-ready, no build tools):

```
/ (project root)
├─ index.html           # Home (built)
├─ about.html           # Brand story (to build)
├─ services.html        # Booking services (to build)
├─ shop.html            # Shop / products (to build)
├─ contact.html         # Contact (to build)
├─ README.md
├─ /js
│  └─ main.js           # All UI interactions
├─ /assets
│  └─ (icons, images)   # Optional local assets; this demo uses Unsplash links
```

Notes:
- Tailwind is loaded via CDN for simplicity with a small `tailwind.config` override.
- Fonts use Google Fonts (serif for headings, sans-serif for body).
- Booking and Checkout are simulated modals (frontend-only).
- Main interactions: mobile menu, modal open/close, form validation, smooth scrolling.

Performance & Production Checklist:
- Replace the CDN Tailwind approach with a local, built CSS file so you can run PurgeCSS (or Tailwind's built-in JIT) to remove unused utility classes and produce a **minified** stylesheet (`styles.min.css`). This typically reduces CSS by >90% for small sites.

## Local repo structure (packaged for GitHub/Vercel)

posh/
- index.html
- about.html
- services.html
- shop.html
- contact.html
- includes/ (header.html, footer.html, modals.html)
- js/ (main.js, main.min.js)
- css/ (optional build output)
- images/ (placeholder.svg and any local images)
- README.md

## Deployment

- To publish: create a new GitHub repo and push this `posh/` folder as the repository root (or push the repo and add the files at root). Then connect the repo to Vercel and deploy — Vercel will serve the static site as-is. No build step is required unless you add a local Tailwind build.
- For local testing: run a simple static server in the `posh/` directory, for example using Python: `python -m http.server 8000`, then visit http://localhost:8000 in Chrome.

All images that fail to load will fall back to `images/placeholder.svg` to ensure pages render offline.
- Convert large images to WebP/AVIF and serve responsive widths (use `srcset` and `sizes`) and proper `width`/`height` attributes to avoid CLS. Use an image optimization pipeline (Squoosh, Sharp, or an image CDN like Cloudinary/Imgix).
- Enable GZIP/Brotli compression and long cache headers for static assets (images, CSS, JS) on your web server or CDN.
- Use `rel=preconnect` for fonts and `rel=preload` for critical images (hero/LCP) — implemented in the demo.
- Minify JavaScript (a `js/main.min.js` is included) and load it with `defer` to reduce render-blocking.
- Audit with Lighthouse and WebPageTest; prioritize LCP, TTFB & CLS.

If you want, I can:
- Add an automated image optimization step to the repo (Node.js + Sharp).
- Configure an NPM script to build Tailwind and output a minified CSS file.
- Add `og:` and Twitter meta tags for richer social previews.

How to use:
- Open `index.html` in a browser and test responsiveness.

Scaling notes are included in the comments in the HTML and at the end of the README.
