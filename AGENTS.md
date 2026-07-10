# thelastdate.org

A single, self-contained static website. All HTML, CSS, and JavaScript are inlined in one file: `thelastdate.html`. There is no build step, package manager, dependency install, lint, or test suite.

## Cursor Cloud specific instructions

- Static site, no dependencies to install. Python 3 and Node are preinstalled; nothing is needed to develop or run it.
- Run locally with a static file server from the repo root: `python3 -m http.server 8000`, then open `http://localhost:8000/thelastdate.html`.
- The entry file is `thelastdate.html` — there is no `index.html`, so `http://localhost:8000/` shows a directory listing rather than the site.
- The page uses client-side i18n: the language `<select>` in the header re-renders all `data-i18n` text without a page reload.
- All three forms POST to an external Formspree endpoint (`https://formspree.io/f/...`) via `handleSubmit`. Do NOT actually submit forms while testing — it sends real messages. Verify form behavior by filling fields only.
- "Building" just means opening the static file in a browser; there is no lint or automated test tooling.
