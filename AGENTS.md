# Agent Guide for `marvin-oh.github.io`

This repository powers Seungwon Oh's academic website,
[marvin-oh.github.io](https://marvin-oh.github.io/): a single static page
(`index.html` + `stylesheet.css`). It is based on
[Jon Barron's template](https://github.com/jonbarron/jonbarron.github.io).

## Core Principles

1.  **Keep it simple and readable**: Plain, human-readable HTML, CSS, and
    minimal vanilla JS — no build bundlers, CSS frameworks, or giant inlined
    base64 blobs in `stylesheet.css`.
2.  **Single source of truth (`stylesheet.css`)**: `stylesheet.css` defines all
    `@font-face` rules (`Lato` + `Source Code Pro`, `font-display: block`),
    shared CSS custom properties (`:root` colors & font stacks), and antialiased
    font rendering.
3.  **Publications follow Google Scholar**: Each paper is an
    `<article class="paper">` in `index.html`, newest first. Do not
    highlight papers (no `highlighted` class). Seungwon Oh's name is
    `<strong>`; co-authors are `<span class="author">` (or links). Thumbnails
    live in `images/papers/` (any aspect ratio, ~480px wide, shown at 160px
    width; set `width`/`height` to the file's pixel size); papers without one
    use a `<div class="venue-badge">`.

## Curriculum Vitae

*   `data/cv.html` + `data/cv.css` are the CV source. The layout follows "PhD resume
    sample 2" of the
    [MIT CAPD sample resumes](https://capd.mit.edu/resources/sample-resumes/):
    centered bold name over centered contact lines, bold uppercase section
    headings on a full-width rule, bold organization with the date on the
    right, italic title below it, full-width bullets; 10pt Times, A4.
    Research Projects has one entry per line of work: bold title with the
    period on the right, then italic topics with the institution on the right.
*   `data/CV.pdf` (linked from the homepage) is printed from `data/cv.html`.
    Regenerate it after every edit, from the repository root:

    ```powershell
    & "C:\Program Files (x86)\Microsoft\Edge\Application\msedge.exe" --headless --no-pdf-header-footer --print-to-pdf="$PWD\data\CV.pdf" "$PWD\data\cv.html"
    ```

    (Any recent Chromium works. The CV is two A4 pages with no footer or page
    numbers, as in the sample; a section marked `cv-keep` moves to the next
    page as a whole. Check the page breaks after adding
    content.)
*   The CV's publication list mirrors `index.html`: update both together.

## Color Policy

*   `#000000` (`--text`): All primary content and metadata (prose, headings,
    authors, venues).
*   `#555555` (`--text-muted`): **Chrome only** — `/` separators and footer.
*   `#1772d0` (`--accent`) / `#f09228` (`--accent-hover`): **Clickable links
    only**.

## Typography Policy

*   `32px` title (`h1`), `22px` section headings (`h2`), **`14px` body** with
    Lato's default `normal` (`~1.20`) line-height, and `13px` footer.
