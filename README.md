# Design System Components

Static design system components gallery, published with GitHub Pages.

`index.html` is copied from `design-system-components.html`. Its pagination library is included at `lib/paged.polyfill.min.js`. No build step is required.

## How to use

`index.html` is a gallery of print-ready page types on US Letter portrait pages (8.5 × 11 in). To make a new document, copy `index.html`, keep the page types you need, replace the placeholder text, and delete the rest. Text that doesn't fit flows onto the next page automatically. Open the file in Chrome to see it as pages; the left sidebar previews every page. To make a PDF, print from Chrome with margins set to None and background graphics turned on.

### Page types

Each page type is marked with a comment in `index.html`, such as `<!-- ===== QUADRANT ===== -->`. Copy the closest one.

| Page type | Main classes |
|---|---|
| Cover | `section.cover`, `.kicker`, `.t`, `.sub`, `.meta` |
| Contents (page numbers fill in automatically) | `.toc`, `.e`, `a.pn href="#section-id"`, `.tt`, `.ss` |
| Overview with lead, cards and statistic | `.lead`, `.blk.out`, `.stat`, `.big` |
| Section page with text and photo | `.cols.c2`, `h3`, `figure.ph` |
| Team | `.team2`, `figure.ph.circle`, `.nm`, `.rl` |
| Three- and four-column color blocks | `.triad.t3`, `.triad.t4`, fills `f1`–`f5`, `.fn` |
| Chapter divider | `section.divider`, `.n`, `.t` |
| Bubble chart | `.bubbles3`, `.bub.big`, `.bub.small`, `.legend-br` |
| Quadrant | `.quad3` |
| Table and comparison matrix | `table.rt`, `table.mx`, `.dot`, `.dot.o`, `.dot.n` |
| Full-bleed synthesis bands | `section.syn`, `.lab`, `.band`, `.ft` |
| Flow and numbered steps | `.flow`, `.fb`, `.ar`, `.steps3` |
| Quote and bar chart | `.quote`, `svg.bars` |
| Image grid | `.frames`, `figure`, `figcaption` |

Page structure:
- Each new page starts with `<section class="pg">`. A section without `pg` continues on the same page, which is how short sections share a page.
- `<h1 class="ch">Name</h1>` at the start of a chapter sets the running label printed in the left margin.
- Section headings are `<h2><span class="num">1</span>Title</h2>`. Subheads are `h3`.
- The label at the bottom of the left margin is set in `@page` → `@left-bottom` (currently "Design Document").

### Colors

Colors are eight roles at the top of `:root`. Change them there, or use the palette panel at the top right of the page and click "Copy as CSS".

| Role | Variable | Used for | Allowed colors |
|---|---|---|---|
| Background | `--bg` | page background | light colors only |
| Primary | `--primary` | headings, rules, table headers, dark blocks | dark browns only |
| Deep | `--deep` | darkest blocks (`f5`) | darkest colors, deep red |
| Mid | `--mid` | mid blocks (`f4`) | the three pale greens |
| Light | `--light` | light blocks (`f3`) | light neutrals, pale greens |
| Accent | `--accent` | highlight blocks (`f2`), big numbers on dark, quote marks | no dark browns |
| Pale accent | `--accent-light` | lightest blocks (`f1`) | lightest colors |
| Body text | `--ink` | body text | dark colors only |

- The exact hex values allowed for each role are in `ROLE_SWATCHES` near the bottom of `index.html`. Keep colors within those lists; the "+" button in the panel is for one-off exceptions.
- Text on mid blocks switches between dark and white automatically (`--on-mid`).
- Image placeholders are a fixed grey (`--ph`).

### Fonts

Two variables: `--sans` for headings and `--serif` for body text. To use Google Fonts, add the font link in `<head>` and change those two lines.

### Style rules

1. Headings in the sans font, body in the serif at about 10–10.5pt. Nothing below 9pt except captions.
2. Section headings are one line: number, then title. Subheads use the all-caps `h3` style.
3. Boxes are solid fills or full outlines only. Never a colored line on one side of a box, and no pill-shaped tags: put statuses in parentheses after a title, or as an italic note at the bottom of a block (`.fn`).
4. Groups of three or four related blocks are adjoining columns with no gaps (`.triad`).
5. Tables use `.rt`. Quotes use `.quote` (large opening quotation mark), never a vertical bar.
6. Citations are superscript numbers, `<sup class="r">n</sup>`, matching a numbered reference list.
7. Keep everything inside the margins: no overlaps, no blocks split across pages, no near-empty pages.

### Images

There is no images folder. Photos are embedded directly in the document file, so each document is a single file:

```html
<figure class="ph" style="--h:3in"><img src="data:image/jpeg;base64,..." alt="Description"></figure>
<p class="cap">Caption in italics.</p>
```

Resize photos to about 1500 px wide before embedding to keep the file small. Until a photo is ready, keep the grey placeholder: `<figure class="ph" style="--h:3in"><div class="box">PLACEHOLDER · Photo</div></figure>`.

## Update the site

Replace `index.html` with the latest `design-system-components.html` and keep its referenced assets alongside it, then commit and push to `main`. GitHub Pages publishes from the repository root.

## Local preview

Run `python3 -m http.server 8000` from this directory and open http://localhost:8000.
