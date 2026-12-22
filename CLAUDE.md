# Jessilyn Stewart Peaslee author website

One-page static author site for Jessilyn Stewart Peaslee (fairy-tale retellings, publisher Bright Haven Books).
The whole site is `index.html` (about 1,700 lines, all CSS and JS inline, one `<script>`). No build step, no
framework, no package manager. The spec it was generated from is `CLAUDE_CODE_PROMPT.md`; read it before changing
copy, colours or sections.

Note the spelling: the author is "Jessilyn" (double s); the repo/folder name is "jesilyn".

## Hosting and deploy
- GitHub `joshcarr6/jesilynstewartpeaslee`, branch `main`. Per the spec and `commit-photo.sh`, Netlify auto-deploys
  every push to `main`. There is no `netlify.toml`, `_redirects` or `_headers`; settings live in the Netlify UI
  (not verified from here). **Pushing to main publishes the live site: only when Josh asks.**
- The contact form is a Netlify Form (`data-netlify="true"`, honeypot `bot-field`); it only works when deployed.
- Newsletter form posts to Mailchimp (`jessilynstewartpeaslee.us12.list-manage.com`).

## Run locally
```sh
python3 -m http.server 8000    # then open http://localhost:8000 (verified 2026-12-22: page and hero image 200)
```
Opening `index.html` directly also works, except the forms.

## Test / lint
None exist. Checked 2026-12-22: every local asset `index.html` references (covers, author photo, logo, hero image)
exists in the repo. After an edit, re-check that, and view the page at phone and desktop widths.

## Files
- `index.html`: the site. Book covers `*.webp`, `author-photo.jpg`, `brighthaven.png` (logo and favicon),
  `website cover (4).png` (hero and og:image; the space in the name is real, URL-encode it).
- Untracked, leave alone: `website cover.pdf` (8 MB source art) and `commit-photo.sh`, a one-off helper whose
  hard-coded path (`~/Documents/GitHub/...`) is stale. Don't run it.

## Gotchas
- Book buy links (Amazon, a.co short links, brighthavenbooks.com) and award names are facts: change only from a source.
- Brand rules from the spec: every book is a "Clean Read"; warm, wholesome voice; she is a busy mom who wants zero
  maintenance, so avoid anything that adds upkeep (no build tools, no JS dependencies).
