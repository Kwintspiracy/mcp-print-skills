---
name: magazine-page
description: Lays out an article or a document as a magazine page (large photo with a kicker, serif headline, standfirst, two justified columns with a drop cap, pull quote, source and page number in the margin). Use it whenever the person asks for a magazine style, a magazine layout, "like a magazine page", "format magazine", for a print or for a document.
link-label: Magazine
picture: required
---

# Magazine page

A proven magazine layout: a large photo at the top with a red kicker and a caption over it, a meta line (source · date · author), a serif headline, an italic standfirst, the article in two justified columns with a drop cap, a pull quote between two rules, spaced capital subheads, the source and page number in the bottom margin of every page. Fill the template below; do not redesign it.

## When to use
- The person asks for a magazine style, a magazine layout, "like a magazine page", for a print or for a document.
- It works with any print tool or document tool that takes HTML. When the page is to be printed, the print-request skill still applies: preview, printable area, exact picture URLs, page count.

## The article is never changed
- Put the article in **as it is**: every paragraph in its order and its exact words, its own subheads, lists, quotes and tables. Never rewrite, summarise, merge, shorten, translate, reorder or drop anything, never add a sentence of your own. Fix nothing.
- **Its pictures too**: every picture of the article stays in the layout, with or without a caption: the first one at the top (the hero), each other one in its place in the text (see "Pictures in the article"). Each caption word for word, its photo credit included; a picture without a caption gets none.
- **Only the article**: leave out what the site adds around it or inside it, even with a picture: ads, its own promotions (related stories, videos, podcasts, newsletters, subscriptions, its app), share buttons, "read more" links. A picture that links to another page, or that comes with the site's name and another story's title, is one of these, never a picture of the article.
- Only an explicit request of the person changes this ("summarise it", "shorten it", "in English", "without the pictures"): do exactly what they ask, nothing more.
- What the layout adds is never content: the KICKER (a 2 to 4 word label), the PULLQUOTE (a sentence of the text, quoted exactly) and the figures band (numbers from the text). Never a standfirst, a subhead or a caption of your own.

## Reading the article: its pictures come with it
- A web article: read it with the print tool's own page reader (MCP Print: `read_web_page`), **even when you have a web tool of your own**. Your own tool returns the text without its pictures; this one gives each picture in its place with its caption, as `[Picture: URL | caption: "…"]`. The first one is the hero.
- It gives no picture: ask the print tool for the page's pictures (MCP Print: `get_page_images` with the address) and take the main one as the hero.
- **The page is never printed without its picture.** The article has none: find one elsewhere, in this order: the page's own pictures (MCP Print: `get_page_images` with its address); a real photo of the subject (MCP Print: `search_images`, e.g. the dish, the place, the person; a photo of the real thing, never a different one passed off as it); only when no real photo exists and making pictures is on, a picture made for the page (`create_image`). Still none: print nothing, and tell the person the page needs a picture you could not find. MCP Print refuses the page without one.
- Keep the article's address: it goes to the print tool as `sourceUrl` (step 6).

## How to fill it
1. Copy the whole template. Replace every {{SLOT}}; delete an optional block you do not use (figures band, pull quote, hero) instead of leaving it empty. Leave no {{…}} in the result.
   - KICKER: 2 to 4 words, the topic. HERO_URL: the article's main picture (its first one), HERO_ALT: what it shows, HERO_CAPTION: that picture's own caption, word for word; none: delete the caption `<div>`.
   - SOURCE, DATE, AUTHOR: as the source gives them; drop one you do not have, with its separator.
   - TITLE: word for word. STANDFIRST: the article's own standfirst or lead, word for word; none: delete the block. The paragraphs: all of them, word for word. SUBHEAD: the article's own subheads, word for word, where it has them; never one of yours. PULLQUOTE (a sentence from the text, quoted exactly), FIGURE and FIGURE_LABEL (numbers from the text, never invented), FOOTER_SOURCE (the source name and its address, one short line, no double quote: it goes in a CSS string in the page margin).
   - LANG: the language of the text (en, fr, …), for hyphenation.
