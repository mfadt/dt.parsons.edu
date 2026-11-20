# MFADT 2017 — SPECTRUM thesis show (reconstruction)

Reconstructed archive of https://mfadt.parsons.edu/2017/ (Parsons MFA Design +
Technology Class of 2017 thesis show, "SPECTRUM", May 2017). The original
WordPress install under `/2017/` was deleted from the `mfadt.parsons.edu`
server between 2024-11-22 (last surviving live-file capture) and 2026-11-19.
See `docs/it-2017-restore-draft.md` for the restore request to university
web services.

## Provenance

- Every HTML page and asset below is a byte-for-byte raw capture from the
  Internet Archive Wayback Machine (`web.archive.org/web/<ts>id_/…`), using
  the latest 200-status capture per URL from the site's CDX index. Each HTML
  file carries an inline provenance comment with its capture timestamp and
  source URL. Fetch date: 2026-11-20.
- Google Analytics snippets were stripped; absolute `mfadt.parsons.edu/2017/…`
  references were rewritten to relative paths; two CDN scripts the original
  pages loaded (jQuery 3.1.1, ScrollReveal 3.3.2) are vendored under
  `wp-content/external/`. Nothing else was edited.

## What is here

- `index.html` — show home (event schedule), latest capture 2024-07-26
- `people/` — index + 79 individual student/faculty pages (mostly 2019 captures)
- `projects/` — the projects INDEX (project titles, thumbnails referenced, and
  links per person), latest capture 2024-09-17
- `acknowledgements/` — credits page, 2024-09-17 capture
- `wp-content/themes/mfadtspectrum/`, `wp-content/plugins/revslider/`,
  `wp-includes/` — theme/plugin assets exactly as archived

## What could NOT be restored

- **`wp-content/uploads/` media — never crawled by the Wayback Machine.** All
  364 project thumbnails, profile photos, and background images (URLs
  preserved in the HTML, enumerated in `docs/2017-missing-uploads.txt`) will
  404 until the university backup is found. The pages render structurally
  without them.
- Individual 2017 project detail pages — the original site linked projects to
  each person's profile page (not standalone project pages); those profile
  pages are included. Wayback's capture of `/2017/projects/` is the full
  index, so no project entry is lost, only its imagery.
- Two large unused theme GIFs (SPECTRUM-landscape/portrait, ~5 MB each) were
  archived but are not referenced by any restored page; they were intentionally
  left out of the repo to keep it light. They remain on Wayback.

## Serving

Static drop-in: copy this directory to the docroot as `/2017/` (or serve the
repo root with any static server and open `/2017/`). `python3 -m http.server`
from the repo root works for local review.

## Maintenance

This subtree is a frozen historical archive; do not restyle it to match the
home page's design system — its flat-sheet/red-pencil/measure rules govern
`css/score.css` only.
