# Brandwarden for Claude

Brandwarden gives Claude your company's approved brand: the exact colors, type, logo rules,
layout, voice and required disclosures from your brand guide, and the logo, template and image
files your brand owner approved for sharing.

This plugin adds Brandwarden's skills and its connector. The skills tell Claude when work is
for your company, even when you never say "brand": a post, an email, a deck, a one-pager, an
image or a chart. Claude then gets the published rules from Brandwarden and makes the work in
that brand. Brandwarden draws one-pagers and fills decks on your brand's template where your
brand's rules say so.

## What you need

A Brandwarden account in a workspace whose brand an owner has published at
[brand-warden.com](https://brand-warden.com). Connect Brandwarden in Claude and sign in once.

## What it sends

The connector talks only to `https://mcp.brand-warden.com/mcp`. When Claude calls a
Brandwarden tool, it sends the request's fields (such as the task, the format and, for a file
Brandwarden builds, its copy) to Brandwarden, which returns your brand's rules or the built
file. The skills are instructions only: they run no code on your machine. See the
[privacy policy](https://brand-warden.com/privacy) and [terms](https://brand-warden.com/terms).

## What it checks

Retrieving rules checks nothing: work Claude makes with them is not checked by Brandwarden. A
deck or document Brandwarden builds is checked against your published rules and, when clean,
signed with a Brandwarden certificate.

## Support

[brand-warden.com/support](https://brand-warden.com/support) or contact@brand-warden.com.
