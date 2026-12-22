# Decisions

- 2026-11-19 — Plain static HTML/CSS/JS, no framework, no build step, no package.json, no tests or CI — the owner picked it over Astro; a department must be able to edit and host it anywhere (`PRODUCT.md` § Stack, `AGENTS.md`)
- 2026-11-19 — Nothing invented: no people, claims, courses, years or images that are not in `docs/content.md`; missing content stays visibly pending (part-time faculty "list to come"), never placeholder names (`PRODUCT.md` § Capabilities and Constraints)
- 2026-11-19 — Scope stays "a very basic home page" with a procedural, randomized background; the page links out to the thesis archives instead of hosting work (`PRODUCT.md`)
- 2026-11-19 — Type is The New School's Neue / Neue Display loaded from `fonts.newschool.edu`; the commercial font files are never copied into the repo; no other CDNs, fonts or analytics (`PRODUCT.md` § Brand Commitments, commit c402bba)
- 2026-11-19 — Repo moved from the instructor's private account to public `mfadt/dt.parsons.edu` (commit 775013e)
- 2026-11-19 — Deploy by hand over SSH to the program's Apache host, replacing the placeholder; the 2013–2016 WordPress archives stay reachable with their login/admin paths blocked, rather than everything redirecting home (server `.htaccess`, not in this repo)
- 2026-11-19 — The lost 2017 archive is rebuilt as a static drop-in from raw Wayback captures, edited only to strip analytics, relativize links and vendor two CDN scripts; a university backup restore stays the preferred fix because only it has the images (`2017/README.md`, `docs/it-2017-restore-draft.md`)
