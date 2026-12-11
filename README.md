# ronin-web

Project site for [ronin](https://github.com/moser-systems/ronin), built with Hugo, Tailwind CSS 4 and daisyUI 5.

```sh
npm install
npm run dev     # hugo server on http://localhost:1313
npm run build   # production build into public/
```

- Theme: `assets/css/main.css` (daisyUI theme `ronin`)
- Page: `layouts/home.html`, partials in `layouts/_partials/`
- Content: `data/vows.yaml` (principles), `data/path.yaml` (roadmap phases), site params in `hugo.toml`
- Logos: `origin/` (sources), copied to `static/img/`

## Deployment

Every push to `main` builds the site and deploys it to GitHub Pages via `.github/workflows/pages.yml`
(Pages source: GitHub Actions). The workflow sets `baseURL` from the Pages configuration, so a custom domain works without changes here.
