---
name: images-and-charts
description: Use when the user wants a picture for their company, even without the word "brand" - an image or graphic for a social post, an ad, a banner, a header or event graphic, or a chart or graph of figures ("Make an Instagram graphic for our launch", "Chart our revenue by quarter"). Brandwarden builds post, ad and banner images from the company's approved logo, photos, colors and type (get_brand_context, then build_image) and gives the chart colors.
---

# Make the company's images and charts

An image, ad, banner or chart for the company is in the connected organization's brand. Do not
ask which brand.

## Steps

1. **Get the rules.** Call `get_brand_context`:
   - a post image, ad or other picture: `task` `social_post`, `ad` or `image`, `format` `png`;
   - a chart: `task` `chart`, `format` `png`.

2. **A post, ad or banner image.** Send `build_image` the words only, written in the brand's
   voice rules, never colors, fonts or positions:
   - `headline`, an optional `supporting_line`, and a `call_to_action` only for an ad or banner
     or when the user asks for one;
   - `size`: `square` (a post), `landscape` (a link image), `portrait`, `banner_970x250`,
     `leaderboard_728x90`, `rectangle_300x250`, or `custom` with `width` and `height`;
   - `photo`: an approved photo's file name from the rules, or none for no photo;
   - `sample` true when any words are sample.

   It builds the finished PNG from the approved logo and photos. Show the PNG it returns
   unchanged, never redrawn or re-encoded; give the copy in the reply. Only if
   `build_image` is unavailable or fails, make the image yourself from the brand's rules, the
   approved logo file placed unchanged.

3. **The logo.** The company's logo is only ever an approved file from `get_brand_asset`. Never
   generate, draw or recolor a logo, and never show or describe any other image as the
   company's logo.

4. **A chart.** Set the brand's series colors yourself, by exact hex, in the order the rules
   give, in code you control (such as matplotlib); never a chart tool whose colors you can't
   set. Label the axes and add a source line.

5. **Photos and icons.** The brand's approved images first; then the image libraries the rules
   list or the user points to; for gaps, `find_photos` (look at each photo and record its source
   and license), or your own image tools only where the brand's photography rules allow stock or
   generated images. One consistent icon set.

6. **Draft without asking, and say what it is.** Bracket every figure, date or name nobody gave,
   such as [42%]; list what is sample after the image and ask at most one question. Say the
   image was built from the brand's approved rules and files and not checked by Brandwarden.

If a call fails, tell the user what failed (if it asks for a reconnect, ask them to connect again). If the user explicitly asks to depart
from a brand rule, follow the user and name the rule.
