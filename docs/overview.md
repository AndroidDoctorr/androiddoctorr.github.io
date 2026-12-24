# TorrOS site overview

TorrOS is Andrew Torr's personal portfolio and living résumé, styled as an interactive desktop OS. It shows work in internal systems, utility and ISP operations, automation, and web development, alongside personal experiments and music. The desktop is the personality of the site; the work, results, and ways to get in touch should be easy to find even if a visitor never explores it.

## What visitors can do today

- **Desktop:** Open projects and system apps with a click or tap. Project windows show a description, status, stack, feature list, and a public link where available. Projects with screenshots have a carousel and full-size viewer.
- **Start menu:** Read the short profile, open Employment History or Education, and find GitHub, LinkedIn, and a click-to-reveal email link. Settings also contains Skills and Certifications.
- **Window controls and taskbar:** Drag or resize windows with a mouse, minimize or restore them from the taskbar, and maximize, restore, or close them. The tray displays a clock and Indianapolis weather from Open-Meteo. The weather widget does not request the visitor's location.
- **Music:** Play tracks from the bundled library. Album and track metadata are maintained in JSON.
- **Terminal:** Open it from the desktop or Start menu, or use `Ctrl`/`Cmd` + backtick. It is an in-browser simulation, not a system shell. `help` lists commands, including a calculator and project launchers.
- **Discovery:** The Recycle Bin holds archived projects, and Settings can reveal hidden desktop icons. Hidden items and screenshots of private projects are still public if shipped in the site bundle. Click-to-reveal email is obfuscation, not a way to keep the address private.

**Not implemented yet:** a Photos folder or gallery, a dedicated quick résumé view, shareable URLs for individual projects, or a portfolio-facing homepage outside the desktop shell.

## Where to make changes

- `src/data/basic-info.json`: profile, summary, current focus, and social links. The Start menu currently shows the summary but not `currentFocus`.
- `src/data/experience.json`, `education.json`, `skills.json`, `certifications.json`: résumé content. Use `src/assets/banners/` for the work and school banners; the asset resolver maps organization names to files.
- `src/data/projects.json`, `hidden-projects.json`, `recycle-bin.json`: public-facing project descriptions, including intentionally less prominent items. Put screenshots in `src/assets/screenshots/<project-slug>/` and project icons in `src/assets/icons/`. `src/assets/index.js` resolves those files and supplies filename-based screenshot captions in the absence of authored ones.
- `src/assets/music/`, `src/assets/album_art/`, `src/data/music.json`, `src/data/albums.json`: media and metadata. See the [music library instructions](../src/assets/music/README.md).
- `src/App.jsx`, `src/hooks/useWindowManager.js`, `src/components/`: shell orchestration, window state, and desktop, taskbar, and window UI. `src/terminal/` handles the simulated commands and arithmetic. `src/styles/desktop.css` contains most of the shell and app styling.
- `index.html`, `vite.config.js`, `public/og-image.png`: page metadata, social cards, the no-JavaScript introduction, and build-generated `robots.txt` and `sitemap.xml`. Profile values also appear in `src/config/site.js` and `src/data/basic-info.json`; keep them aligned until consolidated.

The site is React and Vite with no application backend. It builds to `dist/`; the Pages Actions workflow uploads that folder. Browser settings use local storage. For local work, use Node 24, then run `npm ci` and `npm run dev`. Use `npm run build:pages` and `npm run preview` to check the production build.

## Maintainer docs

- [Roadmap and baseline findings](roadmap.md): current priorities and what counts as done.
- [Deploy to GitHub Pages](deploy-github-pages.md): build, publish, and configure GoDaddy DNS.
- [Reset Git history](reset-git-history.md): one-commit cutover once the owner approves a stable snapshot.
- [Suggestions and easter eggs](suggestions.md): ideas to consider before adding them to the roadmap.
