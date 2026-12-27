# Research website

Source for Nathan Foley-Fisher's research website,
<https://nfoleyfisher.github.io/>. It replaced the Google Sites page at
<https://sites.google.com/site/nfoleyfisher/home>, which now carries only a
pointer to the new address. The site is edited in this folder with Claude Code
and published by pushing to GitHub.

**Status (27 December 2026):** the site is live and complete. What is still
outstanding is listed under "Open points".

## Decisions

- **Host:** GitHub Pages, on the free `github.io` address. No custom domain.
  The repository is `github.com/nfoleyfisher/nfoleyfisher.github.io`. A free
  GitHub Pages site needs a public repository, so everything committed here is
  public.
- **Design:** plain static HTML and CSS, edited by hand, with no build step
  and no scripts from third parties. Text size and page width follow the old
  Google Site and adjust to the screen.
- **Files:** every PDF and data file the site links to is held in this
  repository and served from it, not from Dropbox or Google Drive.
- **CV:** only the single compiled PDF of the current CV goes on the site.
  Nothing else from `CV/` is ever published.
- **E-mail:** shown only as `nathan.foley-fisher [at] bis.org`, so it is not
  harvested. Git commits use a GitHub "noreply" address for the same reason.
- **Git metadata:** kept outside Dropbox, at
  `C:\Users\nfole\.website-git\WEBSITE`. The `.git` entry in this folder is a
  pointer file, so Git works only from this PC.

## Publishing changes

Edits made in this folder are not on the live site until they are pushed to
GitHub. A push to `main` republishes the site within a minute or two. Browsers
cache pages and stylesheets, so refresh with Ctrl+F5 to see a change.

**Nathan decides when to push.** Claude Code makes and checks a change,
commits it locally, and says that it is waiting. It pushes only when told to.

GitHub Pages is set, in the repository's Settings under Pages, to "Deploy from
a branch", branch `main`, folder `/docs`.

## Folder layout

- `README.md`, `CLAUDE.md`: this description and the working rules for Claude
  Code.
