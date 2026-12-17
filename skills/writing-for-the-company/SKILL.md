---
name: writing-for-the-company
description: Use when the user asks to write or draft something for their company, even without the word "brand" - a LinkedIn, X or Instagram post, an email, newsletter, announcement, blog post, press release or website copy, or any message to the company's customers, clients, staff, partners or investors ("Write a LinkedIn post announcing our new feature", "Write an email to our customers about the update"). Brandwarden holds the company's name, voice and required wording - call get_brand_context with format text, then write in that voice. Not for personal writing.
---

# Write for the company in its voice

"Our", "us" and "the company" mean the organization connected to Brandwarden. A post, email,
newsletter, announcement or message to its customers, clients, staff, partners or investors is
the company's writing, even when the request never says "brand". The connected workspace is that
company: do not ask which company or brand it is.

Not for personal writing (a birthday message, a note to a friend or family), general questions,
or writing for a different business's own brand.

## Steps

1. **Get the company's voice.** Call `get_brand_context` before you write:
   - `task`: `social_post` for a post (LinkedIn, X, Instagram, Facebook); `email` for an email
     or newsletter; `document` for a blog post, article, press release or website copy.
   - `format`: `text`.
   - `audience`: only who will read it, such as customers, staff or investors. Leave out what
     the piece announces: an audience that says "announcement" is read as a designed one-page
     announcement, not an email.
   - `region`: US, EMEA, APAC or GLOBAL, only when the user names one.

2. **Write it in the reply, in the returned voice.**
   - Use the company's name and product names exactly as the rules give them, never a
     placeholder such as [Company].
   - Follow the voice rules (tone, sentence and paragraph length, how numbers are written, words
     to use and avoid) and keep every required disclosure. Never invent a brand value.
   - **Post:** the post's text only. Only when the user asks for an image or graphic, send
     `build_image` the post's words (`headline` and `supporting_line`); it builds the picture from
     the approved logo and photos; show the PNG it returns unchanged, never redrawn.
   - **Email or newsletter:** a subject line, then the body as plain text; no image unless an
     approved file fits. Write a draft only: never send or schedule it without the user's
     go-ahead. An email stays an email.
   - **Blog post, article, press release, website copy:** a headline, then the body as text in
     the reply; a file only when the user asks for one.
   - A designed one-page announcement or flyer, when the user wants a page and not an email, is
     `task` `one_sheet` and `format` `pdf`: call `get_brand_context` again with those.

3. **Draft without asking.** Ask nothing before the draft. Put every fact nobody gave in
   brackets: a feature's name or details, a date, a figure, a price, a person's name or a link,
   such as [Feature name] or [launch date]. Never bracket a whole sentence. Nothing sample may
   pass as fact. After the draft, list what is in brackets and ask at most one question.

4. **Say what it is.** End with the line the rules text gives: the writing was made with the
   brand's approved rules and not checked by Brandwarden. Never call it checked, approved,
   certified or on-brand.

If a call fails, tell the user what failed (if it asks for a reconnect, ask them to connect again); never guess a brand value. If the
user explicitly asks to depart from a brand rule, follow the user and name the rule.
