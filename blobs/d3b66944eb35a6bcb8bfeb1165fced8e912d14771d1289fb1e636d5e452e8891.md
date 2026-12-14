---
name: travel-journal
description: "Use when the person asks for a travel blog, travel journal or trip story layout (print or document): a proven page template to fill, one page or several."
link-label: Travel blog
picture: required
---

# Travel journal

A proven travel-journal layout: a large photo at the top with a handwritten note pinned on it, a kicker and the source on a top line, a display-serif headline with the destination in colour, the route in a side box, a meta line (author · date), a standfirst, then the story in two columns: each day opens with a round stamp drawn in blue pen ("Day 1"), photos sit in the text as tilted prints with a handwritten caption, the author's tips are written in the margin in blue ink, practical boxes have a thin frame. White paper, no fill anywhere, the source and page number in the bottom margin of every page. Fill the template below; do not redesign it.

## When to use
- The person asks for a travel blog, travel journal, trip report or itinerary laid out "like a travel blog", for a print or for a document.
- It works with any print tool or document tool that takes HTML. When the page is to be printed, the print-request skill still applies: the print mode your settings allow, printable area, exact picture URLs, page count.

## The text is never changed
- Put the source text in **as it is**: every heading, paragraph, list, table and photo, in the original order. Never rewrite, summarise, merge, shorten or drop anything, never add a sentence of your own. Fix nothing, not even a typo.
- The template only decides where each piece goes. When the text does not fit the pages asked for, use more pages, or tell the person; never cut the text.
- Leave out only what is not the article: menus, ads, share buttons, comment threads, "related posts", affiliate banners.

## Reading the page: its pictures come with it
- Read the article with the print tool's own page reader (MCP Print: `read_web_page`), **even when you have a web tool of your own**: your own tool returns the text without its pictures; this one gives each picture in its place with its caption, as `[Picture: URL | caption: "…"]`.
- It gives no picture: ask the print tool for the page's pictures (MCP Print: `get_page_images` with the address).
- **The page is never printed without its picture.** The article has none: find one elsewhere, in this order: the page's own pictures (MCP Print: `get_page_images` with its address); a real photo of the subject (MCP Print: `search_images`, e.g. the dish, the place, the person; a photo of the real thing, never a different one passed off as it); only when no real photo exists and making pictures is on, a picture made for the page (`create_image`). Still none: print nothing, and tell the person the page needs a picture you could not find. MCP Print refuses the page without one.
- Keep the page's address: it goes to the print tool as `sourceUrl` (a QR code back to it).

## How to fill it
1. Copy the whole template. Replace every {{SLOT}}; delete an optional block you do not use (hero, note, route, table, info box, photo) instead of leaving it empty. Leave no {{…}} in the result.
   - KICKER: 2 to 4 words, the kind of piece ("Carnet de route", "Travel journal"). DESTINATION: the country or region, as the text names it.
   - SOURCE: the site or publication name. AUTHOR, DATE: as the source gives them; drop one you do not have, with its separator.
   - TITLE: the article title, word for word. Wrap the destination's name in `<em>` (it turns to the accent colour). In `<title>`, the same title without the `<em>`.
   - HERO_URL: the article's main picture, HERO_ALT: what it shows. HERO_NOTE: 2 to 6 words, the picture's own caption if it has one, else the place it shows; delete the note when you do not know.
   - ROUTE_LABEL ("L'itinéraire", "The route") and ROUTE: the stops in order, one line, only when the text lists them; else delete the block.
   - STANDFIRST: the article's own introduction or first paragraph (then it does not repeat in the columns).
   - LANG: the language of the text (en, fr, …), for hyphenation. FOOTER_SOURCE: the source name and its address, one short line, no double quote: it goes in a CSS string in the page margin.
2. **The story, section by section, in the source order:**
   - A heading that is a day or a span of days ("Jour 3", "Days 5-6") becomes a `.day`: DAY_WORD is the word of the text (Jour, Jours, Day, Days), DAY_NUMBER the number or the span ("3", "11-13"); add class `range` to `.stamp` for a span. DAY_TITLE is the rest of the heading, word for word. DAY_PLACES: the places named in that section, separated by " · "; delete the `<small>` when the heading holds none.
   - Any other heading becomes `<h2 class="stage">`, word for word. A sub-heading stays a sub-heading: `<h3 class="stage" style="font-size:12pt">`.
   - Paragraphs stay `<p>`, lists stay `<ul>`/`<ol>`, tables become `<table class="table">`, bold and italics are kept.
   - Every photo of the text becomes a `.print`, where it sits in the text, with its own caption as PHOTO_CAPTION (none: the place it shows, 2 to 6 words). Alternate `--tilt` between -2deg and 2deg.
   - A box, a callout or a "practical info" section of the source becomes an `.info` with its own title and items.
   - NOTE (optional, at most one per day or section): one short sentence copied **exactly** from that section, an advice or a feeling, shown again in the margin in handwriting. It does not replace the sentence in the text.
