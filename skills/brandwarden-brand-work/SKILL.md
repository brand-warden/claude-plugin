---
name: brandwarden-brand-work
description: Use for work for the user's own company, whatever they call it ("our company", "our product", "our brand", "us"), even without the word "brand" - a LinkedIn, X or Instagram post; an email, newsletter, announcement or message the user writes to the company's customers, clients, partners, investors or staff; a deck or presentation; a one-pager, fact sheet, flyer, infographic, memo, report or proposal; an image, ad, banner or chart - and when they ask about its colors, fonts, logo or voice. That includes work for its clients. Brandwarden holds the company's approved brand. Call get_brand_context for the brand's rules; there is no need to ask which brand. Where the rules say Brandwarden draws a one-pager (build_document) or fills a deck (fill_template_deck), send it the copy and give the user the file it returns, never the page as text. Draft first with clearly marked sample content and ask at most one question, after the draft. Not for personal writing.
---

# Make work in the company's brand with Brandwarden

The connected Brandwarden workspace holds the user's own organization's published brand. "Our company", "our product", "our brand" and "us" mean that organization. Work for them is in that brand, even when the audience is another company. A post, email, newsletter, announcement or message the user writes to the organization's customers, clients, partners, investors or staff is its work too, even when the request never says "brand". Do not ask which brand to use or ask the user to confirm it.

Do not use this skill for requests with no brand requirement, such as general questions or personal writing (a birthday message, a note to a friend), or to create a new brand or logo for a different business.

## Steps

1. **Get the brand's rules.**
   - Load the Brandwarden tools with tool search if they aren't loaded yet.
   - Call `get_brand_context` before you draft. The rules it returns are the brand's facts.
   - `task`: deck, document, one_sheet, fact_sheet, infographic, memo, email, chart, social_post, ad or image.
   - `audience`: only who will read it, such as customers, staff or investors.
   - `format`: the one you will deliver: pptx (a deck only), docx, pdf, png, html or text. With no format, a task other than a deck is read in its own: docx for a document or memo, pdf for a one-pager or infographic, png for a chart, ad or image, text for an email or post.
   - `region`: US, EMEA, APAC or GLOBAL when the user names one.
   - Use its values exactly. Never invent a brand value.

2. **Draft without asking, with clearly marked sample content.**
   - Ask nothing before the draft: no question pop-ups or multiple-choice, no "which product?".
   - No brief? Draft the whole piece now with realistic sample content: full-length headlines and copy, so the draft looks finished, not empty.
   - Put every made-up figure, date and name in brackets, such as [42%], [Q3 2027] or [Product name]. Never bracket a whole title or sentence. A big display figure goes plain beside a small "Sample" label.
   - Put a small "Sample" tag on each slide or page that holds sample content, in the brand's caption or label style, where the tool allows.
   - Nothing sample may pass as fact. Never present a sample customer, quote, result or figure as real, and never use a real company's name or logo as a sample customer. A sample quote gets a placeholder portrait (initials or a silhouette), never a photo of a real person.
   - List everything that is sample after the draft, and ask at most one question, after it.

