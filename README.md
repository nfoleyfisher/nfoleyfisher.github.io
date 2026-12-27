# Research website

Source for Nathan Foley-Fisher's research website. It replicates and replaces
the Google Sites page at <https://sites.google.com/site/nfoleyfisher/home>.
The new site is hosted from a Git repository and edited in this folder; once it
is live, the old Google Site will carry only a pointer to it.

**Status (27 December 2026):** the site is live at
<https://nfoleyfisher.github.io/>, and the old Google Site points to it. Open
points are listed under "Open points" below.

## Decisions

- **Host:** GitHub Pages, on the free `github.io` address. No custom domain.
  The repository is `github.com/nfoleyfisher/nfoleyfisher.github.io` and the
  site's address will be <https://nfoleyfisher.github.io/>. A free GitHub Pages site needs a public repository,
  so everything committed here is public.
- **Design:** plain static HTML and CSS, with no build step and no scripts
  from third parties.
- **Files:** every PDF and data file the site links to is copied into this
  repository and served from it, instead of from Dropbox and Google Drive.
- **CV:** only the single compiled PDF of the current CV goes on the site.
  Nothing else from `CV/` is ever published.
- **Git metadata:** kept outside Dropbox, at
  `C:\Users\nfole\.website-git\WEBSITE`. The `.git` entry in this folder is a
  pointer file, so Git works only from this PC.

## Publishing changes

Edits made in this folder are not on the live site until they are pushed to
GitHub. A push to `main` republishes the site within a minute or two.

**Nathan decides when to push.** Claude Code makes and checks a change,
commits it locally, and says that it is waiting. It pushes only when told to.

## Folder layout

- `README.md`, `CLAUDE.md`: this description and the working rules for Claude
  Code.
- `old-site/`: a snapshot of the five old pages taken on 27 December 2026. Each
  page is saved as the raw `.html` and as a `.txt` extract of its text and
  links. Only the `.txt` extracts are in the repository; the raw `.html`
  files stay on this PC, because they embed Google's own scripts and keys. This is the reference for wording once the old site becomes a pointer.
  Do not edit it.
