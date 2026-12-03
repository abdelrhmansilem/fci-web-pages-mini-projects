# Web Pages Programming - Mini Projects

Seven mini projects built for the **Web Pages Programming** course at the Faculty of
Computers & Information.

**Student:** عبدالرحمن أحمد سليم (Abdelrhman Ahmed Silem)
**Section:** 5

**Live site:** https://fci-web-pages-mini-projects.vercel.app/
**Repository:** https://github.com/abdelrhmansilem/fci-web-pages-mini-projects

Open `index.html` for the hub, or jump straight to any task below.

## Projects

| # | Project | Folder | Focus |
| --- | --- | --- | --- |
| L01 | Personal Web Card | `task-01-personal-card/` | Semantic HTML, links, images with `alt` |
| L02 | Three-Page Department Mini-Site | `task-02-mini-site/` | Navigation, relative paths, `figure`/`figcaption` |
| L03 | Semantic Course Catalogue | `task-03-catalogue/` | Landmarks, nested lists, data table, video, map, FAQ |
| L04 | Student Course Registration Form | `task-04-registration/` | Fieldsets, labels, `optgroup`, native validation |
| L05 | Styling the Department Mini-Site | `task-05-styled-site/` | External CSS, design tokens, one web font, tables |
| L06 | Faculty Landing Page | `task-06-faculty-landing/` | Grid, Flexbox, `grid-template-areas`, sticky header |
| L07 | Making the Landing Page Responsive | `task-07-responsive-landing/` | Mobile-first, `min-width` breakpoints, `clamp()`, reduced motion |

## Ground rules followed

- **No frameworks.** No Bootstrap, no Tailwind, no CSS or JS libraries.
- **No build step.** Every folder runs by opening its HTML file directly.
- **No extra features.** Each build adds only the layer its lecture introduced:
  L01-L04 are unstyled HTML (styling starts in L05), L05 adds one external
  stylesheet, L06 introduces Grid and Flexbox, L07 makes that layout responsive.

## Running it

```bash
# any static server works, for example
python -m http.server 8000
# then open http://localhost:8000/
```

The pages also work from the file system, except the L03 Google Maps iframe,
which needs an `http(s)` origin.

## Assets

All illustrations are hand-written SVG (`images/*.svg`), so there are no binary
dependencies and nothing to license. The L03 promo clip is a 12-second 1280x720
MP4 generated locally with ffmpeg, captioned by `media/promo.en.vtt`.