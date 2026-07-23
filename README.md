# RAMPED — Coming Soon Preview

Public preview site for RAMPED Security. Single-page coming-soon experience with a 3D hero animation.

## Deploy

Static site — point Cloudflare Pages (or any static host) at this repo. No build step. Publish directory: `/` (repo root).

Local preview:

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Contents

| Path | Purpose |
| --- | --- |
| `index.html` | Coming-soon page |
| `privacy.html` | Privacy policy |
| `css/site.css` | Styles |
| `js/hero.js` | Three.js hero animation |
| `js/site.js` | Shared UI helpers |
| `assets/` | Logos + favicon |

## Notes

- The homepage is intentionally vague about the product.
- Meta is set to `noindex` until you are ready to be indexed.
- Hero uses Three.js from CDN; needs a network connection for first load.
# ramped-preview-site
# ramped-preview-site
