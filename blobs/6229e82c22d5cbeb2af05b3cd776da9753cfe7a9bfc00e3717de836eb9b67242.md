---
name: recipe-card
description: "Use when the person asks for a recipe layout, a recipe card or a recipe to print (print or document): a proven one-page template to fill, always in the same order."
link-label: Recipe
picture: required
---

# Recipe card

A proven cookbook layout, always in the same order: the dish photo at the top with the recipe number drawn as a ring on its edge, a category line, a large serif title in olive with one word in tomato and the source under it, the facts the source gives in one band (servings, preparation, cooking, level, in this order), the ingredients on the left with dotted leaders to their quantities, the steps on the right numbered in large tomato italics, then the tips and storage notes between two rules. White paper, no fill anywhere, the source and page number in the bottom margin of every page. Fill the template below; do not redesign it.

## When to use
- The person asks for a recipe card, a recipe to print, or a recipe laid out "like a cookbook", for a print or for a document.
- It works with any print tool or document tool that takes HTML. When the page is to be printed, the print-request skill still applies: the print mode your settings allow, printable area, exact picture URLs, page count.

## Finding the recipe on the web
- When you search for a recipe, never pick a result on these sites; take another site from the results:
  - **seriouseats.com**: it refuses automated readers, and Firecrawl does not read it either ("we do not support this site").
  - **marmiton.org**: the person does not want it.
- Use one of them only when the person gives that link themselves; if it cannot be read, say so and offer another site.

## The recipe is never changed on your own; what the person asks, you change
- Put the source recipe in **as it is**: every ingredient with its exact quantity and unit, every step in its order and its exact words, every tip. On your own, never rewrite, summarise, merge, shorten, convert units, scale the servings or drop anything, never add a sentence, an ingredient or a step title of your own. Fix nothing, not even a typo.
- **When the person asks for a change, make it at once, without discussing it.** Cooking is adapting a recipe: "double it", "for 6 people", "half the recipe", "in grams", "without nuts", "butter instead of oil" are always allowed. They never go against this skill: never refuse them, never say you are not allowed, never ask whether you may. Change exactly what was asked; everything else stays as the source wrote it.
  - **Quantities** (double, halve, a number of people): every quantity times the same factor, in its own unit (2 eggs → 4 eggs, ½ cup → 1 cup, 250 g → 500 g), the quantities written in the steps too. Round as a cook would: whole eggs, a pinch stays a pinch; never "1.33 eggs". Quantities without a number ("salt, pepper", "to taste") stay as they are. SERVINGS shows the new number. Cooking times and temperatures stay as the source gives them.
  - **Say it on the card**: one note, in the language of the recipe, that names the change and the source's original: "Quantités doublées (recette d'origine : 4 personnes)", "Halved (the original serves 8)", "Converted to grams". The card never passes a change for the source's recipe.
- Never invent a fact: a time, a number of servings or a level the source does not give is left out (see the facts band below), never written "not given". Never compute one (no total time added up from the steps).
- The template only decides where each piece goes. When the recipe does not fit one page, see "One page"; never cut it.
- Leave out only what is not the recipe: menus, ads, share buttons, comments, ratings, "related recipes", the blogger's life story before the recipe when the source clearly separates it, and the recipe's introduction (beside the title, it pushed the whole recipe down the page).

## Reading the page: its pictures come with it
- Read the recipe page with the print tool's own page reader (MCP Print: `read_web_page`), **even when you have a web tool of your own**: your own tool returns the text without its pictures; this one gives each picture in its place with its caption, as `[Picture: URL | caption: "…"]`.
- It gives no picture: ask the print tool for the page's pictures (MCP Print: `get_page_images` with the address).
- **The page is never printed without its picture.** The recipe page has none: find one elsewhere, in this order: the page's own pictures (MCP Print: `get_page_images` with its address); a real photo of the subject (MCP Print: `search_images`, e.g. the dish, the place, the person; a photo of the real thing, never a different one passed off as it); only when no real photo exists and making pictures is on, a picture made for the page (`create_image`). Still none: print nothing, and tell the person the page needs a picture you could not find. MCP Print refuses the page without one.
- Keep the page's address: it goes to the print tool as `sourceUrl` (a QR code back to it).

