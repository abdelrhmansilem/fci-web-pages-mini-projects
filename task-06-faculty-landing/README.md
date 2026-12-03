# L06 - Faculty Landing Page

Layout is CSS Grid and Flexbox only: no floats, no layout tables, no framework.
All CSS lives in `css/components.css`.

## Sections and ids

| id | Content |
| --- | --- |
| `#hero` | Centred hero: eyebrow, `h1`, one paragraph, two buttons |
| `#about` | Two text columns plus a four-item stats grid |
| `#programmes` | Programme gallery: `repeat(auto-fit, minmax(220px, 1fr))` |
| `#news` / `#events` | News and events, placed with `grid-template-areas` on a shared `.news-board` |
| `#login-btn` | Student login button in the sticky header |

## Details

- the header is `position: sticky` and holds the logo, the nav and `#login-btn`
- the footer is a three-column grid of links plus a brand block, with a legal strip
- hero text sits on the illustration with a gradient scrim so contrast stays
  above 4.5:1
- icons are inline SVG; there are no image-based icons