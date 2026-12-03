# L02 - Three-Page Department Mini-Site

Plain HTML only: no stylesheet, no scripts.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Welcome heading, two paragraphs, a captioned figure |
| `pages/staff.html` | Four staff members, each with a photo and a short bio |
| `pages/contact.html` | Email, phone and map links, plus an in-page "Back to top" link |

## Navigation

The same navigation bar appears on all three pages. Relative paths change per depth:

- from the root: `pages/staff.html`
- from `pages/`: `../index.html`

## Elements used

`header`, `nav`, `main`, `section`, `article`, `figure`, `figcaption`, `h1`-`h3`,
`p`, `ul`, `li`, `a`, `img` (with `alt`), `footer`, `mailto:` and `tel:` links.