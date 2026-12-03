# L05 - Styling the Department Mini-Site

The L02 site, restyled with one external stylesheet. There are no inline styles
and no `<style>` blocks anywhere.

## Files

| File | Role |
| --- | --- |
| `styles/styles.css` | The only stylesheet, loaded by all four pages |
| `style-guide.html` | Colours, typography, spacing scale and contrast notes |
| `index.html`, `pages/staff.html`, `pages/contact.html` | The three original pages |

## Design tokens

Six colour custom properties (`--color-primary`, `--color-primary-dark`,
`--color-accent`, `--color-ink`, `--color-muted`, `--color-page`) plus a
`--color-surface`, `--color-border` and `--color-tint`, and an eight-step spacing
scale (`--space-1` to `--space-8`).

## Typography

IBM Plex Sans from Google Fonts, with a fallback stack: `"IBM Plex Sans",
"Segoe UI", system-ui, sans-serif`. Sizes step down from a fluid `clamp()` on `h1`.

## Required behaviours

- navigation links have distinct `:hover`, `:focus-visible` and `aria-current` states
- the programmes table has a `caption`, a coloured `thead`, `nth-child(even)`
  striping and a row `:hover` highlight
- all body text is at least 4.5:1 against its background (ink on page 12.6:1,
  white on primary 7.4:1, accent on white 5.9:1)
- a skip link appears on keyboard focus