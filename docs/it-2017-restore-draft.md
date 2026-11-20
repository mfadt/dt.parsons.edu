# DRAFT email to New School web services — restore mfadt.parsons.edu/2017

Not sent. Owner to review recipients/names before sending.

---

To: Web Services / Infrastructure (The New School)
Subject: Backup restore request — deleted WordPress install at mfadt.parsons.edu/2017 (SPECTRUM thesis archive)

Hi,

https://mfadt.parsons.edu/2017/ — the MFADT Class of 2017 thesis show site
("SPECTRUM", a WordPress install under /2017/ on the same Apache host) — now
returns HTTP 302 to the home page on every path. We believe the directory was
deleted between November 2024 and today.

Evidence (checked 2026-11-19/20):

- Every path under /2017/ 302s to https://mfadt.parsons.edu/ — including files
  that verifiably existed in November 2024:
  /2017/wp-content/themes/mfadtspectrum/css/burger.min.css,
  /2017/wp-includes/css/classic-themes.min.css (last Wayback 200: 2024-11-22),
  /2017/index.php.
- Sibling archives on the same docroot are intact: /2013/–/2016/ live WordPress
  installs, /2018/ and /2019/ static exports. Only /2017/ is gone.
- Since the home page redeploy (2026-11-19), the server soft-redirects ALL
  unknown paths to /, which hides the missing archive behind an apparent
  working link.

Requests:

1. Check whether /2017/ (or a renamed copy) survives on that server or in
   hosting backups; any snapshot from 2024-11-22 onward includes the full
   install (WP was core 6.4.5 at the time).
2. If a backup exists: restore to /2017/ (preferred), or to a staging path we
   can export from — we can convert it to a static export so it stays
   maintenance-free.
3. If no backup exists, please say so; we have a partial page-level
   reconstruction from the Internet Archive ready to publish in its place.

Why it matters: this is the published thesis archive for the 2017 cohort
(project pages, student and faculty profiles). The Internet Archive captured
the pages but never crawled the site's wp-content/uploads/ media, so all
thumbnail and project imagery survives only in university copies (the 364
affected URLs are attached). A backup is the only complete restoration.

Timeline: show May 2017 (theme mfadtspectrum, WP multi-site "site 3"); site
maintained past the show; last surviving live-file capture 2024-11-22;
confirmed gone 2026-11-19.

Happy to walk through the evidence or help on our side.

Thanks,
[Name]
