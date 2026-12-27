# Research website project

This folder holds the source of the user's personal research website, live at
<https://nfoleyfisher.github.io/>. It is a small static site, edited here and
published by pushing to GitHub. It replaced the user's Google Sites page,
which now only points to it. `README.md` describes the site, records the
decisions and lists the open points; read it before making changes.

## Current state

As of the end of the session on 27 December 2026:

- The site is live and complete. Run `git status` to see whether any local
  commits are waiting for the user's word to push.
- The repository is `https://github.com/nfoleyfisher/nfoleyfisher.github.io`
  (public). GitHub Pages serves the `docs/` folder of `main`; a push
  republishes the site within a minute or two.
- Git metadata is outside Dropbox at `C:\Users\nfole\.website-git\WEBSITE`;
  the `.git` entry here is a pointer file, so Git works only from this PC.
- Commits use the name "Nathan Foley-Fisher" and the user's GitHub noreply
  address, set for this repository only. Never commit under a real e-mail
  address.
- Nothing is pending. README's "Open points" lists what the user still has to
  do or confirm, and ideas that were raised but not taken up. Do not act on
  those ideas unless asked.

Update this section and `README.md` when the state changes.

## Hard rules

1. **Only the single compiled CV PDF goes on the website.** From `CV/`, the one
   file that may ever be copied into this repository is the compiled PDF of
   the current CV. No LaTeX source, no earlier versions, no publications list,
   no cover letters, and nothing else from that folder.
2. **`CV/` is a separate project.** It has its own Git history (linked to
   Overleaf) and its own `CLAUDE.md`, whose rules apply to any work inside it.
   It is excluded here by `.gitignore`; never remove that line, never add
   `CV/` with `git add -f`, and never restructure it for the website's sake.
3. **The repository is public.** Every committed file is on the open web,
   including files outside `docs/`. Check `git status` before each commit for
   anything private. `CV/` holds cover letters, transcripts, certificates,
   teaching evaluations and reference names. `PHOTOS/`, `figure-candidates/`
   and `old-site/*.html` are also excluded by `.gitignore` and must stay out.
4. **The user says when to push.** Never run `git push` on your own
   initiative. Make the change, check it, commit it locally, and report that
   it is committed but not yet on the live site. Push only when the user
   tells you to in the current conversation. An earlier go-ahead does not
   cover later changes, and a request to change the website is not by itself
   a go-ahead to push. Never force push. The same holds for anything else
   that publishes, such as changing the repository's GitHub settings.
5. **Do not touch the old Google Site or external profiles.** The user edits
   those. Offer the text for them to paste.
6. **Keep the e-mail address obfuscated** on the site
   (`nathan.foley-fisher [at] bis.org`). No `mailto:` link and no plain
   address in the page source.
7. **Do not edit `old-site/`.** It is the record of the old site as it stood.
   Its raw `.html` files must stay out of the repository: Google Sites pages
   embed a Google API key, which GitHub's secret scanning flagged on 27
   December 2026. Before committing any page saved from another website,
   search it for keys and tokens.

## Content rules

- **Change only what is asked.** The site began as an exact copy of the old
  site; the user has since asked for specific changes of wording and content,
  listed in README under "Wording". Those changes stand: do not revert them
  to the old site's wording. Beyond them, do not add, drop, reorder or reword
  entries unless asked. Do not correct spelling or wording on your own
  initiative; point out anything that looks like a slip and let the user
  decide.
- **Use supplied text word for word.** That applies to text the user gives
  and to anything restored from `old-site/*.txt`.
