# Primeforms for Claude

Primeforms is an AI-powered online form builder. This plugin connects Claude to your Primeforms account so you can turn a plain-language request into a private form draft, browse the forms you already have, check plan limits and AI credits, and prepare a published form for a WordPress site — without leaving the conversation.

## What's included

**Connector**

The plugin connects to the hosted Primeforms MCP server over Streamable HTTP. You sign in with your Primeforms account through OAuth the first time Claude uses it. No API key or local installation is needed.

**Skills**

| Skill | What it does |
| --- | --- |
| `create-form` | Gathers goal, audience, language, fields, logic and privacy needs, writes a structured brief and creates one private AI-generated draft. |
| `manage-forms` | Lists and looks up your forms and reports plan usage and remaining AI credits. |
| `wordpress-embed` | Returns the Gutenberg shortcode block for a published form, or prepares an administrator review link to insert it into a WordPress draft page on a linked site. |

## Example requests

- "Create a lead qualification form for a B2B software company, in Italian, with a GDPR consent checkbox."
- "How many AI credits do I have left on Primeforms?"
- "List my forms and give me the shortcode for the webinar registration form."
- "Crea un modulo di contatto conversazionale per uno studio dentistico."

## How it behaves

- New forms are always created as **private drafts**. You review and publish them in the Primeforms builder.
- Each successful creation uses one AI credit and one form slot from your Primeforms plan. Claude checks both before creating.
- The plugin cannot edit, publish or delete forms, and it cannot read form submissions.
- Only active, public forms can be embedded. WordPress insertion never writes to WordPress directly: a site administrator must open the review link, sign in to WordPress and confirm.

## Data and privacy

The only external service this plugin contacts is the Primeforms MCP server, operated by Primeforms (endpoint listed in `.mcp.json`). It sends the form briefs you ask Claude to create, form and WordPress site identifiers, and the OAuth token for your account. Data is processed under the [Primeforms privacy policy](https://www.primeforms.it/en/privacy-policy/) and [terms and conditions](https://www.primeforms.it/en/terms-and-conditions/).

OAuth permissions requested: `account:read`, `forms:read`, `forms:create`. The plugin cannot read form submissions or response data.

The plugin contains no scripts, hooks or local executables.

## Install

In Claude (web, desktop, Cowork), add Primeforms from the plugin directory under **Customize**.

In Claude Code, you can also install it straight from this repository:

```
/plugin marketplace add gentian-hajdaraj/primeforms-mcp
/plugin install primeforms@primeforms
```

## Requirements

- A Primeforms account (https://go.primeforms.it/)
- For WordPress draft insertion: the Primeforms WordPress plugin installed and the site linked by an administrator

## Support

- Website: https://www.primeforms.it/en/
- Support chat: https://www.primeforms.it/en/support-chat/
- MCP documentation: https://www.primeforms.it/en/mcp-server/
- MCP Registry: `it.primeforms/primeforms` ([GitHub MCP Registry](https://github.com/mcp/it.primeforms/primeforms))

## License

The files in this plugin are released under the MIT License. The hosted Primeforms service is proprietary.
