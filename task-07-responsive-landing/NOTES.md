# L07 - Making the landing page responsive

Mobile-first build of the L06 faculty landing page. `css/components.css` holds the
base (single-column) layer and `css/responsive.css` adds width only through
`min-width` media queries.

## Breakpoints and why

| Breakpoint | What changes | Reason |
| --- | --- | --- |
| base (0px+) | one column everywhere, 44px hamburger, stacked news/events | A 320-360px phone must fit without horizontal scroll, so containers use `width: min(100% - 2rem, 1120px)` and the nav collapses behind the `#nav-toggle` checkbox |
| `600px` | programme gallery 1 to 2 columns, stats 1 to 4, footer 1 to 2 columns | Two 220px cards plus the gap fit comfortably from ~600px, so the gallery stops wasting vertical space |
| `900px` | nav becomes a horizontal bar, about section side by side, news/events become two named grid areas | This is where the header items and the two text columns can share a line without wrapping, and where the 1.4fr/0.85fr news board stops squeezing the events list |
| `1120px` | gallery 2 to 3 columns, footer 4 columns | Three cards need roughly 3 x 220px + gaps + page padding, which lands at the full 1120px shell |

## Techniques used

- **Fluid type:** `clamp()` on `.hero__title` and every `h2` - no fixed font sizes.
- **Cropped hero image:** `.hero__media` is `width/height: 100%` with
  `object-fit: cover` and `object-position: center 45%` so the building stays in
  frame at every width.
- **Centred shell:** `.shell { width: min(100% - 2rem, 1120px); margin-inline: auto; }`
- **Collapsing nav:** an off-screen checkbox (`#nav-toggle`) plus a `<label>`; no
  JavaScript. At 900px the label is hidden and the nav becomes a static row.
- **Motion:** one `@keyframes rise-in` entrance on the hero, hover/focus
  transitions on cards and navigation, and a `prefers-reduced-motion: reduce`
  block that switches all of it off.
- **Touch targets:** hamburger 44 x 44px, buttons padded to at least 40px tall.

## Screenshots

Taken at the three widths the brief asks for:

- `screenshots/360.png` - phone, single column, nav collapsed
- `screenshots/768.png` - tablet, two-column gallery, horizontal nav
- `screenshots/1280.png` - desktop, three-column gallery, four-column footer

## Verification

- No horizontal scrollbar at 360px (checked against `document.scrollWidth`).
- Heading order is `h1` then `h2` per section, `h3` inside cards.
- All interactive controls are reachable by keyboard; `:focus-visible` outlines
  are 3px in `--accent`.