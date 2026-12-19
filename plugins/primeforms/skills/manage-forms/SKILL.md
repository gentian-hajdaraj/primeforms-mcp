---
name: manage-forms
description: Answers questions about the user's Primeforms account and existing forms. Use when the user asks which forms they have, wants to find or open a form, asks about their plan, form quota, AI credits left, or whether they can create another form ("quali form ho?", "quanti crediti AI mi restano?", "show my recent forms").
---

# Manage Primeforms forms and account

## Account

Call `account_status`. It returns the plan, capabilities (`ai_forms`, `advanced_logic`, `can_create_form`, `can_use_ai_credit`), form usage (`forms.used` / `forms.limit`) and AI credits (`used`, `limit`, `remaining`).

Report the figures plainly. Keep the two limits apart: the form quota counts every form in the account, while AI credits count AI generations in the plan period. When either is close to its limit, say what it will block (new forms, AI generation) and point to https://go.primeforms.it/ to free space or upgrade. Do not quote plan prices or credit amounts from memory; use only what the tool returns.

## Finding forms

- Call `list_forms`. Results come newest first; use a small `limit` for "recent" questions and page with `offset` only when the user needs older forms. The response includes `total`.
- Show a compact list: name, ID, status (active/inactive, public/private), creation date and builder link.
- Names can repeat. When two forms share a name, tell them apart by ID and date.
- When the user picks one, call `get_form` with its ID.

A form that is missing or belongs to another account returns the same "not found" result. Say the form was not found in the connected account; do not speculate about why.

## What is not available

The tools return metadata and builder links only. They do not return the form's fields, submissions, response counts or analytics, and they cannot edit, publish, duplicate or delete forms. Say so directly when asked and give the builder link for those tasks. Do not guess at form contents or numbers of responses.