2. **Margins: read first what the print tool reports** for the chosen printer: its printable area and its default page margin. PAGE_MARGIN is that default page margin, never less than the printable area. When the tool reports none, or nothing prints the page, delete the `margin` declaration from `@page`: the tool's own default margin applies. Never write a margin of your own choosing. The margin lives in `@page`, so every page gets a white gutter all around, the photo and its kicker included. Never `@page { margin: 0 }` with the margin moved into a padded block: only the first page would get it. Full-bleed only when the person explicitly asks for it.
   **Paper: the template declares none.** The page takes the paper the print tool prints on; never add a `size` to `@page`.
3. **Picture**: `<img src="URL">` with the URL EXACTLY as the source gave it. It takes the width of the text area and is cropped to `--hero-height`. There is always one (see "Reading the article"): a picture found elsewhere goes in the hero too, without a caption of your own.
   **Pictures in the article**: every other picture of the article, in the place the article puts it, as a `<figure class="fig">` in the columns: its `<img src="URL" alt="…">` (the URL EXACTLY as given), then its caption word for word in `<figcaption>` (no caption: no `<figcaption>`). It takes the width of a column. Never move the pictures to the end, group them, or leave one out to save room.
4. **Accent colour**: change `--accent` only. **Fonts**: keep Georgia and Arial with their fallbacks (installed fonts only, no web fonts).
5. Never give the page a fixed height, never hide an overflow, never put the footer in the text (it is in the page margin, with the page number): the text flows, and what does not fit goes to the next page, where you can see it.
6. **QR code to the source**: when the article comes from a web page, give its address to the print tool as `sourceUrl`: a QR code back to it is printed in the top-right corner of page 1 (over the photo). One article: that is its only QR code, never a `data-qr` place in the text. Only for several articles from several pages: one `<div class="qr" data-qr="URL"></div>` at the start of each article's text instead. Never draw a QR code yourself; the person can turn them off.

## A full page
- One page is a **full** page: both columns go down to the bottom of the page, or nearly. Never an empty column, never two half-empty ones (the user, 26/11/2026).
- You write the text yourself (an article on a subject): write enough to fill the page, in the same voice; no padding with filler.
- It is someone else's article (never changed): fill with the layout, within the limits below: a taller photo (`--hero-height`), a larger body text (`--body-size`), the figures band, the pull quote.
- Someone else's article still too short for two columns: set it in one column across the page rather than leave a column empty.
- MCP Print measures the page and refuses one that is far from full; only when it truly cannot be filled, send it with askAnyway: true and tell the person why.

## How many pages
As many as the article needs: by default, follow "Several pages" and keep the whole article. Fewer pages only when the person asks for a number of pages ("on one page", "2 pages max"); only that number goes to the print tool as `expectedPages`, never a number of your own.

## When the person asks for one page
Set `--hero-height` to 70-90mm and `--body-size` to 8.5-9.5pt, and drop the figures band. Never go below 8.5pt, never hide what overflows. When the article still does not fit, do not cut it on your own: keep it whole, its pictures included, tell the person how many pages it takes and ask whether to shorten it. Only when they ask for it ("summarise it", "shorten it"): summarise, merge or drop whole paragraphs, keep the ending, and keep the pictures unless they say otherwise. Then check the page count the print tool reports: 1.

## Several pages (the default)
Keep `--hero-height` at 100-110mm (the photo is on page 1 only) and `--body-size` at 9.5-10pt. The two columns continue from page to page by themselves: add no page breaks and no per-page blocks. The article's own subheads where it has them, at most one pull quote per page, the footer and page number come from the margin, on every page. When the person asks for a number of pages, the print tool measures the rendered pages and says when the text is too long or too short for them: change the layout (photo height, text size, never below 9pt), never the text; when that is not enough, tell the person and ask.