## How to fill it
1. Copy the whole template. Replace every {{SLOT}}; delete an optional block you do not use (hero, number ring, facts, ingredient groups, notes) instead of leaving it empty. Leave no {{…}} in the result.
   - TITLE: the recipe name, word for word. Wrap one word in `<em>` (it turns tomato): the cooking method or the key ingredient. In `<title>`, the same title without the `<em>`.
   - CATEGORY: the course and the tags the source gives (Plat, Dessert, Végétarien…), separated by " · "; delete the line when it gives none.
   - No introduction: the card has none (beside the title, it pushed the whole recipe down), and it goes nowhere else, not in the notes either.
   - SOURCE and AUTHOR: as the source gives them; drop one you do not have, with its separator.
   - NUMBER_WORD ("Recette", "Recipe") and RECIPE_NUMBER: only when the person or the source numbers the recipe; else delete the ring.
   - LANG: the language of the recipe (en, fr, …), for hyphenation.
   - `--ing-col`: 56mm by default. When the ingredient lines are long (cups and grams together, names over about 30 characters, as in most American recipes), set it to 70mm so each line keeps its dotted leader. FOOTER_SOURCE: the source name and its address, or the cookbook name, one short line, no double quote: it goes in a CSS string in the page margin.
2. **The facts: only those the source gives, always in this order**, in the language of the recipe: SERVINGS (number of people or the yield, "12 cookies"), PREP_TIME, COOK_TIME, LEVEL, each with its label (personnes, préparation, cuisson, niveau). Copy each value as the source writes it. A fact the source does not give: leave its whole cell out, never "not given" or "non précisé"; the other cells share the band. None at all: delete the band. Resting, chilling or marinating time is not cooking time: when the source gives one, put it in the step where it happens, as written.
3. **Ingredients**, in the source order: one `<p>` per ingredient, the name first, the quantity with its unit in `<q>` (moved to the right with a dotted leader). An ingredient without a quantity ("Sel, poivre", "to taste"): `<p class="plain">`, the words as written. When the source groups them ("Pour la pâte", "For the sauce"), one `<h3>` per group, word for word; no groups: no `<h3>`.
4. **Steps**, in the source order: one `<p>` per step of the source, its exact words. Never type the number: the template draws it from the order. When the source titles its steps, put the title first in `<b>`; never add a title of your own. When the source groups its steps, one `<h3>` per group.
5. **Notes**: the source's tips, storage, variants or serving notes, one `<div>` each, its own title (Astuce, Conservation, Variante…) in `<b>`; delete the block when there are none. **Where they go**: below the two columns, across the page, when the steps are the longer column; at the end of the steps section (move the whole `.notes` block inside `<section class="steps">`, after the last step) when the ingredients are the longer column, so they fill the free space under the steps instead of pushing onto a new page.
6. **Margins: read first what the print tool reports** for the chosen printer: its printable area and its default page margin. PAGE_MARGIN is that default page margin, never less than the printable area. When the tool reports none, or nothing prints the page, delete the `margin` declaration from `@page`: the tool's own default margin applies. Never write a margin of your own choosing. The margin lives in `@page`, so every page gets a white gutter all around, the photo included. Never `@page { margin: 0 }` with the margin moved into a padded block: only the first page would get it. Full-bleed only when the person explicitly asks for it.
   **Paper: the template declares none.** The page takes the paper the print tool prints on; never add a `size` to `@page`.
7. **Picture**: `<img src="URL">` with the URL EXACTLY as the source gave it: the photo of the finished dish. On a web page, it is the page's main picture (its `og:image`, or the `image` of its recipe data); when the tool you read the page with returns only the text, read the page source to get that address before deciding there is no picture. It takes the width of the text area and is cropped to `--hero-height`. No picture: delete the hero block and use the inline ring above the title (or nothing).
8. **Colours**: change `--olive` and `--tomato` only, never add a background colour: the paper stays white. **Fonts**: keep the two font stacks with their fallbacks (installed fonts only, no web fonts).
9. Never give the page a fixed height, never hide an overflow, never put the footer in the text (it is in the page margin, with the page number): the text flows, and what does not fit goes to the next page, where you can see it.

## One page
A recipe card aims at one page, and runs onto two when the recipe needs it (see "Two pages"): that aim is the template's, not the person's, so never pass it to the print tool as `expectedPages` (only a number of pages the person asked for goes there). Set `--hero-height` to 70-90mm and `--body-size` to 8.5-9.5pt. When it does not fit, first check where the notes are (see step 5), then in this order: lower `--hero-height` to 60mm, then `--body-size` to 8.5pt, then narrow the ingredient column to 50mm (`.body { grid-template-columns: 50mm 1fr; }`), checking the page count the print tool reports after each change. Never go below 8.5pt, never hide what overflows, never cut the recipe.

## Two pages
When the recipe still does not fit one page after these three changes, it is a two-page recipe: **undo all three changes** (back to the template values, a squeezed page is useless when it runs onto a second one anyway) and let it run onto a second page. Nothing else to do: the ingredients and the steps each continue at the top of their own column on page 2, the step numbers carry on (10, 11…), a group heading never stays alone at the bottom of page 1, an ingredient line or a step never splits, and the notes come last. The footer and page number come from the margin on both pages. Tell the person it is two pages and why (a long ingredient list, or a long method).