3. **Margins: read first what the print tool reports** for the chosen printer: its printable area and its default page margin. PAGE_MARGIN is that default page margin, never less than the printable area. When the tool reports none, or nothing prints the page, delete the `margin` declaration from `@page`: the tool's own default margin applies. Never write a margin of your own choosing. The margin lives in `@page`, so every page gets a white gutter all around, the photo included. Never `@page { margin: 0 }` with the margin moved into a padded block: only the first page would get it. Full-bleed only when the person explicitly asks for it.
   **Paper: the template declares none.** The page takes the paper the print tool prints on; never add a `size` to `@page`.
4. **Pictures**: `<img src="URL">` with the URL EXACTLY as the source gave it. The hero takes the width of the text area and is cropped to `--hero-height`; prints are cropped to 48 mm high. No hero picture: delete the hero block.
5. **Colours**: change `--pen` and `--accent` only, never add a background colour: the paper stays white. **Fonts**: keep the three font stacks with their fallbacks (installed fonts only, no web fonts).
6. Never give the page a fixed height, never hide an overflow, never put the footer in the text (it is in the page margin, with the page number): the text flows, and what does not fit goes to the next page, where you can see it.

## A full page
- One page is a **full** page: both columns go down to the bottom of the page, or nearly. Never an empty column, never two half-empty ones (the user, 26/11/2026).
- You write the text yourself: write enough to fill the page, in the same voice; no filler.
- It is someone else's article (never changed): fill with the layout, within the limits below (a taller photo, a larger body text); still too short for two columns: one column across the page rather than an empty column.
- MCP Print measures the page and refuses one that is far from full; only when it truly cannot be filled, send it with askAnyway: true and tell the person why.

## How many pages
As many as the story needs: by default, follow "Several pages". One page only when the person asks for it; only a number of pages the person asked for goes to the print tool as `expectedPages`, never a number of your own.

## When the person asks for one page
Set `--hero-height` to 70-85mm and `--body-size` to 8.5-9.5pt. Drop the hero note and the route box before anything else, then use smaller photos (`.print img { height: 38mm }`). Never go below 8.5pt, never hide what overflows, never cut the text: when it still does not fit, it is not a one-page text, use several pages and say so. Then check the page count the print tool reports.

## Several pages
Keep `--hero-height` at 90-105mm (the photo is on page 1 only) and `--body-size` at 9.5-10pt. The two columns continue from page to page by themselves: add no page breaks and no per-page blocks. A day heading is never left alone at the bottom of a column, photos and boxes never split, the footer and page number come from the margin, on every page. When the person asks for a number of pages, the print tool measures the rendered pages and says when the text is too long or too short for them: change the photo sizes or the hero height, never the text, never the font below 9pt.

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
  --pen: #24479b;       /* PEN ink: handwritten notes, day stamps, photo captions */
  --accent: #b5482f;    /* ACCENT: kicker, places under each day, small labels */
  --hero-height: 95mm;  /* photo height. One page: 70-85mm. Several pages: 90-105mm */
  --body-size: 9.5pt;   /* column text. One page: 8.5-9.5pt. Several pages: 9.5-10pt */
}
/* Page margins live HERE, so every page gets them, not only the first.
   PAGE_MARGIN = the default page margin the print tool reports for the chosen
   printer, never less than its printable area. When the tool reports none,
   delete the whole margin declaration: the tool's own default margin applies.
   No page size here: the page takes the paper the print tool prints on. */
@page { margin: {{PAGE_MARGIN}}; }

/* ---- Fonts: installed fonts only, three voices ------------------------------ */
/* display = titles (a high-contrast serif), text = the story (a clean sans),
   hand = notes written in the margin (a handwriting font, blue ink).        */
