# easyenclave-www

Source for [easyenclave.com](https://easyenclave.com), the EasyEnclave Mini landing page.

Static site served by GitHub Pages from the repository root.

Styled with [Pico.css](https://picocss.com/) (classless, fuchsia, dark theme) loaded from a CDN — no hand-written CSS.

## Files

- `index.html` — manifesto landing page
- `transition.html` — the migration story (split from main → mini)
- `horizon.svg` — synthwave hero image
- `defender.svg` — DevOps Defender mascot
- `favicon.svg` — favicon
- `CNAME` — custom domain (`easyenclave.com`)

## Local preview

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>.