- `docs/`: the website itself. GitHub Pages serves this folder and nothing
  else.
  - `index.html`, `research.html`, `cv.html`, `contact.html`: the four pages.
  - `style.css`: the one stylesheet.
  - `portrait.jpg`: the home page photo, resized from `PHOTOS/img002.jpg`.
  - `favicon.svg`, `favicon.png`: the icon shown in the browser tab (white
    "NFF" on the site's blue). Both files hold the same design.
  - `files/`: the PDFs and data the pages link to (19 files, 14 MB).
  - `figures/`: one figure for each of six papers, shown inside the opened
    abstract on the Research page.
  - `.nojekyll`: tells GitHub Pages to serve the files as they are.
- `old-site/`: a snapshot of the five old Google Sites pages, taken on 27
  December 2026 before the old site became a pointer. Each page is saved as
  the raw `.html` and as a `.txt` extract of its text and links. Only the
  `.txt` extracts are in the repository; the raw `.html` files stay on this
  PC, because they embed Google's own scripts and keys. It is the record of
  the original wording. Do not edit it.
- `figure-candidates/`: working material from choosing the figures (crops, a
  preview page and screenshots). Not in the repository. The preview page
  shows the first round of candidates, two of which were later replaced. Safe
  to delete.
- `PHOTOS/`: the original portrait scans. Not in the repository.
- `CV/`: the LaTeX source of the CV. A separate project with its own Git
  history, linked to Overleaf, and its own `README.md` and `CLAUDE.md`. Not in
  this repository.

## What the site contains

- **Home.** The heading "Nathan Foley-Fisher: Research webpage", the bio, a
  row of links (IIEA, LinkedIn, BIS webpage, SSRN, RePEc, ResearchGate, Google
  Scholar, ORCID), a line with the CV link and e-mail address, the disclaimer
  and the portrait. On a wide screen the portrait sits to the right, its top
  level with the heading; on a phone it sits between the heading and the bio.
- **Research.** Jump links to the four sections, a "Show Abstracts" link, then
  Published Articles (9), Working papers (8), Other publications (a BIS
  Bulletin and 4 FEDS Notes) and Discussions (12). Each entry keeps its links
  to versions, co-authors and press coverage. Each section heading has a
  `[top]` link at its right-hand end.
- **CV.** One link, labelled with the date of the current CV, to the PDF.
- **Contact.** One line: `E-mail: nathan.foley-fisher [at] bis.org`.

The header, with the four page links, stays at the top of the window while a
page scrolls. Each page carries a short description for search engines and
link previews.

### Wording

The site began as an exact copy of the old site's text, taken from
`old-site/`. Changes made since, all at Nathan's request in December 2026:

- The IIEA link and the BIS Bulletin entry were added.
- The bio: "policywork" became "policy work"; "Federal Reserve Board of
  Governors" became "Federal Reserve Board"; private credit was added to the
  policy-work sentence; life insurance companies now come first in the list
  of published topics.
- Link labels: "Linked-in profile", "REPEC" and "Orcid" became LinkedIn, RePEc
  and ORCID; "[link]" on articles became "[article]" or "[chapter]".
- "Recent discussions" became "Discussions".
- The handbook chapter gained an abstract, supplied by Nathan.
- The CV link and e-mail address were repeated on the home page.
- Links for three co-authors (B. Narajabad, S. Gissler, E. Yu) and for the
  AEJ:Macro data repository were replaced with current addresses.

### Abstracts and figures

The old site had a second copy of the Research page with abstracts, and the
two copies had drifted apart. The new site has one Research page. Each entry
with an abstract has an "Abstract" line that opens it, and "Show Abstracts"
opens or closes them all. Twenty-two entries have abstracts: all 9 articles,
all 8 working papers, the BIS Bulletin and the 4 FEDS Notes. The discussions
have none.

Six papers also show one figure under the abstract text, at the full width of
the abstract. Nathan chose the papers and approved the figures:

| Paper | Figure | Cropped from |
| --- | --- | --- |
| Self-fulfilling Runs (JPE) | Figure 4 | `MyPapers/JPE.pdf` (publisher's PDF) |
| US Life Insurers and Systemic Risk | Figure 1(a) | `MyPapers/HandbookChapter.pdf` |
| Adverse Selection Dynamics (AEJ:Macro) | Figure 8 | `MyPapers/AEJM.pdf` (publisher's PDF) |
| The Birth of Private Credit | Figure 1, Panel A | `INSURANCE/History/06_paper/draft/figures/fig_21_private_credit_growth.pdf` |
| Funds of Funds | Figure 8 | `MyPapers/FOF.pdf` |
| The Informational Centrality of Banks | Figure 1 | `MyPapers/InfoCentrality.pdf` |

The "Other publications" get no figures.

Where the two old pages differed, the new page follows the old plain page:

- "Are US Life Insurers the New Shadow Banks?" appears as a line under the
  handbook chapter "US Life Insurers and Systemic Risk", not as its own
  working paper. Its old abstract, and two links that only the old
  with-abstracts page had (the handbook conference page and a September 2024
  PDF of the chapter), are therefore not on the new site.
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
files, which are not for the website; copy only the PDF that is wanted. The
private credit and markups papers have no PDF there yet.

## How the CV reaches the site

The CV is compiled in `CV/` (see `CV/README.md`). To publish a new version,
copy the compiled PDF over `docs/files/Foley-Fisher_CV.pdf`, keeping that
name so links to it from elsewhere keep working. Then update the date shown
on the CV page (`docs/cv.html`). The home page's CV link has no date and
needs no change.

The CV on the site, the snapshot `CV/Dec2026.pdf` and Overleaf all hold the
same version, which gives the new website address as the homepage.

## Open points

**For Nathan to do**

- Update the website address on the profiles that list it. A check on 27
  December 2026 found no link to either the old or the new site on the BIS
  author page; SSRN could not be read. Adding the address there would be a
  new entry, not a correction.
- Two co-authors' sites link to old pages of Nathan's: Verani's to the old
  Federal Reserve page, Guimaraes's to the old Google Site.
- View the site on a real phone. It has been checked only down to a window
  500 pixels wide, and the scrolling header and the `[top]` links have not
  been checked by Claude at all.

**For Nathan to confirm**

- The handbook chapter's figure. Nathan asked for a figure from the chapter
  without naming one; Figure 1(a) was chosen for him.
- The private credit figure. It was taken from the figure file dated 24
  December 2026, not from a compiled paper; it should match the December 2026
  version on SSRN.
- Two differences noticed on co-authors' sites: Lee's site links the funds of
  funds paper to SSRN abstract 6157006 where this site uses 5361296, and
  Verani's site titles the markups paper "Annuity Markups: ..." where this
  site says "Life Insurer Markups: ...".

**Decided, recorded so they are not raised again**

- **Publishers' PDFs.** The European Economic Review "final version" in
  `docs/files/` is Elsevier's typeset PDF, and two figures are cropped from
  publishers' PDFs. Nathan chose to publish them as they stand.
- **Four dead press-coverage links stay.** A check of all 102 outside links
  found eight not working; four were fixed. Nathan chose to keep the other
  four: Market Insight (MLex), Securities Lending Times and Moody's Analytics
  under "Over-the-Counter Market Liquidity and Securities Lending", and the
  Money and Banking primer under "Securities Lending as Wholesale Funding".
  Another 27 links could not be tested because their sites refuse automated
  visitors.
- **A Google key in the repository's history.** The raw copies of the old
  pages were committed at first and contained a Google API key, which GitHub
  flagged. The key is Google's own and is sent to every visitor of any Google
  Site; it is not Nathan's and gives no access to anything. The files were
  removed from the repository but remain in its earlier history.

**Ideas raised and not taken up**

- From co-authors' sites: a sentence in the bio naming the journals and press
  outlets where the work has appeared; co-authors' full names in place of
  initials; renaming "Other publications" to "Policy publications".
- Job titles in the bio (Senior Economist, Principal Economist), as on the
  CV.
- Keeping the header fixed only on tablets and monitors, to save space on a
  phone.
