# my-site

Personal portfolio site styled as a virtual desktop OS (TorrOS).

## Quick start

Use Node 24, then run:

```bash
npm ci
npm run dev
```

Open the local URL Vite prints (usually `http://localhost:5173`).

## Maintainer docs

- [Site overview](docs/overview.md) — features and where to edit content
- [Roadmap](docs/roadmap.md) — prioritized fixes and next features
- [Deploy to GitHub Pages](docs/deploy-github-pages.md) — local checks, deployment, and GoDaddy DNS
- [Reset Git history](docs/reset-git-history.md) — start from one commit once the site is stable
- [Suggestions](docs/suggestions.md) — content ideas, Photos, and easter eggs

## SEO & contact

- Meta tags, Open Graph, Twitter cards, and JSON-LD are injected at build time via `index.html` placeholders.
- `robots.txt`, `sitemap.xml`, and `.nojekyll` are written to `dist/` on build.
- `public/og-image.png` is used for social previews.
- Email is **click-to-reveal** in the Start menu (not stored in JSON); address is XOR-encoded in `src/utils/contactEmail.js`.

## Structure

- `src/data/` - JSON content (projects, experience, education, etc.)
- `src/components/desktop/` - desktop icons and right-click menu
- `src/components/taskbar/` - Start button, clock, and Start menu
- `src/components/windows/` - draggable/resizable program windows
