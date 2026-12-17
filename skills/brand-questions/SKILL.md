---
name: brand-questions
description: Use when the user asks about their company's brand or needs one of its files - its colors and hex codes, fonts, logo rules, which logo goes on a dark background, tone of voice, tagline or required disclaimers ("What are our brand colors?", "What font do we use?", "Send me our logo"). Brandwarden holds the published brand guide and approved files - call get_brand_context and answer with its exact values; get a file with get_brand_asset.
---

# Answer questions about the company's brand

"Our brand", "our colors" and "our logo" mean the organization connected to Brandwarden. Do not
ask which brand.

## Steps

1. **Get the rules.** Call `get_brand_context`. When the question is about work the user is
   making, give its `task` and `format`; for a question about voice or wording, `task` `email`
   and `format` `text`.

2. **Answer with the exact values as returned:** each color's name and hex, each font and where
   it is used, the logo rules, the voice rules and the required disclosures, and name the brand
   version they come from. Add no value the guide does not set; when it sets none, say so.

3. **A file the user needs** (the logo, a font, the template, an approved photo): call
   `get_brand_asset` with the `version_id` and `approval_id` the rules list for it (a set's file
   by its file name). Give the user that exact file or the download link the reply gives. Keep
   its bytes exactly as delivered; never redraw, recolor or re-encode a logo, and never show or
   describe any other image as the company's logo. When a file is not shared, say which one and
   that the brand owner can share it in Brandwarden.

4. **The brand as design tokens or a design system:** call `get_design_system`.

5. **Say what it is.** Brandwarden supplied the published rules; nothing was checked.

If a call fails, tell the user what failed (if it asks for a reconnect, ask them to connect again); never guess a brand value.
