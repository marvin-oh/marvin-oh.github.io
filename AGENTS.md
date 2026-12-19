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

## Color Policy

*   `#000000` (`--text`): All primary content and metadata (prose, headings,
    authors, venues).
*   `#555555` (`--text-muted`): **Chrome only** — `/` separators and footer.
*   `#1772d0` (`--accent`) / `#f09228` (`--accent-hover`): **Clickable links
    only**.

## Typography Policy

*   `32px` title (`h1`), `22px` section headings (`h2`), **`14px` body** with
    Lato's default `normal` (`~1.20`) line-height, and `13px` footer.
