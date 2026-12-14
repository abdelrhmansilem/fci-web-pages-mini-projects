# Style guide - Department mini-site (L05)

One stylesheet, `css/style.css`, linked from all three pages. No framework, no
inline styles, no build step.

## Palette (eight colours, custom properties on `:root`)

| Token | Value | Used for |
| --- | --- | --- |
| `--color-ink` | `#0d2137` | Headings, footer band |
| `--color-text` | `#42596f` | Body copy |
| `--color-muted` | `#6d8298` | Captions, card descriptions |
| `--color-line` | `#e0e7ee` | Borders and dividers |
| `--color-surface` | `#ffffff` | Cards, header, figures |
| `--color-canvas` | `#f4f7fa` | Page background |
| `--color-accent` | `#0f766e` | Links, active state, brand mark |
| `--color-accent-soft` | `#e7f3f1` | Active nav background, avatars |

Contrast: body text `#42596f` on `#f4f7fa` is about 7.4:1, headings `#0d2137`
on `#f4f7fa` about 14:1, and links `#0f766e` on white about 5.2:1, all above
the 4.5:1 minimum.

## Spacing scale

`--space-1` 0.25rem, `--space-2` 0.5rem, `--space-3` 0.75rem, `--space-4` 1rem,
`--space-5` 1.5rem, `--space-6` 2rem, `--space-7` 3rem, `--space-8` 4rem,
`--space-9` 5.5rem. Every margin and padding on the site uses one of these.

## Type

Inter 400 and 700, self-hosted from `assets/fonts/` (SIL Open Font License,
`LICENSE.txt`), with the fallback stack
`system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif`.
The heading scale is `clamp()` based, so the h1 shrinks on small screens without
a media query. Body line height is 1.65, headings 1.15.

## Components

- **Header**: white bar, brand mark plus department name on the left, navigation
  on the right.
- **Navigation**: each link has a hover state, a visible `:focus-visible` ring and
  an `.active` state for the current page.
- **Cards**: white surface, 1px border, `--radius`, `--shadow-sm`, and a small
  lift on hover. Staff cards hold a round avatar, a name and a role.
- **Figure**: bordered card with the caption separated by a divider.
- **Table**: the office hours table on the contact page uses `border-collapse:
  separate` so the corners stay rounded, with a caption and header cells.
- **Footer**: dark band with the department line.

## Rules kept

- `box-sizing: border-box` on every element.
- No `!important`, no inline styles, no framework classes.
- Everything still reads with the stylesheet removed (the markup is the L02
  mini-site, styled).
