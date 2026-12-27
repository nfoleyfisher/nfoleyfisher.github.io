# Research website project

This folder holds the source of the user's personal research website: a small
static site that replicates and replaces
<https://sites.google.com/site/nfoleyfisher/home>. It will be hosted on GitHub
Pages and edited here. The old Google Site will then point to the new one.
`README.md` has the decisions, the content inventory and the migration steps.

## Current state

As of 27 December 2026:

- The Git repository is on branch `main`, tracking `origin`
  (`https://github.com/nfoleyfisher/nfoleyfisher.github.io.git`, public). The
  first commit was pushed on 27 December 2026. Commits use the name "Nathan
  Foley-Fisher" and the user's GitHub noreply address, set for this
  repository only; never commit under a real e-mail address. GitHub Pages
  must be turned on by the user (Settings, Pages, branch `main`, folder
  `/docs`); until then <https://nfoleyfisher.github.io/> returns 404. Pages has been on
  since 27 December 2026 and the site is live; a push to `main` republishes
  it within a minute or two.
  Its metadata is outside Dropbox at `C:\Users\nfole\.website-git\WEBSITE`;
  the `.git` entry here is a pointer file, so Git works only from this PC.
- `old-site/` holds a snapshot of the five old pages.
- `docs/` holds the built site: four pages, `style.css`, `portrait.jpg` and
  `files/`. It has been checked against `old-site/` and viewed at desktop and
  500-pixel widths; it has not been viewed on a real phone.
- Open point (README, "Open points"): the European Economic Review file in
  `docs/files/` is the publisher's typeset PDF; the user has not yet said
  whether to post it or swap it for an author's version.
- `PHOTOS/` holds the user's portrait scans in several sizes and formats
  (about 55 MB). It is excluded by `.gitignore`. Only the one image chosen for
  the home page is copied into `docs/`: `portrait.jpg`, made from
  `img002.jpg` at 540 by 868 pixels. The user left the choice of image to
  Claude.

Update this section and `README.md` as these change.

## Hard rules

1. **Only the single compiled CV PDF goes on the website.** From `CV/`, the one
   file that may ever be copied into this repository is the compiled PDF of
   the current CV. No LaTeX source, no earlier versions, no publications list,
   no cover letters, and nothing else from that folder.
2. **`CV/` is a separate project.** It has its own Git history (linked to
   Overleaf) and its own `CLAUDE.md`, whose rules apply to any work inside it.
   It is excluded here by `.gitignore`; never remove that line, never add
   `CV/` with `git add -f`, and never restructure it for the website's sake.
3. **The repository is public.** Free GitHub Pages needs a public repository,
   so every committed file is on the open web, including files outside
   `docs/`. Check `git status` before each commit for anything private. `CV/`
   holds cover letters, transcripts, certificates, teaching evaluations and
   reference names.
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
   (`nathan.foley-fisher [at] bis.org`), as on the old one. No `mailto:` link
   and no plain address in the page source.
7. **Do not edit `old-site/`.** It is the record of the old site as it stood.
   Its raw `.html` files are excluded by `.gitignore` and must stay out of
   the repository: Google Sites pages embed a Google API key, which GitHub's
   secret scanning flagged on 27 December 2026. The key is Google's, not the
   user's. Before committing any page saved from another website, search it
   for keys and tokens.

## Content rules

- **Same material as the old site, plus what the user has changed.** Home,
  Research, CV and Contact. The site began as an exact copy; the user has
  since asked for specific changes of wording and content, listed in README
  ("What the site contains"). Those changes stand: do not revert them to the
  old site's wording. Beyond them, do not add, drop, reorder or reword
  entries unless asked.
- **Copy text exactly.** `old-site/*.txt` is the source for anything restored
  or re-checked: bio, disclaimer, titles, co-author names, dates, status
  notes and abstracts, word for word, except where README records a change
  the user asked for. New material the user supplies is also used word for
  word. Do not correct spelling or
  wording on your own initiative; point out anything that looks like a slip and
  let the user decide.
- **Four dead coverage links stay.** The user decided to keep them (README,
  "Open points"). Do not remove or flag them again.
