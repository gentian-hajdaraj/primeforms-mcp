---
name: create-form
description: Turns a request for a new form into a well-briefed Primeforms draft. Use when the user asks to create, build or generate a form, survey, questionnaire, lead-generation, contact, quote, booking, registration, job-application or waitlist form, or says things like "crea un modulo", "fammi un form", "make me a form for…". Not for editing an existing form.
---

# Create a Primeforms form

`create_ai_form` sends a natural-language brief to the Primeforms AI Forms engine, which builds the form. The engine follows explicit field lists and exclusions much more reliably when they are written in the structure below, so the job is to write that brief well and call the tool once.

## 1. Check that the account can create a form

Call `account_status` unless it was already called in this conversation. Two separate limits apply:

- `forms.used` / `forms.limit`: total forms in the account. Every creation adds one form.
- `ai_credits.remaining`: each successful creation uses one AI credit.

If `capabilities.can_create_form` or `capabilities.can_use_ai_credit` is false, or either limit is reached, do not call `create_ai_form`. Say which limit blocks it and point to the Primeforms dashboard (https://go.primeforms.it/), where old forms can be removed or the plan upgraded. If only a few form slots remain, mention it in one line.

If the user wants conditional logic and `capabilities.advanced_logic` is false, say that advanced logic is not included in the plan and build without it.

## 2. Collect what the brief needs

Take everything you can from the request and the conversation. Ask only for what is missing and changes the form, in one short message with at most three points. If the user wants speed, fill sensible gaps and state the assumptions afterwards.

- Goal and the outcome after submission (qualify a lead, book a call, collect feedback…)
- Audience and tone
- Language of the form. Default to the language the user writes in
- Fields: which ones, which are required, which are optional
- Explicit exclusions: anything the user does not want asked (budget, phone, timing…)
- Whether answers should change the following questions (conditional logic)

## 3. Choose the options

| Option | Use |
| --- | --- |
| `depth: short` | Contact, opt-in, minimal lead forms, or any request with a short exact field list |
| `depth: balanced` | Default |
| `depth: detailed` | Quotes, onboarding, research, multi-step qualification |
| `experience: conversational` | One question at a time: surveys, NPS, feedback, mobile-first |
| `experience: standard` | Classic layout; use it when the user wants everything on one page |
| `logic: none` | No conditional rules. Use it whenever the user did not ask for branching and gave a fixed field list |
| `logic: advanced` | Only when the user asks for questions that depend on earlier answers and the plan allows it |

Leave an option on `auto` only when none of the rows clearly applies.

## 4. Write the brief

Write the `prompt` in the language of the form. Put each section on its own line, and list fields one per line under the field heading, never inline after a colon on the same line. Use this shape (headings in the form's language; Italian shown):

```
Obiettivo: <what the form is for and what happens after submission>
Pubblico: <who fills it in>
Tono: <formal / friendly / technical>
Campi:
- Nome e cognome (obbligatorio)
- Email aziendale (obbligatorio)
- Azienda (obbligatorio)
- Esigenza del progetto, testo lungo (obbligatorio)
Logica: <none, or the exact rule: "show X only when Y = Z">
Non chiedere: telefono, budget, tempistiche, sito web, metodo di contatto preferito
CTA finale: <button text or next step>
```

English headings: Goal, Audience, Tone, Fields, Logic, Do not ask for, Final CTA.

Rules for the brief:

- Name every requested field explicitly, with its type when it matters (date, time, file upload, rating 0–10, long text).
- Always include the "do not ask" line when the user excluded something. The engine may otherwise add generic fields such as request type, budget or timing.
- The engine adds a privacy acknowledgement and a submit button on its own. Mention consent only for extra needs, such as a separate optional marketing opt-in.
- Never put passwords, API keys or other secrets in the brief, and keep personal data about real people out of it.

## 5. Spend the credit deliberately

If the user gave an explicit request, create directly. If you filled in most of the brief yourself, show it in a few lines and create once the user agrees.

Call `create_ai_form` exactly once per form the user asked for. Do not retry after a success and do not create variants unless asked. Duplicate drafts use a form slot and a credit each.

If the call fails, report the error message from the tool. Retry only if the error is clearly temporary and nothing was created.

## 6. Report the result

- Give the form name, its ID and the builder link from the result.
- Say clearly that it is a **private draft**: nothing is published and it collects no responses until the user publishes it in Primeforms.
- The tools return metadata only, not the generated fields. Ask the user to check in the builder that the requested fields are there and the excluded ones are absent, and to adjust them there.
- Offer one next step, for example the WordPress shortcode once the form is published (see the `wordpress-embed` skill).

## Limits

The tool creates new forms only. It cannot edit, publish, duplicate or delete forms, read submissions or make a draft public. For any of those, give the builder link. Never claim a form is live.
