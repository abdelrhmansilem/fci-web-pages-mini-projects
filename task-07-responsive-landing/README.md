# Make the Landing Page Responsive (project 07)

The landing page from project 06 plus `css/responsive.css`. No JavaScript: the phone menu is a checkbox
and its label, and the motion is CSS only.

## Files

- `index.html` - the page, with the menu checkbox and the `srcset` hero image
- `css/layout.css`, `css/components.css` - unchanged from project 06
- `css/responsive.css` - everything this project adds: mobile-first rules, the two breakpoints, the
  menu, fluid type, the transitions and the `prefers-reduced-motion` block
- `assets/fonts/` - Inter, stored locally
- `docs/360.png`, `docs/768.png`, `docs/1280.png` - the three screenshots

## Why these two breakpoints

- **40em (640px).** Below 640px the four navigation links plus the brand do not fit on one line without
  shrinking the tap targets under 44px, so the menu stays behind the ☰ button until this width. 640px is
  also where a two-column card gallery still leaves each card about 280px wide, which is enough for a
  three-word title and two lines of text.
- **60em (960px).** Three cards side by side need roughly 3 × 280px plus the gutters, which lands at about
  900px of content width. 960px is the first width where that fits comfortably inside the 72rem container
  and the news area can put the lead story beside the two smaller ones instead of above them.

Between the two breakpoints the page uses the 2-column layout; above 960px it uses the 3-column layout.
The footer follows the same steps (1 → 2 → 3 columns) so the columns never get narrower than a link.
