# L03 - Semantic Course Catalogue

One page that exercises every landmark the lecture introduces. No CSS.

## What is where

| Element | Purpose |
| --- | --- |
| `header` + `nav` | Page title and in-page navigation |
| `main` | Wraps the primary content |
| `section` | Programmes, promo video, map, FAQ |
| `article` | The core-courses block, which stands on its own |
| `aside` | Quick facts and advising hours |
| `footer` | Contact line |

## Required details

- **Nested list:** three programmes, each with two tracks inside a nested `ul`.
- **Table:** `caption`, `thead` with `scope="col"`, row headers with `scope="row"`,
  five courses, and a `tfoot` cell using `colspan="3"`.
- **Video:** `controls`, `poster`, `source`, plus a `<track kind="captions">` pointing
  at `media/promo.en.vtt`, and fallback text with a download link.
- **Map:** an `iframe` with a descriptive `title` and `loading="lazy"`.
- **FAQ:** four `details`/`summary` pairs.
- **Heading outline:** one `h1`, then `h2` per section, `h3` inside the article.

## Media

`media/promo.mp4` is a 12-second 1280x720 H.264 clip with a silent audio-free
track, generated locally with ffmpeg. The captions in `media/promo.en.vtt` match
the on-screen text.