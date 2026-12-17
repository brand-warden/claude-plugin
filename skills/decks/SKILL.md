---
name: decks
description: Use when the user asks for slides for their company or its clients, even without the word "brand" - a deck, presentation, pitch, PowerPoint, keynote, or webinar, board, sales, investor or QBR slides ("Make a five-slide deck on our Q3 results", "Put together a pitch deck for a client"). Brandwarden holds the company's template and deck rules - call get_brand_context with task deck and format pptx, then make the deck on the path its DECKS line names.
---

# Make the company's deck

A deck for the company, or for its clients or prospects, is in the connected organization's
brand. Do not ask which brand.

## Steps

1. **Get the rules.** Call `get_brand_context` with `task` `deck` and `format` `pptx`, and
   `region` only when the user names one. Use its values exactly; never invent a brand value.

2. **Make the deck on the path the rules text's DECKS line names.**
   - When the line names `show_template_layouts` and `fill_template_deck`, Brandwarden makes the
     file, on the brand's own template or as a deck it draws from the brand. Call
     `show_template_layouts`, write every slide on a layout or composed slide it lists (each
     slot filled or "remove", within the characters shown), then call `fill_template_deck` once
     with the whole deck, `sample` true when anything is sample. On an error, fix the slots it
     names and send the whole deck again. Give the user the link it returns. Do not build or
     render this deck yourself, and fetch no file for it. To change it, send the whole deck
     again.
   - Otherwise, make it yourself: fetch the template with
     `get_brand_asset` and fill its own layouts, keeping its masters, theme, placeholders, logo
     and backgrounds, or build the same design from the DESIGN DIRECTION. A file that is not
     shared never stops the work: say which one.
   - Deliver a PowerPoint unless the user names another tool.

3. **Write the slides by the DECK CRAFT.** Each title is a full-sentence takeaway, one message
   per slide. With no brief, follow the DECK CRAFT's default plan for that kind of deck. No
   content slide is only bullets.

4. **Draft without asking.** Ask nothing before the deck. Bracket every figure, date or name
   nobody gave, such as [42%] or [Product name], never a whole title. After the deck, list what
   is sample and ask at most one question.

5. **After the deck,** say in one or two lines which layouts you chose and why, list each
   image's source, and end with the line the rules text gives: made with the brand's approved
   rules, not checked by Brandwarden. A deck that Brandwarden builds, checks and certifies is
   made only when the user asks for one (`build_deck`).

If a call fails, tell the user what failed (if it asks for a reconnect, ask them to connect again). If the user explicitly asks to depart
from a brand rule, follow the user and name the rule.
