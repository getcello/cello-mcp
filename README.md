# Cello MCP Server

The official [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) server for [Cello](https://cello.so), the referral and affiliate platform for SaaS companies.

Connect your AI coding agent or assistant (GitHub Copilot, Claude, Cursor, ChatGPT and any other MCP client) to your Cello account to set up and verify a referral program integration, ask about program performance in natural language, and manage partner applications and campaigns, grounded in live Cello data.

This is a hosted remote server. This repository holds its documentation and registry metadata (`server.json`); there is nothing to install or run locally.

- **Server URL**: `https://mcp.cello.so/mcp`
- **Transport**: Streamable HTTP
- **Authentication**: OAuth (sign in to Cello in the browser window your client opens; no token to generate or paste)
- **Access**: Read only (default) or Read and write, chosen on the consent screen
- **Registry name**: `so.cello/mcp`
- **Docs**: https://docs.cello.so/mcp/introduction

## What it does

**For developers**

- Search the Cello docs while you build
- Get the questions to answer before you start an integration
- Check the health of the four integration components: referral widget, attribution widget, signup tracking and purchase tracking
- Inspect recent webhook and API events with per-field validation (ucc, productUserId, email, customerId)

**For growth and partner managers**

- Program metrics, trends and industry benchmarks
- Find and rank referrers by revenue, signups, purchases or activity
- Prioritized best-practice recommendations for activation, sharing and conversion
- List partners, and review, approve or decline partner applications (beta)
- List, create, change and delete campaigns (beta)

## Tools

### Program and analytics

| Tool | Purpose |
|---|---|
| `cello_get_program_metrics` | Program metrics, trends and benchmarks in one call |
| `cello_get_referrers` | Find and sort referrers by engagement or performance |
| `cello_get_top_referrers` | Top referrers by net new ARR |

### Partners and partner applications (beta)

| Tool | Purpose |
|---|---|
| `cello_list_partners` | Partners with their campaign and referral code |
| `cello_list_partner_applications` | Pending partner applications, newest first |
| `cello_get_partner_application` | One application with the reviewer view |
| `cello_approve_partner_application` | Approve up to 25 applications and email the applicants (write) |
| `cello_reject_partner_application` | Decline up to 25 pending applications (write) |

Application tools work in prod only and need the Admin, Growth Manager or Developer role.

### Campaigns (beta)

| Tool | Purpose |
|---|---|
| `cello_list_campaigns` | Live campaigns with rewards and counts |
| `cello_create_campaign` | Create a partner or user referral campaign (write) |
| `cello_update_campaign` | Change name, rewards, product name or signup URL (write) |
| `cello_delete_campaign` | Delete a campaign, sandbox or pre-launch only (write) |

Create, update and delete are off until Cello enables them for your product.

### Integration health

| Tool | Purpose |
|---|---|
| `cello_start_integration` | Questions to answer before you integrate |
| `cello_get_integration_status` | Health of the four integration components |
| `cello_get_events` | Latest events feed with per-field validation |

### Shared

| Tool | Purpose |
|---|---|
| `cello_get_recommendations` | Prioritized best-practice recommendations |
| `cello_search_documentation` | Search the Cello docs |

Most tools are read-only. Tools marked (write) need **Read and write** access and show a preview first; nothing changes until you confirm. Which tools you see depends on your Cello role. Full reference: https://docs.cello.so/mcp/tools

## Prerequisites

1. A Cello account.
2. MCP enabled for your account: an admin turns it on in the [Cello Portal](https://app.cello.so/mcp) under **My account -> MCP Server**.

## Access levels

When you connect, the consent screen asks for **Read only** (default) or **Read and write**. Write access lets the assistant approve or decline partner applications and create, change or delete campaigns. To upgrade later, disconnect, reconnect and choose **Read and write**.

## Configuration

### Claude (desktop or web)

1. Go to **Settings -> Connectors -> Add custom connector**.
2. Name: `Cello`. Remote MCP server URL: `https://mcp.cello.so/mcp`.
3. Click **Add**, then **Connect**, and sign in to Cello.

On Team, Enterprise and Edu plans an admin may need to add Cello as an organization connector first.

### GitHub Copilot in VS Code

Install Cello from the MCP server gallery in VS Code, or add it to `.vscode/mcp.json` in your workspace (or run **MCP: Add Server** from the Command Palette):

```json
{
  "servers": {
    "Cello": {
      "type": "http",
      "url": "https://mcp.cello.so/mcp"
    }
  }
}
```

Start the server. VS Code opens a browser window to sign in to Cello and authorize access. Then open Copilot Chat in **Agent** mode and the Cello tools are available.

### Copilot coding agent

In your repository go to **Settings -> Copilot -> Coding agent -> MCP configuration** and add:

```json
{
  "mcpServers": {
    "cello": {
      "type": "http",
      "url": "https://mcp.cello.so/mcp",
      "tools": ["*"]
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http Cello https://mcp.cello.so/mcp
```

Then run `/mcp`, select **Cello** and choose **Authenticate**.

### Cursor

Click **Cursor** on the MCP Server page in the Cello Portal, or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "Cello": {
      "url": "https://mcp.cello.so/mcp"
    }
  }
}
```

### Other MCP clients

Add a remote (Streamable HTTP) server with the URL `https://mcp.cello.so/mcp` and OAuth authentication. Setup guides for Windsurf, Lovable and more: https://docs.cello.so/mcp/connect

## Usage

Example prompts:

- "Use Cello to check my integration status."
- "Add Cello referral tracking to this app."
- "Why are my signups not being attributed to referrers?"
- "Show me the latest events Cello received and flag any missing fields."
- "How is our referral program doing compared to industry benchmarks?"
- "Who are our top 10 referrers by net new ARR?"
- "What should we improve to get more referrers sharing?"
- "Who applied to become a partner this week?"
- "Create a user referral campaign called Host Jane Doe that pays 20% of revenue, capped at 500."

More prompts: [developers](https://docs.cello.so/mcp/developers/prompts), [growth](https://docs.cello.so/mcp/growth/prompts)

## Troubleshooting

| Issue | Solution |
|---|---|
| Tools return authentication errors | Disconnect and reconnect the server. Check that MCP is enabled under **My account -> MCP Server** in the portal. |
| You don't see the tools you expect | Available tools depend on your Cello role. Contact your Customer Success Manager. |
| Can't approve or decline partner applications | Reconnect and choose **Read and write**. Needs the Admin, Growth Manager or Developer role. |
| Can't create, change or delete campaigns | These tools are in beta and off until Cello enables them for your product. Then reconnect with **Read and write**. |
| `cello_get_integration_status` shows `notConnected` | Follow the integration guide for that component; ask `cello_search_documentation` for the setup docs. |
| Validation warnings on events | Use `cello_get_events` to see which fields fail. |
| Data looks stale | Most data is live. Statuses can take up to 10 minutes to update; CRM-based recommendations may lag a bit. |

## Support

- Documentation: https://docs.cello.so
- Email: [support@cello.so](mailto:support@cello.so)
