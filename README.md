# neel
company’s website

Static HTML, no build step. Merging to `main` publishes to neeladvisory.my (Cloudflare Worker `neel`).

- After changing `assets/neel.css`, `neel-reveal.js` or `diagnostic.js`, raise the `?v=` number in every page: assets are cached for 7 days.
- `/bm` and `/bm/diagnostik` are the Malay versions of the home and diagnostic pages. Change both languages together.
- The diagnostic form shows success only when the Apps Script receiver answers `{"ok":true}`.