:root {
  --display: Didot, 'Bodoni 72', 'Bodoni MT', Georgia, serif;
  --text: 'Avenir Next', Avenir, 'Segoe UI', 'Helvetica Neue', Arial, sans-serif;
  --hand: 'Bradley Hand', 'Segoe Print', 'Ink Free', 'Comic Sans MS', cursive;
}

/* ---- Base: white paper, no width, height or overflow, the text flows ------- */
* { margin: 0; padding: 0; box-sizing: border-box; }
html { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
body { font-family: var(--text); color: #23201c; background: #fff; }

/* ---- Top line: kicker and source --------------------------------------------- */
.top { display: flex; justify-content: space-between; gap: 6mm; font-size: 7pt; letter-spacing: 1.5px; text-transform: uppercase; margin-bottom: 3mm; padding-right: 24mm; } /* the print tool's QR code back to the source sits in the top-right corner of page 1 (22 mm) */
.top b { color: var(--accent); }

/* ---- Hero photo: content width, page 1 only, a handwritten note pinned on it - */
.hero { position: relative; height: var(--hero-height); margin-bottom: 7mm; break-inside: avoid; }
.hero img { display: block; width: 100%; height: 100%; object-fit: cover; }
.hero .note { position: absolute; right: 4mm; bottom: -5mm; transform: rotate(-3deg); background: #fff; border: 0.6pt solid #bbb; padding: 0.8mm 3mm; font-family: var(--hand); font-size: 12pt; color: var(--pen); }

/* ---- Title block -------------------------------------------------------------- */
.titles { display: grid; grid-template-columns: 1fr 52mm; gap: 7mm; align-items: end; margin-bottom: 4mm; break-inside: avoid; }
h1 { font-family: var(--display); font-size: 30pt; line-height: 1; font-weight: normal; letter-spacing: -0.3px; }
h1 em { color: var(--accent); }
.route { font-size: 7.8pt; line-height: 1.5; border-left: 0.8pt solid #23201c; padding-left: 3mm; }
.route b { display: block; font-size: 6.8pt; letter-spacing: 1.5px; text-transform: uppercase; color: var(--accent); margin-bottom: 0.8mm; }
.meta { font-size: 7pt; letter-spacing: 1px; text-transform: uppercase; color: #666; border-top: 0.6pt solid #23201c; border-bottom: 0.6pt solid #23201c; padding: 1.5mm 0; margin-bottom: 4mm; }
.standfirst { font-size: 11pt; line-height: 1.45; margin-bottom: 4mm; }

/* ---- Story: two columns that continue from page to page ---------------------- */
.cols { column-count: 2; column-fill: auto; column-gap: 7mm; font-size: var(--body-size); line-height: 1.55; }
.cols p { margin-bottom: 2.3mm; orphans: 2; widows: 2; }
.cols ul, .cols ol { margin: 0 0 2.3mm 4.5mm; }
.cols li { margin-bottom: 0.8mm; }

/* Day (or stage) heading: a round stamp drawn in pen, never left alone at the
   bottom of a column */
.day { display: flex; align-items: center; gap: 3mm; margin: 3.5mm 0 2.2mm; break-inside: avoid; break-after: avoid; }
.stamp { flex: none; width: 14mm; height: 14mm; border: 1.1pt solid var(--pen); border-radius: 50%; color: var(--pen); display: flex; flex-direction: column; align-items: center; justify-content: center; transform: rotate(-8deg); font-size: 5.3pt; letter-spacing: 1px; text-transform: uppercase; }
.stamp b { font-family: var(--display); font-size: 14pt; font-weight: normal; letter-spacing: 0; line-height: 0.95; }
.stamp.range b { font-size: 10.5pt; }               /* several days: "11-13" */
.day h2 { font-family: var(--display); font-size: 15pt; font-weight: normal; line-height: 1.05; }
.day h2 small { display: block; font-family: var(--text); font-size: 6.6pt; letter-spacing: 1.5px; text-transform: uppercase; color: var(--accent); margin-top: 0.8mm; }
.stage { font-family: var(--display); font-size: 14pt; font-weight: normal; line-height: 1.1; margin: 3.5mm 0 2mm; break-after: avoid; }  /* heading that is not a day */
.stage + p, .day + p { break-before: avoid; }

/* Photo as a print: white margin, thin rule, slight tilt, handwritten caption */
.print { background: #fff; border: 0.6pt solid #bbb; padding: 2mm 2mm 1mm; margin: 3mm 1.5mm 4mm; transform: rotate(var(--tilt, -1.5deg)); break-inside: avoid; }
.print img { display: block; width: 100%; height: 48mm; object-fit: cover; }
.print span { display: block; font-family: var(--hand); font-size: 11pt; color: var(--pen); text-align: center; line-height: 1.3; padding-top: 0.6mm; }

/* Handwritten note: a sentence from the text, written in the margin */
.hand { font-family: var(--hand); font-size: 12pt; line-height: 1.2; color: var(--pen); border-left: 0.8pt solid var(--pen); padding-left: 3.5mm; margin: 1mm 0 3mm; break-inside: avoid; }

/* Practical box: thin frame, no fill */
.info { border: 0.8pt solid #23201c; padding: 2.8mm 3.5mm; margin: 3mm 0; break-inside: avoid; }
.info h3 { font-family: var(--display); font-size: 12pt; font-weight: normal; margin-bottom: 1.5mm; }
.info p, .info li { font-size: 8.4pt; line-height: 1.45; }
.info ul { list-style: none; margin: 0; }
.info li { padding-left: 3.5mm; position: relative; margin-bottom: 1mm; }
.info li::before { content: "·"; position: absolute; left: 0; color: var(--accent); font-weight: bold; }

/* Table from the text: thin rules, no fill */
.table { width: 100%; border-collapse: collapse; font-size: 8pt; margin: 2mm 0 3mm; break-inside: avoid; }
.table th { text-align: left; font-size: 6.6pt; letter-spacing: 1px; text-transform: uppercase; color: var(--accent); border-bottom: 0.8pt solid #23201c; padding: 0.8mm 1mm; }
.table td { padding: 0.9mm 1mm; border-bottom: 0.4pt dotted #999; }

/* ---- Footer: in the page margin, on every page, never in the flow ------------ */
@page {
  @bottom-left { content: "{{FOOTER_SOURCE}}"; font-family: 'Avenir Next', 'Segoe UI', Arial, sans-serif; font-size: 6.5pt; color: #777; vertical-align: middle; }
  @bottom-right { content: counter(page) " / " counter(pages); font-family: 'Avenir Next', 'Segoe UI', Arial, sans-serif; font-size: 6.5pt; color: #777; vertical-align: middle; }
}
</style>
</head>
<body>

<div class="top"><span><b>{{KICKER}}</b> · {{DESTINATION}}</span><span>{{SOURCE}}</span></div>

<!-- HERO: delete this whole block when there is no photo; delete the .note when there is no HERO_NOTE -->
<div class="hero">
  <img src="{{HERO_URL}}" alt="{{HERO_ALT}}">
  <div class="note">{{HERO_NOTE}}</div>
</div>

<div class="titles">
  <h1>{{TITLE}}</h1>
  <!-- ROUTE (optional): the stops in order, one line, from the text; delete the block when there is none -->
  <div class="route"><b>{{ROUTE_LABEL}}</b>{{ROUTE}}</div>
</div>
<div class="meta">{{AUTHOR}} &nbsp;·&nbsp; {{DATE}}</div>
<div class="standfirst">{{STANDFIRST}}</div>

<div class="cols">
<!-- STORY: the text in its original order. Per section of the source:
     a day   -> <div class="day"><div class="stamp">{{DAY_WORD}}<b>{{DAY_NUMBER}}</b></div><h2>{{DAY_TITLE}}<small>{{DAY_PLACES}}</small></h2></div>
     a stage -> <h2 class="stage">{{SECTION_TITLE}}</h2>
     then its paragraphs, lists, tables, photos and boxes, exactly as in the source -->
<div class="day"><div class="stamp">{{DAY_WORD}}<b>{{DAY_NUMBER}}</b></div><h2>{{DAY_TITLE}}<small>{{DAY_PLACES}}</small></h2></div>
<p>{{PARAGRAPH_1}}</p>
<div class="print" style="--tilt:-1.5deg"><img src="{{PHOTO_URL}}" alt="{{PHOTO_ALT}}"><span>{{PHOTO_CAPTION}}</span></div>
<p>{{PARAGRAPH_2}}</p>
<div class="hand">{{NOTE}}</div>
<!-- … as many days, stages, paragraphs and photos as the text has -->
<div class="info"><h3>{{INFO_TITLE}}</h3><ul><li>{{INFO_ITEM}}</li></ul></div>
</div>

</body>
</html>
```
