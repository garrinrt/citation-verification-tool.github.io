# Citation Verification Tool

A single-file, browser-based tool for verifying scholarly citations against open academic databases. No server, no build step, no API keys, and no AI — it queries real indexes directly from the browser and reports what they hold.

© 2026 Garrin Tomko | All rights reserved.

---

## What it does

Paste a citation, enter a DOI, look up a journal issue, or confirm a book, and the tool checks it against several open scholarly indexes and shows you the published record — the exact title, journal, authors, year, a working link, and an abstract where available. It is built to help a person **locate and confirm** a cited resource and investigate one they have questions about.

It is explicitly **not** a plagiarism detector, a judgment on anyone's work, or an AI that could invent a source. Every result shown is a real entry in a named database, never model-generated text.

> **Important:** Not finding a resource with this tool does not mean the resource does not exist. It only means the open indexes used here did not locate it.

---

## Getting started

1. Download `citation-verification-tool.html`.
2. Open it in any modern web browser (double-click, or drag it into a browser window).

That's the whole setup. It is one self-contained HTML file; everything — styles, logic, icons — is embedded. It works offline for the interface itself, and reaches the internet only to query the databases when you run a search.

---

## The three search modes

The home screen offers three ways in.

### Title Search
Verify a specific work. You can:
- **Paste a full citation** — the whole reference as written; it is matched via CrossRef's bibliographic search.
- **Enter a DOI** — resolved directly against CrossRef and OpenAlex for an *exact* match (no fuzzy guessing), the article equivalent of an ISBN lookup.
- **Fill specific fields** — title, author, year, journal.

Any author, year, or journal you enter is compared field-by-field against the matched record, so a real paper cited with a wrong detail (right title, wrong year) is flagged. Results also carry a confidence score and a **retraction flag**.

### Journal Search
Enter a journal and volume (issue optional) to pull that issue's table of contents — every indexed article with its page range and a link, sourced from OpenAlex.

### Book Search
Confirm a book or edited volume by title or **ISBN** (ISBN gives an exact match). Useful for verifying the *containing volume* of a cited chapter. Note: this confirms the book, not an individual chapter within it.

---

## How results work

- **Confidence score & bar** — an approximate title-match signal. A red **"Weak match"** flag means a result fell below the confidence bar; treat it as a lead to verify, not a verdict.
- **Field check** — a ✓ / ✕ comparison of the author, year, and journal you entered against the record on file.
- **Retraction flag** — a prominent banner if the record is marked retracted or has a published retraction notice (from CrossRef and OpenAlex metadata).
- **DOAJ** — indicates whether the journal is listed in the Directory of Open Access Journals.
- **Free full text** — a legal open-access copy via Unpaywall when the publisher page is paywalled.
- **Filter results** — each result set has a Boolean filter (`AND` / `OR` / `NOT` uppercase, `"quoted phrases"`, `( )` grouping) to narrow what's shown.
- **See more** — the top matches show first; lower-ranked results are tucked behind a "See more" button and clearly labeled.
- **Google Scholar fallback** — a persistent link to search Scholar, which covers much that these indexes miss (reports, gray literature, many book chapters).

---

## Data sources

All sources are open, public, and require no key.

| Source | Role |
| --- | --- |
| **CrossRef** | Primary lookup; DOI resolution; retraction metadata |
| **OpenAlex** | Primary lookup; journal issue contents; retraction & abstract data |
| **Semantic Scholar** | Fallback search when the primaries find no strong match |
| **Europe PMC** | Fallback search (strong for life-sciences / biomedical) |
| **Google Books** | Book lookup (dedicated mode and article fallback) |
| **Open Library** | Book lookup, including ISBN resolution |
| **Unpaywall** | Finds a free, legal full-text copy for a DOI |
| **DOAJ** | Flags whether a journal is a recognized open-access title |

Fallback sources are queried only when the primary two don't return a strong match, to keep requests minimal.

---

## Limitations

- **Coverage is not comprehensive.** It misses web-only sources, gray literature, many book chapters, and anything not indexed.
- **Matching is probabilistic.** A found record may not be the work actually cited — you confirm the match.
- **Absence is not proof.** A failure to find something is not proof it doesn't exist.
- **Not a retraction authority.** The absence of a retraction flag does not guarantee a work is in good standing.
- **Live data isn't mirrored.** The tool reports what the indexes return at query time; it doesn't cache or guarantee availability.

---

## Technical notes

- **Single file.** One self-contained `.html` document — HTML, CSS, and JavaScript inline. Nothing to install or build.
- **No backend, no keys.** All database calls are made directly from the browser to public, CORS-enabled, keyless endpoints.
- **No AI.** The tool makes deterministic REST calls and does string-similarity matching; it uses no language model and generates no content.
- **Accessibility.** Text/background color pairings are designed to meet WCAG AA contrast; interactive elements are keyboard-operable.
- **Privacy.** There is no analytics, tracking, or data collection. Searches go only to the scholarly databases listed above.

---

## A note on intended use

This tool is an aid to human judgment, not a replacement for it. It is meant to speed up the work of investigating a citation — surfacing the real record so a person can compare it against what was cited and decide for themselves. It should not be used to evaluate a person's work or integrity, and its results should always be confirmed against the linked source before being relied upon.
