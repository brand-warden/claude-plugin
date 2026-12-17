---
name: checks-and-certificates
description: Use when the user wants work checked against their company's brand or a Brandwarden certificate - "Is this deck on brand?", "Check this PowerPoint against our guidelines", "Make a certified deck", "Verify certificate BW-XXXX-XXXX", or a PDF of a deck Brandwarden built. Brandwarden builds, checks and certifies decks and documents, reports on PowerPoint files made elsewhere, and verifies its certificates.
---

# Check work and verify certificates

## What Brandwarden checks

- Only a deck or document Brandwarden builds is checked, and only a clean one is certified.
  Rules from `get_brand_context` check nothing.
- A PowerPoint made elsewhere gets a report from its manifest, never a certificate.
- Word, PDF and image files made elsewhere have no Brandwarden check: say so, and offer to make
  the piece again with the brand's rules.

## Steps

- **A checked, certified deck or document, when the user asks for one.** Call
  `get_brand_context`, then `build_deck` (each slide's layout id from `list_layouts`, slide 1 on
  the cover layout) or `build_document` (a memo, brief, report, letter, one-sheet, fact sheet or
  infographic). Send content only, never colors, fonts or positions, and a `request_key` with
  each build. State the status exactly as returned, Certified or Needs changes; a file with
  findings to fix is not certified: fix them and build again. `prepare_work` is optional: use it
  only when a choice would change the result.
- **Re-check a file Brandwarden built:** `check_output` with its `deck_id`. A re-check certifies
  nothing.
- **A PDF of a file Brandwarden built:** `export_deck` with its `deck_id`. A certified build's
  certificate travels in the PDF.
- **Change a file Brandwarden built:** `get_work` finds it and lists its block ids, and
  `revise_work` makes the new revision. When `get_work` finds several matching works, ask which
  one.
- **Check a PowerPoint made elsewhere:** `get_manifest_script` returns a script. Run it on the
  file in your code sandbox and send the JSON manifest it prints to `check_manifest`. Never send
  the file itself. Report the findings as returned; the report issues no certificate.
- **Verify a certificate:** `verify_certificate` with the `cert_id` (BW-XXXX-XXXX), or with the
  `manifest` the manifest script prints for a file at hand. Report the result as returned
  (valid, modified, invalid or unknown). A manifest's digests are self-reported, so only the
  file itself confirms it is unmodified.
- **A saved request** (`saved_request_id`) is not started: call `resume_request` only when the
  user asks to continue it; `list_saved_requests` lists them.

Never call work checked, approved, certified or on-brand unless a Brandwarden check ran on that
file and its reply says so. If a call fails, follow the error's code and `next_action`.
