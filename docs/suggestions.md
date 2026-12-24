# Ideas for the next TorrOS release

These are suggestions, not commitments. Put selected work and its exit check in the [roadmap](roadmap.md).

## What I'd put in front of visitors

1. **Lead with the systems work.** “I build software for utility and ISP operations” says more than a generic full-stack label. Follow it with concrete examples: outage communications, workflows, and dashboards. Turn `currentFocus` into a short “Now” note if Andrew wants to keep it current.
2. **Choose three projects that make different points.** A sanitized NineStar outage communications or workflow case study would show applied operations work, if it's OK to discuss publicly. ScenAIrio could show a public product with a clear demo; Turbo-API could show reusable engineering shipped as a package. Indomar could take a slot if Andrew wants the emphasis on practical AI tooling. Offer a specific public artifact for private work, such as a redrawn diagram or a screenshot made with demo data.
3. **Give the résumé a plain, shareable path.** A `/resume/` page with print styles and semantic headings would let hiring managers read or print it without opening windows. Generate it from the same content as the desktop so one update applies to both. Consider stable project URLs next, so a link opens the relevant case study instead of the desktop alone. Make any new URLs directly loadable on Pages.
4. **Treat Photos as a maker portfolio.** Lead with one 3D print, one artwork, and one other build. Show the finished object first; use a few process photos to explain the design, materials, what changed between iterations, and what you'd do differently. Publish stripped, web-sized exports rather than originals with camera or location metadata.

## What to clarify, shorten, or move

- **Ownership and outcomes:** In employment entries, put what changed up front. The Eleven Fifty student and class counts already give useful scale. Use similar evidence for internal tooling when exact numbers are known and shareable. For the VeriCite accessibility claim, clarify the exact WCAG version, scope, and how conformance was assessed.
- **Project status and links:** Standardize labels such as “Live demo,” “Open source,” “Private case study,” “Prototype,” and “Archived.” Explain what a visitor can actually try. Review links manually, including the historical school links and the public demos, before presenting them as current.
- **Cut UI dead ends:** Remove the disabled “View (coming soon)” menu item until it does something. Replace “No screenshots yet” with nothing or a substantive fallback, such as a short architecture note. Keep the desktop icon set curated so the strongest work isn't buried.
- **Professional tone in the main path, personality in the details:** Move the jokier Beardyman VR feature bullets into an optional note or an easter egg; keep the project overview about the audio and interaction design. Keep the weather widget if the Indianapolis connection means something to you, but leave it secondary to work and contact.
- **Choose what is genuinely public:** A category marked “private,” a translucent icon, and the Recycle Bin all change presentation, not access. Keep only the descriptions, media, and demos you intend visitors to see. If the email address needs to stay private, publish an alias instead of relying on click-to-reveal.

## Easter eggs worth building

- **`about --credits`:** Unlock a small credits panel with the design inspirations and a handwritten note about the portfolio. Natural extension of the existing terminal; a good first pick.
- **Blueprint view:** A discreet toggle on a 3D print shows the first prototype or a wireframe with annotations. It rewards a second look and tells a real design story even without a hidden trigger.
- **Recycle Bin restore:** One deliberately silly “lost” project has a Restore button that reveals a one-off desktop icon for that session. No actual file operations or persistence required.
- **Warp mode:** A command inspired by the USS Concordia project toggles a starfield wallpaper. Keep it silent, reversible, and static when reduced motion is enabled.
- **Album liner notes:** In Music, let curious listeners open a little note about how a track was made, plus a favorite hidden bonus track that plays only after a click.

Keep the eggs optional. No autoplay, surprise audio, or hidden steps to reach the résumé, project links, or contact.
