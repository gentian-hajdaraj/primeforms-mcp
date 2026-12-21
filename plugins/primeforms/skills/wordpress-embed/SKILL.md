---
name: wordpress-embed
description: Places a published Primeforms form on a WordPress site. Use when the user asks to embed, insert, add or show a Primeforms form on WordPress, a page or a post, asks for the Primeforms shortcode or Gutenberg block, or wants to link, check or unlink a WordPress site ("inserisci il form su WordPress", "dammi lo shortcode").
---

# Put a Primeforms form on WordPress

Primeforms never writes to WordPress from Claude. There are two paths: a shortcode the user pastes, or an administrator review link for a linked site. Both are read-only on the Primeforms side.

## 1. Identify the form and check it can be embedded

- If the user has not named the form, call `list_forms` (a small `limit` is usually enough) and let them choose. Form names can repeat, so confirm by ID and creation date when two look alike.
- A form can be embedded only when `active` is true, `state` is `active` and `private` is false. A draft created through `create_ai_form` is private: tell the user to review and publish it in the builder first, give the builder link and stop.

## 2a. Shortcode (any WordPress site)

Call `prepare_wordpress_embed` with the form ID. Return the block exactly as received in a code block, without changing it. The core shortcode has the form `[primeforms id="…"]`.

Explain briefly: in the block editor, add a Shortcode block (or paste the block in the code editor); in classic editors and most page builders, paste the shortcode into a shortcode or text widget. The Primeforms WordPress plugin must be active on the site for the shortcode to render.

Do not edit WordPress pages through any other tool as part of this skill. Hand the block to the user.

## 2b. Insert into a draft page (linked sites only)

Use this only when the user wants the form placed into a specific draft page of a linked site.

1. Call `list_wordpress_sites`.
   - Site not listed: a WordPress administrator must install the Primeforms WordPress plugin and start the link from the plugin settings. Call `link_wordpress_site` only with the site ID, URL, ticket and public key that the plugin generated and the user pasted. Never invent or reconstruct them.
   - Site listed but `can_write_drafts` is false: draft insertion is not enabled for that site. Offer the shortcode path instead.
2. Ask for the draft page ID if it is not known. Published pages are not supported.
3. Call `prepare_wordpress_draft_insertion` with site ID, page ID and form ID, and give the review URL it returns.
4. Explain that a WordPress administrator must open the link, sign in to WordPress, inspect the draft and confirm there. Until the user reports that WordPress confirmed it, say the insertion is prepared, not done.

## Unlinking

`unlink_wordpress_site` removes the association between a site and the Primeforms account; it changes no page. Name the exact site and ask the user to confirm before calling it.