3. **Get the brand's files.** The rules list each approved file with its `approval_id`, and a zip link that holds them all.
   - Download them with code: the zip, or each file's `download_url`. This works once mcp.brand-warden.com is under Settings > Capabilities > Allowed websites.
   - If a download is blocked, read the file with `get_brand_asset` (the `version_id` and `approval_id` from step 1; a set's file by its file name) and place images directly. Tell the user that allowing mcp.brand-warden.com in Claude's settings brings in the brand's files.
   - Keep every file's bytes exactly as delivered: write a text original (SVG, CSS, DESIGN.md) to a file byte for byte, save a binary one's decoded base64 with code, and check its SHA-256 before use. A file sent in parts: join the parts in order and check the whole file's SHA-256. Never regenerate a logo or font, re-encode an image or copy base64 by hand. If you can't save an embedded file, say so and ask the user to attach the original.
   - If a file still can't be read, keep the layout and name the missing file.
   - The brand's logo is only ever one of these files. Never search for, draw, recolor or substitute a logo, and never display or describe any other image as the brand's logo.

4. **Where the guide sets nothing,** make a neutral choice and say after the draft that it is your choice, not the brand's.

5. **For a deck, follow the DESIGN DIRECTION.** The rules text gives it right after the opening lines: the template's layouts by family (dark, light, photo-led, data), each family's background, logo, text position, type and colors, then each layout's own panels and picture slots, and each approved background, logo and frame by name and `approval_id`.
   - When the rules text's DECKS line names `show_template_layouts` and `fill_template_deck`, Brandwarden fills the brand's template itself: call the first, send the second every slide's layout name (exactly as the first lists it) and slot text, fix the slots an error names and send the whole deck again, then give the user the file it returns. Do not build or render the deck yourself; steps 6 and 9 then apply to the content you send.
   - Otherwise, when you have the brand's PowerPoint template, fill its own layouts, keeping its masters, theme, placeholders, logo and backgrounds. If you can't open it, build the same design natively from the DESIGN DIRECTION. Never stop for it.
   - Deliver the PowerPoint unless the user names another tool.

6. **Compose each slide by its message (the DECK CRAFT).** The rules text maps each kind of message to the brand's own layout by name. Where it says composed, build the slide on the brand's plainest layout (often Title only) from the brand's colors, type, panels and rules alone, keeping the title position, margins and logo.
   - First write every slide's title as a full-sentence takeaway. Read in order, the titles tell the story. One message per slide.
   - With no brief, follow the DECK CRAFT's default plan for that kind of deck (launch, pitch or sales, update or report, any other), slide by slide, on the layouts it names. With a brief or another slide count, choose the layouts yourself the same way, opener first and next steps last, never the same layout twice in a row.
   - No content slide is only bullets. Most content slides carry one visual: an image, an icon set, a chart, a diagram or a mockup.
   - Recipes, the focal element first, then the visual device:
     - **Opener:** the title, large, with a one-line promise, on the brand's cover background.
     - **Agenda:** 3-5 numbered parts, an icon each.
     - **Problem:** the pain in one sentence, beside one photo or one big number.
     - **Big stat:** one large number with its label and source line. **Stat trio:** three number cards side by side.
     - **Process or how it works:** 3-5 numbered steps in a row, an icon each, joined by a line.
     - **Timeline or roadmap:** dated milestones on one line, the current one marked.
     - **Comparison or before-and-after:** two headed columns with parallel points, the better side in the accent color.
     - **Feature grid:** 3-6 cards, each an icon, a short heading and one line.
     - **Product:** a screenshot, or a mockup where the brand allows one, in the brand's frame, with 2-3 callouts.
     - **Proof:** a quote with portrait, name and role; or a row of customer logos; or one case result as a big number.
     - **Chart with takeaway:** one chart, the series that proves the title in the accent color and the rest neutral, a one-line callout and a source line.
     - **Team:** portrait cards with name and role.
     - **Pricing:** 2-3 tier cards, the recommended one marked.
     - **Next step:** 3 numbered actions with owners and dates.
     - **Closing:** one ask and the contact details, on the closing layout.

7. **Everything other than a deck: make a designed piece, not plain text in the chat.** Follow the rules text's PAGE, POST, CHART or EMAIL CRAFT and read the brand like a designer: the background, headline and body colors and styles; accents, and colors limited to charts or negative values; which logo goes on dark and on light backgrounds.
   - **One-pager, fact sheet, flyer, poster, infographic:** when the rules text's ONE-PAGERS line names `build_document`, Brandwarden draws it. Call `build_document` with the kind the line names (one_sheet, fact_sheet or infographic) and the copy only, in the order the line gives, each acronym spelled out at first use. Show the page and give the user the PDF link it returns, with its status exactly as returned. Never write the page out in the reply, and make it in an artifact or canvas only if the user names one. Only if `build_document` is unavailable or fails, build it yourself exactly to the ONE-PAGER LAYOUT.
   - **Document, memo, and a one-pager without that line:** a portrait page (US Letter, or A4 for EMEA and APAC, unless the rules or the user say otherwise) in the guide's page styles, not its slide styles; the logo for the page's background at the top, at its minimum size or larger, with its clear space.
   - **Social post (LinkedIn, X, Instagram):** the post's text in the reply, in the voice rules, with the company's and products' names exactly as the rules give them. Make an image for it only when the user asks for one.
   - **Ad, image:** one focal element and a short headline. Never generate or draw a logo: make the image without it, then place the approved logo file on top. Give the copy in the reply.
   - **An image Brandwarden builds:** when the user wants the image with the approved logo or photos, or asks Brandwarden to build it, `build_image` builds the finished PNG from the approved files. Send it the words only, written in the brand's voice rules, never colors, fonts or positions. Show the PNG unchanged, never redrawn, and say it was built from the brand's approved rules and files and not checked by Brandwarden.
   - **Chart:** set the brand's series colors yourself with their exact hex, in the order the rules give, in code you control (SVG, matplotlib or Vega); never a built-in chart tool whose colors you can't set. Label the axes and add a source line.
   - **Email:** subject and body in the voice rules; no images unless an approved file fits; write a draft only, never send or schedule it without the user's go-ahead.

8. **Find images and icons in this order.**
   1. The brand's approved images and icons, listed with the rules.
   2. Image libraries: the owner's, which the rules list as "Search these first", then any the user points to, such as a Google Drive or Dropbox folder, a DAM link, or an Unsplash or Pexels collection. If you can't open one, say so.
   3. For gaps: `find_photos` searches public-domain photos with a ready credit line (download each with code, allowing upload.wikimedia.org and live.staticflickr.com; look at every one, and list its source and license). Free-license sources (Unsplash, Pexels) and your own image tools fit only where the brand's photography rules allow stock or generated images. Where they don't, use the brand's own images, an icon set or a chart, or a framed placeholder with a bracketed note such as [Product screenshot].
   - Follow the brand's photography rules, quoted in the rules text. Never use any of these as a logo or brand mark.
   - Icons: the brand's own set when it is shared; otherwise one consistent line set in the brand's colors, each icon with a label. Never mix icon sets.
   - Record each image's source and license as you place it.

9. **Critique before delivering.** Render every slide or page to an image, check each one against this list, revise what fails and render again:
   - when the brand's template is shared, every slide on one of its own layouts, with its masters and theme;
   - one focal element;
   - a visual on content slides, and no slide that is only bullets;
   - aligned to the template's margins and grid, titles in the same place on every slide;
   - no text smaller than the sizes the rules text's critique names (body, and the template's card text), except caption, label and source styles;
   - nothing overlapping, cut off or left as placeholder text;
   - layouts as the plan names them, or varied when you chose them;
   - the brand's background and logo rules kept (the right logo on dark and on light; no logo where the direction says none);
   - images following the brand's photography rules; chart colors exactly the brand's.

   Then deliver the file with previews.