- **Keep every link.** Each research entry has links to co-authors' pages, to
  versions of the paper and to press coverage. Carry them all over. Some
  co-authors have no link, and one co-author is linked to different pages in
  different entries; keep both as they are.
- **Host the files here.** Every PDF or data file that the old site serves
  from Dropbox or Google Drive is copied into `docs/files/` and linked from
  there. Links to journals, SSRN, working paper series, co-authors' pages and
  press coverage stay external. Give the copied files plain descriptive names.
- **Where to find papers.** PDFs of the user's papers are in
  `C:\Users\nfole\Dropbox\RESEARCH\MyPapers`, under short names (`EER.pdf`,
  `JPE.pdf`, ...). Look there before asking for a file. Copy only the PDF
  needed; the writing notes and other working files there are private. Read
  the first page of any PDF before adding it to the site.
- **One source for the research entries.** `docs/research.html` holds each
  entry once, with its abstract in a `<details>` element; do not create a
  second copy of the page. Where the two old pages differed, the user chose
  the old plain page's version (README, "Abstracts").
- **Research entry markup.** Each entry is an `<article class="entry">` with a
  `<p class="cite">` line, an optional `<ul class="meta">` (co-authors, awards,
  coverage) and an optional `<details class="abstract">`. Add new entries in
  the same form, at the top of their section. Link labels sit inside square
  brackets, as on the old site. Label a link by what it leads to ("article",
  "chapter", "FEDS WP"), never just "link". The section `id`s are the targets
  of the jump links at the top of the page; keep them in step. Each section
  heading ends with a `[top]` link (`<span class="to-top">`); give any new
  section one too.
- **Figures.** A paper may show one figure inside its abstract: a `<figure>`
  with an `<img>` (with `width`, `height`, `loading="lazy"` and a descriptive
  `alt`) and a short `<figcaption>`, placed after the abstract's paragraph.
  Image files go in `docs/figures/`, named after the paper, at most 1300
  pixels wide (and close to that, since the figure is shown at the full
  width of the abstract and must stay sharp), with white margins trimmed. The user chooses which papers get a
  figure and which figure; propose candidates and wait. No figures for
  "Other publications".
- **The CV and e-mail appear twice.** They are on the home page and on their
  own pages. When the CV's date label or the e-mail changes, change both.
- **Page descriptions.** Each page's `<head>` carries the same description
  and link-preview tags. If the bio changes materially, update them in all
  four pages.
- **Stay in step with the CV.** The publication lists also appear in
  `CV/2026_12.tex` and `CV/PublicationsList.tex`. When an entry changes on the
  site, tell the user if the CV now disagrees. Do not edit the CV to match
  without being asked.
- **Write names with their accents** (Stéphane) in UTF-8 on the site. The CV
  sources use LaTeX escapes instead; that difference is deliberate.

## Design

Plain static HTML and CSS: no build step, no framework, no site generator.
The pages are edited by hand. The header and navigation are repeated in each
of the four pages, so change them in all four. One shared stylesheet. Text size and page width follow the old Google Site, at
the user's request: about 14pt text and a page up to about 1200 pixels wide on
a monitor, narrowing fluidly for tablets and phones. Do not make the text
smaller or the column narrower. Pages must read well on a phone, load quickly and be
easy to edit by hand. No analytics, cookies, trackers, web fonts or other
third-party requests. The only script is the short one at the foot of
`research.html` that opens or closes all abstracts.

GitHub Pages will serve the `docs/` folder of `main`. Use relative links
between pages and to files, so the site works both when opened from disk and
at whatever address it is given.

## Checking work

Headless Edge takes screenshots for checking layout
(`msedge.exe --headless=new --screenshot=<png> --window-size=W,H <file URL>`);
it cannot go narrower than 500 pixels, and screenshots of a page scrolled
away from the top come out blank, so scrolling behaviour (the header that
stays in place) has to be checked by the user in a browser.

After changing a page, open it locally and compare it with `old-site/`: every
section present, entries in the same order, text identical, links resolving,
the layout intact at phone width. Confirm that each file in `docs/files/` opens
and is the file the old site linked to. Report what was checked and what was
not.