- **Keep every link, including the four dead ones.** Each research entry has
  links to co-authors' pages, to versions of the paper and to press coverage.
  The user decided to keep four dead press-coverage links (README, "Open
  points"); do not remove or flag them again. Some co-authors have no link,
  and G. Gorton is linked to different pages in different entries; leave both
  as they are.
- **Host the files here.** A PDF or data file the site offers is copied into
  `docs/files/` under a plain descriptive name and linked from there. Links
  to journals, SSRN, working paper series, co-authors' pages and press
  coverage stay external.
- **Where to find papers.** PDFs of the user's papers are in
  `C:\Users\nfole\Dropbox\RESEARCH\MyPapers`, under short names (`EER.pdf`,
  `JPE.pdf`, ...). Look there before asking for a file. Copy only the PDF
  needed; the writing notes and other working files there are private. Read
  the first page of any PDF before adding it to the site, and tell the user
  if it is a publisher's typeset version.
- **One source for the research entries.** `docs/research.html` holds each
  entry once, with its abstract in a `<details>` element; do not create a
  second copy of the page.
- **Research entry markup.** Each entry is an `<article class="entry">` with a
  `<p class="cite">` line, an optional `<ul class="meta">` (co-authors, awards,
  coverage) and an optional `<details class="abstract">`. Add new entries in
  the same form, at the top of their section. Link labels sit inside square
  brackets. Label a link by what it leads to ("article", "chapter",
  "FEDS WP"), never just "link". The section `id`s are the targets of the
  jump links at the top of the page; keep them in step. Each section heading
  ends with a `[top]` link (`<span class="to-top">`); give any new section
  one too.
- **Figures.** A paper may show one figure inside its abstract: a `<figure>`
  with an `<img>` (with `width`, `height`, `loading="lazy"` and a descriptive
  `alt`) and a short `<figcaption>`, placed after the abstract's paragraph.
  Image files go in `docs/figures/`, named after the paper, about 1300 pixels
  wide (the figure is shown at the full width of the abstract and must stay
  sharp), with white margins trimmed. The user chooses which papers get a
  figure and which figure; propose candidates and wait. No figures for
  "Other publications".
- **The CV and e-mail appear twice.** They are on the home page and on their
  own pages. When the e-mail changes, change both. The CV's date label is
  only on `cv.html`.
- **Page descriptions.** Each page's `<head>` carries the same description
  and link-preview tags, written from the bio. If the bio changes materially,
  update them in all four pages.
- **Stay in step with the CV.** The publication lists also appear in
  `CV/2026_12.tex` and `CV/PublicationsList.tex`. When an entry changes on the
  site, tell the user if the CV now disagrees. Do not edit the CV to match
  without being asked.
- **Write names with their accents** (Stéphane) in UTF-8 on the site. The CV
  sources use LaTeX escapes instead; that difference is deliberate.

## Design

Plain static HTML and CSS: no build step, no framework, no site generator.
The pages are edited by hand. The header and navigation are repeated in each
of the four pages, so change them in all four. There is one shared
stylesheet.

- **Size.** Text size and page width follow the old Google Site, at the
  user's request: about 14pt text and a page up to about 1200 pixels wide on
  a monitor, narrowing fluidly for tablets and phones. Do not make the text
  smaller or the column narrower.
- **Header.** It stays at the top of the window while the page scrolls.
- **Home page.** The heading and text are on the left and the portrait on the
  right, with the top of the portrait level with the top of the heading's
  letters. The user asked for exactly this alignment.
- **Icon.** White "NFF" on the site's blue, in `favicon.svg` and
  `favicon.png`.
- **No third parties.** No analytics, cookies, trackers, web fonts or other
  outside requests. The only script is the short one at the foot of
  `research.html` that opens or closes all abstracts.
- **Links.** Use relative links between pages and to files, so the site works
  both when opened from disk and at its public address.

## Checking work

After changing a page:

1. Take screenshots with headless Edge and look at them, at monitor width
   (1440), tablet width (820) and 500 pixels:
   `msedge.exe --headless=new --disable-gpu --hide-scrollbars
   --screenshot=<png> --window-size=W,H <file URL>`.
2. Know the tool's limits. It cannot go narrower than 500 pixels. A
   screenshot of a page scrolled away from the top comes out blank, so the
   fixed header, the jump links and the `[top]` links cannot be checked this
   way; ask the user to check those in a browser. To see an opened abstract
   or a figure, make a throwaway copy of the entry in the scratchpad with
   `open` added to its `<details>`.
3. Confirm that local links resolve and that any new file opens.
4. After a push, download the changed files from the live address and compare
   them with the local copies before saying the change is live.
5. Report what was checked and what was not.

Some sites refuse automated visitors (SSRN, most publishers, newspapers,
openICPSR), so a link to them cannot be tested from here. Say so; do not try
to get round the block.
