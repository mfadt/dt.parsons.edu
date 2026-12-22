# HANDOFF — dt.parsons.edu

Current state only; overwrite each session. Standing rules: `AGENTS.md`. Decisions: `DECISIONS.md`.

## Mission
The one-page home of Parsons' BFA/MFA Design & Technology programs ("The Executed Chance Score"): static
HTML/CSS/JS that names the faculty and links out to apply, curriculum and the 2011–2026 thesis archives.
Also the place where lost archive years are rebuilt (`2017/`).

## State (2026-12-21)
- **Live:** deployed by hand over SSH to the program's Apache host on 2026-11-19 (origin's `c402bba` page,
  replacing a 2019 placeholder). Nothing deploys automatically; a commit reaches the site only when someone
  copies the files. The server's `.htaccess` (not in this repo) sends unknown paths home, lets the 2013–2016
  WordPress archives through and blocks their login/admin paths.
- **origin/main** `775013e` (2026-11-19). Local `main` is **3 commits ahead, unpushed**:
  - `a894a34` — `2017/`: static rebuild of the 2017 SPECTRUM thesis show from Wayback captures (home, people
    index + 79 profiles, projects index, acknowledgements, theme assets); provenance in `2017/README.md`;
    `docs/it-2017-restore-draft.md`, a draft restore request to university web services (not sent).
  - `64b2d1e` — `docs/2017-missing-uploads.txt`: the 364 `wp-content/uploads` media URLs Wayback never crawled.
  - `1e26f59` — cross-references between the two docs.
- **Identity:** origin's older history is authored with the profcarroll GitHub noreply address; from the
  three commits above on, commits use the institutional mfadt-lane address (re-authored 2026-12-21 so the
  identity firewall accepts them).
- **Owner's uncommitted work (don't stage it unasked):** `docs/content.md` adds a "Social Media" list (names
  only, no URLs yet); untracked `docs/agent-dossier.md` (assessment draft).

## Open problems (ranked)
1. `/2017/` is gone from the server, so the page's 2017 link lands on the home page. Restoring from a
   university backup is preferred (brings the images back); the static `2017/` is the fallback.
2. The 3 commits are unpushed; the 2017 rebuild is not deployed.
3. Part-time faculty list is pending ("list T/K" in `docs/content.md`, "list to come" on the page). Never fill it in.
4. Content discrepancies to confirm with the owner before "fixing": `PRODUCT.md` says 13 full-time faculty,
   `docs/content.md` lists 14; MFADT 2019 link text vs href differ (see `AGENTS.md` last paragraph).
5. The 2013–2016 archives still run old WordPress in public; converting them to static HTML is undecided.

## Next steps (ranked)
1. Owner reviews and sends the IT restore draft (fill in recipients/name; attach the uploads list).
2. Push `main` (needs the owner's go-ahead; public repo).
3. Deploy: IT restore if it comes back, otherwise copy `2017/` to the docroot. Recheck the live 2017 link.
4. When the owner supplies them: part-time faculty and social-media URLs into `docs/content.md`, then `index.html`.
5. Decide the 13-vs-14 faculty and 2019-link questions; then update `PRODUCT.md`/`docs/content.md` together.

## Environment
- No build, no tests, no CI, by decision. Preview: `python3 -m http.server 8000`, open `/` and `/2017/`.
  Check 320/390/560/980/1440 px, JS off, reduced motion (`AGENTS.md` § Testing & QA).
- Content authority is `docs/content.md`; visual authority is `DESIGN.md`; product constraints `PRODUCT.md`.
  `.impeccable/` is design-tool state, don't hand-edit.
- The local folder is `mfadt.parsons.edu`; the repo is `mfadt/dt.parsons.edu` (public).
- Git: teaching (mfadt) lane; the repo's configured institutional address; global identity-firewall hook;
  never `--no-verify`. `gh` may be on another account: `GH_TOKEN=$(gh auth token -u profcarroll)`.
- Server SSH works only from the campus network or the university VPN (as noted 2026-10).

## Pointers
- `AGENTS.md` (architecture, conventions, design rules), `PRODUCT.md`, `DESIGN.md`, `docs/content.md`.
- `2017/README.md` (rebuild contract), `docs/it-2017-restore-draft.md`, `docs/2017-missing-uploads.txt`.
