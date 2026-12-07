# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Tristan Endo's personal site, a GitHub Pages user site served from the root of the default branch at
`https://tristane028.github.io/`. It has no build step, package manager, linter or tests. Pushing to the default
branch deploys it.

Preview locally:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`. Check changes at phone width as well as desktop.

## Structure

- `index.html` is the whole site. It's a single page with HTML and CSS inline and no scripts.
  The only external dependency is Google Fonts.
- `profile.jpg` is the headshot shown as the gold-ringed circle in the hero. It is only 260×322, so it is capped at
  260px wide. Swap in a larger photo before showing it bigger.
- `Endo_Curriculum_Vitae_MM_DD_YYYY.pdf` are dated copies of the CV. Older ones stay in the repo because links
  elsewhere may point to them. When adding a new CV, update **both** CV links in `index.html` (header nav and footer
  nav) to the new filename.
- `google017456d0cc86377d.html` is Google Search Console verification. Don't rename or delete it.

## Sibling projects linked from the page

Several cards link to other repos that GitHub Pages serves as project sites under the same domain:
`/Springer-Fibers/Visuals.html`, `/Starlight-Pokemon-Datasheet/` (Project Astral) and `/Aerodynamic-Model/`
(Kestrel Kinematics). Changes to those pages belong in their own repos, not here.

## Conventions in `index.html`

- **Styling is almost entirely inline `style=""` attributes**, with only a tiny `<style>` block for `body` and link
  colors. Match this when adding sections. Don't introduce a stylesheet or framework unless asked.
- Layout is flexbox/grid with `flex-wrap` and `min-width: 0` for responsiveness. There are no media queries.
  Sections share `max-width: 1200px; margin: 0 auto; padding: … 40px`.
- Palette: background `#0e0e10` (cards `#121214`, figure insets `#0b0b0c`), text `#e8e4da`, muted text
  `#b9b4a9` / `#a39e93`, gold accent `#c8a25a` (hover `#e2c07e`, highlight `#f3d48f`), borders `#2a2823` /
  `#3a3629`.
- Fonts: Cormorant Garamond for headings, Inter for body text, IBM Plex Mono for eyebrow labels and captions, and
  Noto Serif JP for the 遠藤 monogram.
- Sections are anchored by id (`#top`, `#findings`, `#notebook`, `#outside`, `#contact`), and the header nav links
  to them. Keep the nav in sync if sections are added or renamed.
- Findings cards follow a fixed pattern: a numbered mono eyebrow (`01 · Topic · status`), an `h3` claim stated as
  the result, body text, collaborators/tools line, links, and a `figure` with gold corner brackets holding an SVG
  sketch.
- Copy is plain, first-person and specific. Headlines state the finding rather than the topic.
