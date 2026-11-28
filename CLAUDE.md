# Anatomica Labs website (www.anatomicalabs.com)

- Static site served by GitHub Pages from `main` (root). Every push to `main` goes live in ~1 minute.
- Domain: Namecheap DNS — four A records on `@` to 185.199.108-111.153, CNAME `www` → gsathianathan-biz.github.io. Do not delete `CNAME` or `.nojekyll`.
- `index.html` holds all markup, styles and scripts. The `MODELS` array sets the products, prices and Stripe links; `ORDER_ENDPOINT` / `CUSTOM_ENDPOINT` are the form endpoints (null until Formspree is set up).
- Card images: `renders/<id>.png`. 3D models: `models/<id>.json` (GLB wrapped as base64 JSON).
- Brand accent: clinical navy `#1F3A8A` (`--acc`, `--link` in `:root`).