## Several recipes
One recipe per card: lay out each recipe as its own document from the same template, never two recipes on one page. When the person wants them in one file, repeat everything from the hero to the notes for each recipe and start each one on a new page with `<div style="break-before: page"></div>`, and number them with RECIPE_NUMBER.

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
  --olive: #4f5d2f;     /* OLIVE: title, section labels, rules */
  --tomato: #d2482e;    /* TOMATO: step numbers, key figures, recipe number */
  --hero-height: 84mm;  /* photo height. One page: 70-90mm */
  --body-size: 9.4pt;   /* step text. One page: 8.5-9.5pt */
  --ing-col: 56mm;      /* ingredient column. Long ingredient lines (cups and grams, long names): 70mm */
}
/* Page margins live HERE, so every page gets them, not only the first.
   PAGE_MARGIN = the default page margin the print tool reports for the chosen
   printer, never less than its printable area. When the tool reports none,
   delete the whole margin declaration: the tool's own default margin applies.
   No page size here: the page takes the paper the print tool prints on. */
@page { margin: {{PAGE_MARGIN}}; }

/* ---- Fonts: installed fonts only, two voices ------------------------------- */
/* serif = a warm book serif for the title and the steps,
   sans  = a clean sans for quantities, labels and figures.              */
:root {
  --serif: 'Iowan Old Style', 'Palatino Linotype', Palatino, 'Book Antiqua', Georgia, serif;
  --sans: 'Avenir Next', Avenir, 'Segoe UI', 'Helvetica Neue', Arial, sans-serif;
}