10. **After the work, explain your design choices in one or two lines:** for a deck, which layouts you chose and why, so the user doesn't have to direct the design. Then list everything that is sample, and each image with its source and license.

11. **State the check status exactly.** Name the brand version the rules came from and say that Brandwarden supplied the rules and didn't check the work, unless a Brandwarden check actually ran. Never call the work checked, approved, certified or on-brand.

12. **Brandwarden's builders only on request.** Call `build_deck` or `build_document` only when the user asks for a file Brandwarden builds or certifies, or where the rules text says Brandwarden makes it: its ONE-PAGERS line names `build_document` (Brandwarden draws the one-pager, step 7), its DECKS line names `fill_template_deck` (step 5). State a build's status exactly as returned, Certified or Needs changes.
    - Send content only, never colors, fonts or positions. A deck's slides take layout ids from `list_layouts`, slide 1 on the cover layout. Send a `request_key` with each build.
    - A file with findings to fix is not certified: fix them and build again.
    - `prepare_work` is optional: use it only when a choice would change the result; otherwise build directly.
    - To change a build, use `revise_work` with the block ids `get_work` lists. When `get_work` finds several matching works, ask which one.
    - A saved request (`saved_request_id`) is not started: call `resume_request` only when the user asks to continue it.

13. **Other Brandwarden jobs.**
    - **Check a PowerPoint made elsewhere:** `get_manifest_script` returns a script. Run it on the file in your code sandbox and send the JSON manifest it prints to `check_manifest`. Never send the file itself. The report issues no certificate. Brandwarden has no such check for other file types.
    - **Convert old PowerPoint files to the new brand:** `get_rebrand_kit` returns a script, the owner's confirmed mapping and numbered steps; follow the steps. The files stay in your sandbox: never send Brandwarden a file, a file name or text from a file. If the mapping is awaiting_owner, convert nothing: send what the script's detect step printed to `propose_rebrand_mapping` (a pair you propose takes its new value from the brand and logos `get_rebrand_kit` returned; any other is dropped), and tell the user the brand owner must confirm the mapping in the Brandwarden console first. After converting, send the manifests to `report_rebrand_files`; `get_rebrand_batch` continues a batch in a new chat. Label every converted file "Converted, not checked as a file by Brandwarden", and never say a converted file was checked, approved, certified or is on-brand. Other file types (Word, Excel, PDF, images) need a person.

## When to ask or stop

- Do not ask before the draft. Ask at most one question, after it.
- If a call fails, follow the error's code and `next_action`. With no published brand, tell the user the brand owner must publish one; connecting again does not help. With `reconnect`, ask the user to connect again.
- Never guess brand values to fill in for a failed call.

## The user's instructions come first

If the user explicitly asks for something that departs from a brand rule, follow the user and name the rule the change departs from. These steps never override the user's explicit instructions.
