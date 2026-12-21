# Primeforms MCP Server

Primeforms is an AI-powered online form builder. Its hosted Model Context Protocol (MCP) server lets compatible AI assistants and agents create private form drafts and inspect forms in a connected Primeforms account.

## Capabilities

| Tool | Purpose |
| --- | --- |
| `account_status` | Check account status, plan limits and AI credits. |
| `list_forms` | Browse forms in the connected account. |
| `get_form` | Retrieve metadata for an existing form. |
| `create_ai_form` | Generate a private form draft from a natural-language request. |
| `prepare_wordpress_embed` | Gutenberg shortcode block for an active public form; read-only, changes no WordPress page. |
| `list_wordpress_sites` | WordPress sites linked to your account by their administrators; read-only. |
| `prepare_wordpress_draft_insertion` | Administrator review link to insert a public form into a WordPress draft page; nothing is written until the administrator confirms in WordPress. |
| `link_wordpress_site` | Completes a site link started by a WordPress administrator from the Primeforms WordPress plugin. |
| `unlink_wordpress_site` | Removes a site link from your account; does not modify WordPress pages. |

Form creation is subject to account permissions, quotas and available AI credits. Review and edit drafts in Primeforms before publishing them.

## Connect

- **Transport:** Streamable HTTP
- **Endpoint:** `https://mcp.primeforms.it/mcp`
- **Authentication:** OAuth 2.1 using your Primeforms account
- **Registry name:** `it.primeforms/primeforms`

In an MCP-compatible client that supports remote HTTP servers and OAuth, add the endpoint above and follow the account authorization flow. Client-specific configuration is available in the [official MCP documentation](https://www.primeforms.it/en/mcp-server/).

For VS Code with MCP support, the following configuration can be used in `.vscode/mcp.json`:

```json
{
  "servers": {
    "primeforms": {
      "type": "http",
      "url": "https://mcp.primeforms.it/mcp"
    }
  }
}
```

Start the server in your client and complete authorization when prompted. Availability depends on the client and its support for remote MCP and OAuth.

## Example requests

- Check my Primeforms account limits and remaining AI credits.
- List my existing forms.
- Show the details of a selected form.
- Create a private lead qualification form for a B2B software company, including conditional questions where appropriate.

## Documentation and support

- [Primeforms website](https://www.primeforms.it/)
- [MCP documentation](https://www.primeforms.it/en/mcp-server/)
- [Primeforms dashboard](https://go.primeforms.it/)
- [Official MCP Registry entry](https://registry.modelcontextprotocol.io/v0.1/servers?search=it.primeforms%2Fprimeforms)

## About this repository

This is the public documentation and registry metadata repository for the hosted Primeforms MCP service. The server implementation is proprietary and is not distributed here. No local server installation or shared API secret is required for the OAuth connection.
