# L07 - Making the Landing Page Responsive

A mobile-first rebuild of the L06 page. The layout starts at one column and only
gains columns through `min-width` media queries.

| File | Role |
| --- | --- |
| `landing.html` | Same content, plus the `#nav-toggle` checkbox and its label |
| `css/components.css` | Base layer: single column, collapsed nav, `clamp()` type |
| `css/responsive.css` | `600px`, `768px` and `1120px` breakpoints |
| `NOTES.md` | Why each breakpoint exists, technique by technique |
| `screenshots/` | `360.png`, `768.png`, `1280.png` |

The nav collapses behind a 44x44 hamburger driven by a checkbox and a `<label>`,
so no JavaScript is needed. The hero image uses `object-fit: cover` with
`object-position: center 45%`, headings scale with `clamp()`, and a
`prefers-reduced-motion` block removes the one `@keyframes` entrance.