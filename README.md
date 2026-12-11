# BH Print — website design preview

A static preview of the proposed BH Print website, published so the design can be
reviewed on a phone or desktop without running anything.

**This is a preview snapshot, not the live site.** The real build is a Rust/Axum
application with a photo store, an admin panel for uploading and captioning images, and
an enquiry inbox. That application cannot run on GitHub Pages, so this repository holds
a rendered copy of the public page.

## What is in here

| Path | What it is |
|---|---|
| `index.html` | The rendered public page |
| `static/` | Stylesheet, logo (SVG), self-hosted Assistant webfont, promenade photograph |
| `media/` | The 38 pieces of work taken from the studio's Instagram |
| `robots.txt` | Deliberately disallows indexing — this is a private review link |

## Notes for review

- Photography and captions come from the studio's own Instagram account.
- Typography is **Assistant**, which is the default for Shopify's Dawn theme, so the
  website and the forthcoming store can match exactly.
- The logo is a vector reconstruction of the three-hut mark on the business card.
- The enquiry form is inert here (no server); it opens the studio's email address instead.
- Nothing on this page is final. Copy, ordering and photography are all placeholders for
  the real thing.
