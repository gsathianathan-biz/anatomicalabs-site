# Anatomica Labs website (www.anatomicalabs.com)

- Static site served by GitHub Pages from `main` (root). Every push to `main` goes live in ~1 minute.
- Domain: Namecheap DNS — four A records on `@` to 185.199.108-111.153, CNAME `www` → gsathianathan-biz.github.io. Do not delete `CNAME` or `.nojekyll`.
- `index.html` holds all markup, styles and scripts. The `MODELS` array sets the products, prices and Stripe links; Forms email enquiries via FormSubmit to `FORM_INBOX` (currently gan.sathianathan@gmail.com; switch to hello@anatomicalabs.com once that inbox exists — FormSubmit needs re-activation for a new address). File attachments use a normal POST that redirects back with `?sent=1`.
- Card images: `renders/<id>.png`. 3D models: `models/<id>.json` (GLB wrapped as base64 JSON).
- Brand accent: clinical navy `#1F3A8A` (`--acc`, `--link` in `:root`).
