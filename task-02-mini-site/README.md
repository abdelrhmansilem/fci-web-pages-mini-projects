# Three-Page Department Mini-Site

Three HTML pages for a department: `index.html`, `pages/staff.html` and `pages/contact.html`.
Every page is valid HTML5, has no CSS (styling comes in project 05) and shares the same navigation bar.

## Elements used

- `header`, `nav`, `main`, `section`, `footer` for the page regions
- `h1`, `h2`, `h3` for the heading outline (one `h1` per page, no skipped levels)
- `p`, `ul`, `li` for text and the navigation list
- `figure` + `figcaption` for the captioned photo on the home page
- `img` with `alt` text on every image
- `address` for the department postal address
- `a` with `mailto:`, `tel:` and an external map link
- `aria-current="page"` on the link of the page you are on
- relative paths: `index.html` and `pages/…` from the root, `../index.html` and `../images/…` from the pages folder
- an in-page `#top` link ("Back to top") on the contact page

## Notes

- Staff names, e-mail and phone number are placeholders.
- Validator screenshots for all three pages are in `docs/`.
