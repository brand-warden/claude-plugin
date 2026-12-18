---
name: documents-and-one-pagers
description: Use when the user asks for a page or document for their company, even without the word "brand" - a one-pager, fact sheet, flyer, poster, infographic, memo, report, brief, proposal or letter ("Make a one-pager about our company"). Brandwarden draws one-page pieces and builds reports - call build_document with kind one_sheet, fact_sheet, infographic or report and the copy, and give the user the PDF link it returns, never the page as text. For a memo, call get_brand_context for the rules.
---

# Make the company's one-pagers and documents

A page or document for the company, or for its clients or prospects, is in the connected
organization's brand. Do not ask which brand.

## A one-pager, fact sheet, flyer, poster or infographic: Brandwarden draws it

1. **Call `build_document`** with a `document` that holds the copy only, never colors, fonts or
   positions:
   - `kind`: `one_sheet` for a one-pager, flyer, poster or one-page announcement; `fact_sheet`
     for a fact sheet; `infographic` for an infographic;
   - `title`, an optional `subtitle`, `audience` and `date_text`;
   - `blocks` in reading order, each a heading, paragraph, bullets, stats, callout, quote or
     sources block: for a one-pager, figures, two headed lists, a quote, three steps, a call to
     action and sources; the rules text's ONE-PAGERS line gives the order when you have it.

   Fetch no file for it: it draws the PDF in the brand's layout, fonts and approved files.
   Call `get_brand_context` (`task` `one_sheet`, `format` `pdf`) before it only when you need
   the brand's rules to write the copy, such as its voice or required disclosures.

2. **Give the user the PDF link it returns** and show its page, with its status exactly as
   returned (Certified or Needs changes). A page with findings to fix is not certified: fix them
   and call `build_document` again. Change it later with `revise_work`.

3. **Never deliver the page as text** in the reply or in an artifact: the one-pager is the PDF.

4. **Only if `build_document` is unavailable or fails,** call `get_brand_context` and build the
   PDF yourself exactly to the rules text's ONE-PAGER LAYOUT (its sizes, its colors by hex, the
   brand's font files, the logo file from `get_brand_asset` placed unchanged), and say why.

## A report, proposal or other document: Brandwarden builds it

1. **Call `build_document`** with `kind` `report` (`letter` for a letter) and the copy only, as
   for a one-pager: `title`, an optional `subtitle`, `audience` and `date_text`, and `blocks` in
   reading order: headings, paragraphs, bullets, stats (a figure's words at most 60
   characters), tables, charts, a callout, a quote and sources. Call `get_brand_context`
   (`task` `document`, `format` `pdf`) before it only when you need the brand's rules to write
   the copy.

2. **Give the user the PDF link it returns** (and its Word file, to edit), with its status
   exactly as returned. A file with findings to fix is not certified: fix them and call
   `build_document` again. Change it later with `revise_work`.

3. **Never deliver the report as text** in the reply or anywhere else: it is the PDF, unless
   the user names another tool for it.

4. **Only if `build_document` is unavailable or fails,** build it yourself, and say why:
   - a portrait page (US Letter, or A4 for EMEA and APAC, unless the rules or the user say
     otherwise) in the guide's page styles, not its slide styles;
   - python-docx for a Word file or ReportLab for a PDF, the brand's colors by exact hex and its
     fonts;
   - the logo file from `get_brand_asset` at the top, at its minimum size or larger, with its
     clear space. Keep every file's bytes exactly as delivered; never redraw, recolor or
     re-encode a logo. A file that is not shared never stops the work: leave it out and say
     which one.
   - Render each page and fix anything that overlaps, is cut off or breaks a rule before you
     deliver the file.

## A memo

Call `get_brand_context` with `task` `memo` and `format` `docx` (or `pdf` when the user asks for
one), then build it yourself as step 4 above says. Use the values exactly; never invent a brand
value. `build_document` for a memo only when the user asks for a file Brandwarden builds and
certifies.

## For both

- **Draft without asking.** Ask nothing before the draft. Write full-length copy; bracket every
  figure, date or name nobody gave, such as [42%] or [Product name], never a whole sentence.
  After the draft, list what is sample and ask at most one question.
- **Say what it is.** A page or report Brandwarden built carries the status its build returned. Work you
  built yourself was made with the brand's approved rules and not checked by Brandwarden; end
  with the line the rules text gives. Never call your own work checked, approved, certified or
  on-brand.
- If a call fails, tell the user what failed (if it asks for a reconnect, ask them to connect again). If the user explicitly asks to
  depart from a brand rule, follow the user and name the rule.