## Template
```html
<!DOCTYPE html>
<html lang="{{LANG}}">
<head>
<meta charset="utf-8">
<title>{{TITLE}}</title>
<style>
/* ---- Settings: the only values to change ---------------------------------- */
:root {
  --accent: #c8102e;    /* ACCENT colour: kicker, meta line, drop cap, pull-quote rules, figures */
  --hero-height: 108mm; /* photo height. One page: 70-90mm. Several pages: 100-110mm */
  --body-size: 9.5pt;   /* column text. One page: 8.5-9.5pt. Several pages: 9.5-10pt */
}
/* Page margins live HERE, so every page gets them, not only the first: a white
   gutter around every page, the photo included.
   PAGE_MARGIN = the default page margin the print tool reports for the chosen
   printer, never less than its printable area. When the tool reports none,
   delete the whole margin declaration: the tool's own default margin applies.
   No page size here: the page takes the paper the print tool prints on. */
@page { margin: {{PAGE_MARGIN}}; }

/* ---- Base: no width, height or overflow on the page, the text flows --------- */
* { margin: 0; padding: 0; box-sizing: border-box; }
html { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
body { font-family: Georgia, 'Times New Roman', serif; color: #1a1a1a; }

/* ---- Hero photo: content width, top of page 1 only ----------------------------- */
.hero { position: relative; height: var(--hero-height); margin-bottom: 5mm; break-inside: avoid; }
.hero img { display: block; width: 100%; height: 100%; object-fit: cover; }
.kicker { position: absolute; top: 0; left: 0; background: var(--accent); color: #fff; font-family: Arial, Helvetica, sans-serif; font-size: 9pt; font-weight: bold; letter-spacing: 3px; text-transform: uppercase; padding: 3mm 5mm; }
.kicker.inline { position: static; display: inline-block; margin-bottom: 3mm; } /* no photo: the kicker sits above the meta line */
.caption { position: absolute; bottom: 0; left: 0; right: 0; background: rgba(0, 0, 0, 0.55); color: #fff; font-family: Arial, Helvetica, sans-serif; font-size: 7pt; line-height: 1.35; padding: 2mm 5mm; }

/* ---- Heading block ------------------------------------------------------------- */
.meta { font-family: Arial, Helvetica, sans-serif; font-size: 7.5pt; color: var(--accent); text-transform: uppercase; letter-spacing: 1.5px; border-bottom: 0.7pt solid var(--accent); padding-bottom: 2.5mm; margin-bottom: 3.5mm; }
.meta .author { color: #555; }
h1 { font-size: 25pt; line-height: 1.05; font-weight: normal; letter-spacing: -0.5px; margin-bottom: 2.5mm; }
.standfirst { font-size: 10.5pt; line-height: 1.4; color: #444; font-style: italic; margin-bottom: 4mm; }

/* ---- Figures band (optional): 2 to 4 key numbers ------------------------------- */
.figures { display: flex; border-top: 0.7pt solid var(--accent); border-bottom: 0.7pt solid var(--accent); margin-bottom: 4mm; break-inside: avoid; }
.figures div { flex: 1; padding: 2mm 3mm; }
.figures div + div { border-left: 0.5pt solid #ccc; }
.figures b { display: block; font-size: 18pt; font-weight: normal; line-height: 1.1; color: var(--accent); }
.figures span { display: block; font-family: Arial, Helvetica, sans-serif; font-size: 7pt; line-height: 1.3; text-transform: uppercase; letter-spacing: 1px; color: #555; }

/* ---- Article: two justified columns that continue from page to page ------------ */
.cols { column-count: 2; column-fill: auto; column-gap: 7mm; column-rule: 0.5pt solid #d0d0d0; font-size: var(--body-size); line-height: 1.45; text-align: justify; hyphens: auto; padding-right: 0.5mm; } /* 0.5 mm: the last letter of a justified line no longer clipped at the right edge (user decision, 13/11) */
.cols p { margin-bottom: 2.5mm; orphans: 2; widows: 2; }
.cols p.first::first-letter { font-size: 26pt; float: left; line-height: 0.85; padding-right: 1.5mm; font-weight: bold; color: var(--accent); }
.pull { border-top: 1.5pt solid var(--accent); border-bottom: 1.5pt solid var(--accent); padding: 2.5mm 0; margin: 2mm 0 3mm; font-size: 10pt; line-height: 1.35; font-style: italic; color: var(--accent); text-align: left; break-inside: avoid; }
.subhead { font-family: Arial, Helvetica, sans-serif; font-size: 9.5pt; font-weight: bold; text-transform: uppercase; letter-spacing: 1px; margin: 1mm 0 1.5mm; color: #111; text-align: left; break-inside: avoid; break-after: avoid; }
.subhead + p { break-before: avoid; }
.qr { float: right; width: 18mm; height: 18mm; margin: 0 0 2mm 3mm; } /* data-qr place: the print tool draws the QR code in it */

/* ---- Pictures in the article: in the columns, where the article puts them, with their caption ---- */
.cols figure.fig { margin: 1mm 0 3mm; break-inside: avoid; text-align: left; }
.fig img { display: block; width: 100%; height: auto; max-height: 80mm; object-fit: contain; } /* a tall picture keeps its shape, at most 80 mm high */
.fig figcaption { font-family: Arial, Helvetica, sans-serif; font-size: 7pt; line-height: 1.35; color: #555; margin-top: 1.2mm; }

/* ---- Footer: in the page margin, on every page, never in the flow --------------- */
/* Margin boxes sit INSIDE the margin the printer reports: they take no room in the
   text area, so the footer can never push a line, or a page, of its own. */
@page {
  @bottom-left { content: "{{FOOTER_SOURCE}}"; font-family: Arial, Helvetica, sans-serif; font-size: 6.5pt; color: #777; vertical-align: middle; }
  @bottom-right { content: "Page " counter(page) " / " counter(pages); font-family: Arial, Helvetica, sans-serif; font-size: 6.5pt; color: #777; vertical-align: middle; }
}
</style>
</head>
<body>

<!-- HERO: delete this whole block when there is no photo (then use <div class="kicker inline">{{KICKER}}</div> above the meta line) -->
<div class="hero">
  <img src="{{HERO_URL}}" alt="{{HERO_ALT}}">
  <div class="kicker">{{KICKER}}</div>
  <div class="caption">{{HERO_CAPTION}}</div> <!-- the picture's own caption, word for word; delete when it has none -->
</div>

<div class="meta">{{SOURCE}} &nbsp;·&nbsp; {{DATE}} &nbsp;·&nbsp; <span class="author">{{AUTHOR}}</span></div>
<h1>{{TITLE}}</h1>
<div class="standfirst">{{STANDFIRST}}</div> <!-- the article's own standfirst or lead, word for word; delete when it has none -->

<!-- FIGURES (optional): 2 to 4 numbers taken from the text; delete the block when there are none -->
<div class="figures">
  <div><b>{{FIGURE_1}}</b><span>{{FIGURE_1_LABEL}}</span></div>
  <div><b>{{FIGURE_2}}</b><span>{{FIGURE_2_LABEL}}</span></div>
  <div><b>{{FIGURE_3}}</b><span>{{FIGURE_3_LABEL}}</span></div>
</div>

<div class="cols">
<!-- ARTICLE: the first paragraph carries class="first" (red drop cap); then the article's paragraphs, subheads and pictures, in its order, and at most one pull quote per page -->
<p class="first">{{PARAGRAPH_1}}</p>
<p>{{PARAGRAPH_2}}</p>
<!-- A PICTURE OF THE ARTICLE, where the article puts it; no <figcaption> when it has no caption -->
<figure class="fig"><img src="{{PICTURE_URL}}" alt="{{PICTURE_ALT}}"><figcaption>{{PICTURE_CAPTION}}</figcaption></figure>
<div class="subhead">{{SUBHEAD_1}}</div>
<p>{{PARAGRAPH_3}}</p>
<div class="pull">{{PULLQUOTE}}</div>
<div class="subhead">{{SUBHEAD_2}}</div>
<p>{{PARAGRAPH_4}}</p>
<!-- … every paragraph, subhead and picture of the article, in its order -->
</div>

</body>
</html>
```