/* ---- Base: white paper, no width, height or overflow, the text flows ------- */
* { margin: 0; padding: 0; box-sizing: border-box; }
html { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
body { font-family: var(--serif); color: #2b2a24; background: #fff; }

/* ---- Hero photo, with the recipe number drawn as a ring on its edge -------- */
.hero { position: relative; height: var(--hero-height); margin-bottom: 9mm; break-inside: avoid; }
.hero img { display: block; width: 100%; height: 100%; object-fit: cover; }
.no { position: absolute; left: 5mm; bottom: -7mm; width: 17mm; height: 17mm; border-radius: 50%; background: #fff; border: 1.2pt solid var(--tomato); color: var(--tomato);
  display: flex; flex-direction: column; align-items: center; justify-content: center; font-family: var(--sans); font-size: 5.3pt; letter-spacing: 1px; text-transform: uppercase; }
.no b { font-family: var(--serif); font-size: 16pt; letter-spacing: 0; line-height: 1; font-weight: 600; }
.no.inline { position: static; margin-bottom: 3mm; }   /* no photo: the ring sits above the title */

/* ---- Title block -------------------------------------------------------------- */
.head { margin-bottom: 5mm; break-inside: avoid; }
.cat { font-family: var(--sans); font-size: 7pt; font-weight: 600; letter-spacing: 1.5px; text-transform: uppercase; color: var(--olive); margin-bottom: 1.5mm; }
h1 { font-size: 26pt; line-height: 1.04; font-weight: normal; letter-spacing: -0.4px; color: var(--olive); }
h1 em { font-style: italic; color: var(--tomato); }
.source { font-family: var(--sans); font-size: 6.8pt; letter-spacing: 1px; text-transform: uppercase; color: #777; margin-top: 2mm; font-style: normal; }

/* ---- The facts the source gives, in this order: servings, prep, cooking, level; none given: no band */
.facts { display: flex; border-top: 1.2pt solid var(--olive); border-bottom: 0.5pt solid var(--olive); margin-bottom: 6mm; break-inside: avoid; }
.facts div { flex: 1; padding: 2.2mm 0; display: flex; align-items: baseline; gap: 2mm; }
.facts b { font-family: var(--serif); font-size: 15pt; font-weight: 600; color: var(--tomato); }
.facts span { font-family: var(--sans); font-size: 6.8pt; text-transform: uppercase; letter-spacing: 1px; color: var(--olive); }

/* ---- Body: ingredients on the left, steps on the right ----------------------- */
.body { display: grid; grid-template-columns: var(--ing-col) 1fr; gap: 9mm; align-items: start; }
h2 { font-family: var(--sans); font-size: 7.5pt; font-weight: 600; letter-spacing: 2px; text-transform: uppercase; color: var(--olive); margin-bottom: 2.5mm; }

/* Ingredients: name on the left, quantity on the right, dotted leader between */
.ing h3 { font-style: italic; font-weight: normal; font-size: 10.5pt; color: var(--tomato); margin: 3mm 0 1mm; break-after: avoid; }
.ing h3:first-of-type { margin-top: 0; }
.ing p { display: flex; align-items: baseline; gap: 1.5mm; padding: 0.7mm 0; font-size: 9pt; line-height: 1.3; break-inside: avoid; }
.ing p::after { content: ""; order: 1; flex: 1 1 4mm; min-width: 4mm; border-bottom: 0.6pt dotted #b9b29c; transform: translateY(-1mm); }
/* the quantity keeps its line when it can, and wraps on the right when it is long */
.ing p q { order: 2; quotes: none; flex: 0 1 auto; max-width: 48%; text-align: right; font-family: var(--sans); font-size: 7.6pt; font-weight: 600; color: var(--olive); }
.ing p.plain::after { display: none; }   /* ingredient without a quantity */

/* Steps: numbered in large italic, numbers come from the order, never typed */
.steps { counter-reset: s; font-size: var(--body-size); line-height: 1.5; }
.steps h3 { font-style: italic; font-weight: normal; font-size: 10.5pt; color: var(--tomato); margin: 2mm 0 1.5mm; break-after: avoid; }
.steps p { counter-increment: s; position: relative; padding-left: 10mm; margin-bottom: 2.6mm; break-inside: avoid; }
.steps p::before { content: counter(s); position: absolute; left: 0; top: -1.6mm; font-size: 19pt; font-style: italic; color: var(--tomato); line-height: 1; }
.steps p b { font-family: var(--sans); font-size: 7pt; font-weight: 600; letter-spacing: 1px; text-transform: uppercase; color: var(--olive); margin-right: 1mm; }

/* Notes after the steps (tip, storage, variant): between two rules, no fill */
.notes { display: grid; grid-template-columns: repeat(auto-fit, minmax(50mm, 1fr)); gap: 6mm; border-top: 1.2pt solid var(--olive); border-bottom: 0.5pt solid var(--olive); padding: 3mm 0; margin-top: 5mm; break-inside: avoid; }
.notes div { font-size: 8.8pt; line-height: 1.45; }
.notes b { display: block; font-style: italic; font-weight: normal; font-size: 12pt; color: var(--tomato); margin-bottom: 0.5mm; }
/* Notes placed under the steps (when the ingredient column is the longer one):
   one note per row, in the free space below the last step */
.steps .notes { grid-template-columns: 1fr; gap: 3mm; margin-top: 4mm; }

/* ---- Footer: in the page margin, on every page, never in the flow ------------ */
@page {
  @bottom-left { content: "{{FOOTER_SOURCE}}"; font-family: 'Avenir Next', 'Segoe UI', Arial, sans-serif; font-size: 6.5pt; color: #4f5d2f; vertical-align: middle; }
  @bottom-right { content: counter(page) " / " counter(pages); font-family: 'Avenir Next', 'Segoe UI', Arial, sans-serif; font-size: 6.5pt; color: #4f5d2f; vertical-align: middle; }
}
</style>
</head>
<body>

<!-- HERO: delete this whole block when there is no photo (then use <div class="no inline">…</div> above the title block); delete the .no ring when there is no RECIPE_NUMBER -->
<div class="hero">
  <img src="{{HERO_URL}}" alt="{{HERO_ALT}}">
  <div class="no">{{NUMBER_WORD}}<b>{{RECIPE_NUMBER}}</b></div>
</div>

<div class="head">
  <div class="cat">{{CATEGORY}}</div>
  <h1>{{TITLE}}</h1>
  <p class="source">{{SOURCE}} · {{AUTHOR}}</p>
</div>

<!-- FACTS: only the facts the source gives, in this order; the cell of one it does not give is left out (never "not given"); none at all: delete the band -->
<div class="facts">
  <div><b>{{SERVINGS}}</b><span>{{SERVINGS_LABEL}}</span></div>
  <div><b>{{PREP_TIME}}</b><span>{{PREP_LABEL}}</span></div>
  <div><b>{{COOK_TIME}}</b><span>{{COOK_LABEL}}</span></div>
  <div><b>{{LEVEL}}</b><span>{{LEVEL_LABEL}}</span></div>
</div>

<div class="body">
  <section class="ing">
    <h2>{{INGREDIENTS_LABEL}}</h2>
    <!-- One <h3> per group when the source has groups ("Pour la sauce"); none otherwise.
         One <p> per ingredient: the name, then the quantity in <q>. No quantity: <p class="plain">. -->
    <h3>{{GROUP}}</h3>
    <p>{{INGREDIENT}}<q>{{QUANTITY}}</q></p>
  </section>
  <section class="steps">
    <h2>{{STEPS_LABEL}}</h2>
    <!-- One <p> per step of the source, in order; the number is drawn by the template.
         When the source gives a step title, put it first in <b>. Groups of steps: <h3>. -->
    <p>{{STEP}}</p>
  </section>
</div>

<!-- NOTES (optional): the tips, storage, variants or serving notes of the source, one <div> each; delete the block when there are none -->
<div class="notes">
  <div><b>{{NOTE_TITLE}}</b>{{NOTE}}</div>
</div>

</body>
</html>
```
