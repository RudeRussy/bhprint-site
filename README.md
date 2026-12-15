# BH Print — website design preview

A static preview of the proposed BH Print website, published so the design can be
reviewed on a phone or desktop without running anything.

**This is a preview snapshot, not the live site.** The real build is a Rust application:
an **Axum** server rendering the page from **Leptos** components server-side, backed by a
photo store, an admin panel for uploading and captioning images, and an enquiry inbox.
That application cannot run on GitHub Pages, so this repository holds a rendered copy of
the public page, password-locked.

## What is in here

| Path | What it is |
|---|---|
| `index.html` | The password screen. It holds the code that decrypts the page in the browser |
| `locked/` | The rendered page and every image, encrypted with AES-256-GCM |
| `static/` | Stylesheet, logo (SVG), icon and the self-hosted Assistant webfont |
| `robots.txt` | Deliberately disallows indexing — this is a private review link |

The password is the one given to you. Without it the files in `locked/` are unreadable.

## How the real build is put together

- **Front end** — Leptos components (`Header`, `Hero`, `Marquee`, `Strip`, `Origin`,
  `Gallery`, `Tile`, `Contact`, `Feedback`, `Footer`), rendered to HTML by the server on
  each request.
- **Server** — Axum. Also serves `/media`, `/static`, `/thumb` (480px gallery thumbnails),
  the admin panel and the enquiry endpoint.
- **Storage** — SQLite plus files on disk. Argon2 password hashing, CSRF on every write.
- **Admin** — upload, delete, caption per item, reorder, enquiries inbox, change password.

## Notes for review

- Photography and captions come from the studio's own Instagram account.
- Typography is **Assistant**, the default for Shopify's Dawn theme, so the website and
  the forthcoming store can match exactly.
- The logo is a vector reconstruction of the three-hut mark on the business card.
- The enquiry form is inert here (no server); it opens the studio's email address instead.
- Nothing on this page is final. Copy, ordering and photography are all placeholders.