- `docs/`: the website itself. GitHub Pages serves this folder.
  - `index.html`, `research.html`, `cv.html`, `contact.html`: the four pages.
  - `style.css`: the one stylesheet.
  - `portrait.jpg`: the home page photo, resized from `PHOTOS/img002.jpg`.
  - `favicon.svg`, `favicon.png`: the icon shown in the browser tab (white
    "NFF" on the site's blue). Both files hold the same design.
  - `files/`: the PDFs and data the pages link to (19 files, 14 MB).
  - `figures/`: one figure for each of six papers, shown inside the opened
    abstract on the Research page.
  - `.nojekyll`: tells GitHub Pages to serve the files as they are.
- `PHOTOS/`: the original portrait scans. Excluded from the repository.
- `CV/`: the LaTeX source of the CV. A separate project with its own Git
  history, linked to Overleaf, and its own `README.md` and `CLAUDE.md`. It is
  excluded from this repository by `.gitignore`.

## What the site contains

Four pages, carrying the material of the old site's five. All wording comes
from `old-site/`.

- **Home.** The heading "Nathan Foley-Fisher: Research webpage", the bio, a
  row of links (IIEA, LinkedIn, BIS webpage, SSRN, RePEc, ResearchGate, Google
  Scholar, ORCID), a line with the CV link and e-mail address, the disclaimer
  and the portrait.
- **Research.** Jump links to the four sections, then Published Articles (9),
  Working papers (8), Other publications (a BIS Bulletin and 4 FEDS Notes) and
  Discussions (12). Each entry keeps its links to versions, co-authors and
  press coverage.
- **CV.** One link, labelled with the date of the current CV, to the PDF.
- **Contact.** One line: `E-mail: nathan.foley-fisher [at] bis.org`.

The wording started as an exact copy of the old site. Changes made since, at
Nathan's request (December 2026): the IIEA link and the BIS Bulletin were
added; "policywork" became "policy work"; the bio now says "Federal Reserve
Board", mentions private credit and lists life insurance companies first; the link labels "Linked-in
profile", "REPEC" and "Orcid" became LinkedIn, RePEc and ORCID; the "[link]"
labels on articles became "[article]" or "[chapter]"; "Recent discussions"
became "Discussions"; the handbook chapter gained an abstract; and the CV
link and e-mail address were repeated on the home page.

### Abstracts

The old site had a second copy of the Research page with abstracts, and the
two copies had drifted apart. The new site has one Research page. Each entry
with an abstract has an "Abstract" line that opens it, and the "Show
Abstracts" link at the top opens or closes them all. Twenty-two entries have
abstracts: all 9 articles, all 8 working papers, the BIS Bulletin and the 4
FEDS Notes. The discussions have none.

Six papers also show one figure under the abstract text, chosen by Nathan:
three published (Self-fulfilling Runs, US Life Insurers and Systemic Risk,
Adverse Selection Dynamics) and three working papers (The Birth of Private
Credit, Funds of Funds, The Informational Centrality of Banks). The "Other
publications" get no figures. The figures were cropped from the PDFs in
`RESEARCH/MyPapers`, except the private credit one, which is Panel A of
`fig_21_private_credit_growth.pdf` in
`RESEARCH/INSURANCE/History/06_paper/draft/figures/`. The Self-fulfilling Runs
and Adverse Selection Dynamics figures were cropped from the publishers'
typeset PDFs.

Where the two old pages differed, the new page follows the old plain page:

- "Are US Life Insurers the New Shadow Banks?" appears as a line under the
  handbook chapter "US Life Insurers and Systemic Risk", not as its own
  working paper. Its old abstract, and two links that only the old
  with-abstracts page had (the handbook conference page and a September 2024
  PDF of the chapter), are therefore not on the new site. The chapter's own
  abstract was supplied by Nathan later.
- The first section is headed "Published Articles:".
- The discussion slides are labelled with their year ("FIRS 2019 discussion
  slides").

## Files

The old site served 19 files from Dropbox and Google Drive. All are now in
`docs/files/` under plain names: the CV, the conference poster, the private
credit data archive, the December 2019 securities lending working paper, 12
sets of discussion slides, and the final versions of the European Economic
Review (2016), Financial History Review (2016) and Journal of Money, Credit
and Banking (2013) articles. Links to journals, SSRN, working paper series,
co-authors' pages and press coverage remain external.

All the papers should also be available in `RESEARCH/MyPapers`
(`C:\Users\nfole\Dropbox\RESEARCH\MyPapers`), one PDF per paper under a short
name (`EER.pdf`, `JPE.pdf`, `AEJM.pdf`, ...). Look there first if a paper is
needed for the site. That folder also holds writing notes and other working
files, which are not for the website; copy only the PDF that is wanted.

## Open points

- **European Economic Review (2016) final version.** The old Google Drive
  link asks visitors to sign in, so the file was taken from
  `RESEARCH/MyPapers/EER.pdf` instead. That PDF is the publisher's typeset
  version, marked "(c) 2016 Elsevier B.V. All rights reserved". The other two
  "final version" files are the authors' own manuscripts. Whether to post the
  publisher's version publicly is the user's decision.
- **Dead coverage links, kept on purpose.** A check of all 102 outside links
  on 27 December 2026 found eight not working. Four were fixed with addresses
  Nathan supplied or confirmed (three co-author pages and the AEJ:Macro data
  repository). Nathan chose to leave the other four as they are:
  - Coverage, "Over-the-Counter Market Liquidity and Securities Lending":
    Market Insight (MLex) and Securities Lending Times give page not found;
    Moody's Analytics redirects to the Moody's home page.
  - Coverage, "Securities Lending as Wholesale Funding": the Money and Banking
    primer gives page not found.
  Another 27 links could not be tested because their sites refuse automated
  visitors (SSRN, the publishers' sites, FT, NYTimes, The Economist,
  MarketWatch, NBER, ResearchGate, LinkedIn, openICPSR).
- **CV link on the old site.** The old site's Dropbox link to the CV now shows
  "File Deleted", most likely because the CV folder was moved. The new site
  serves `CV/Dec2026.pdf` instead, as `docs/files/Foley-Fisher_CV.pdf`.

## How the CV reaches the site

The CV is compiled in `CV/` (see `CV/README.md`). To publish a new version,
copy the compiled PDF over `docs/files/Foley-Fisher_CV.pdf`, keeping that
name so links to it from elsewhere keep working, and update the date shown on
the CV page (`docs/cv.html`).

## Moving over from the old site

1. Build the pages in `docs/` and check them against `old-site/` entry by
   entry. Done.
2. Commit, push to GitHub, and turn on GitHub Pages (repository Settings,
   Pages, "Deploy from a branch", branch `main`, folder `/docs`). Confirm
   <https://nfoleyfisher.github.io/> works.
3. Replace the content of the old Google Site with a short note and a link to
   the new address.
4. Update the address on the profiles that list it (BIS, SSRN, RePEc, Google
   Scholar, ORCID, LinkedIn, ResearchGate) and in the CV.
