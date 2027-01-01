<p align="center">
  <img src=".github/warmerly-icon.png" alt="Warmerly" width="96" height="96">
</p>

<h1 align="center">Warmerly MCP server</h1>

<p align="center">
  Ask ChatGPT, Claude, Cursor or another AI app to check your mailboxes, build cold email campaigns and help with replies.<br>
  <a href="https://warmerly.com/ai">Website</a> ·
  <a href="https://warmerly.com/docs/ai">Docs</a> ·
  <a href="https://warmerly.com/docs/v2">API reference</a>
</p>

<p align="center">
  <img src="docs/readme/overview.webp" alt="The Warmerly dashboard overview with demo data: inbox placement, delivered, replies and emails sent per day" width="100%">
</p>
<p align="center"><sub>The Warmerly dashboard with demo data, from <a href="https://warmerly.com">warmerly.com</a></sub></p>

Your app connects to one of these two addresses:

```text
Sign in:       https://my.warmerly.com/api/v2/mcp
With a key:    https://api.warmerly.com/mcp
```

<p align="center">
  <a href="https://cursor.com/en/install-mcp?name=warmerly&config=eyJ1cmwiOiJodHRwczovL215Lndhcm1lcmx5LmNvbS9hcGkvdjIvbWNwIn0%3D"><img alt="Add to Cursor" src="https://cursor.com/deeplink/mcp-install-dark.svg" height="32"></a>
</p>

A remote [Model Context Protocol](https://modelcontextprotocol.io) server (streamable HTTP, OAuth 2.1),
hosted by Warmerly. This repo holds the setup for each app. It's included in every Warmerly plan and in
the 7-day trial.

These addresses are for the new dashboard at [my.warmerly.com](https://my.warmerly.com). If you sign in
at old.warmerly.com, see [Still on the old dashboard?](#still-on-the-old-dashboard)

## What you can ask

- "Which of my mailboxes need attention, and why?"
- "Build a two-step campaign for my Leeds dentists list and check it is ready."
- "Check SPF, DKIM, DMARC and MX for acme.com and tell me what to fix."
- "Show me the replies that need an answer and suggest what to say to each."
- "Pause every campaign that has too many bounces."

## Sign in

Add the sign-in address to your app. It opens Warmerly: sign in and press **Allow**. No key to copy.

<details open>
<summary><b>ChatGPT</b></summary>

On the web, on Business, Enterprise and Edu plans. An admin may have to add it or let you.

1. Open [chatgpt.com/plugins](https://chatgpt.com/plugins), press the plus button, then **Add custom MCP server**.
2. Name it Warmerly, paste the sign-in address as the **Server URL** and choose **OAuth**.
3. Tick **I understand and want to continue**, then press **Create as a plugin**.
4. Sign in to Warmerly and press **Allow**. Install the plugin and start a new chat.
</details>

<details open>
<summary><b>Claude (claude.ai and the desktop app)</b></summary>

1. Open [claude.ai/customize/connectors](https://claude.ai/customize/connectors), press **Add**, then **Add custom connector**.
2. Paste the sign-in address and press **Continue**. Check the sign-in method says **OAuth**, then press **Add**.
3. Sign in to Warmerly and press **Allow**.

On Team and Enterprise plans, an owner adds it first.
</details>

<details>
<summary><b>Cursor</b></summary>

Use the button above, or put this in `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "warmerly": { "url": "https://my.warmerly.com/api/v2/mcp" }
  }
}
```

Then find Warmerly in the app's list of MCP servers and sign in.
</details>

<details>
<summary><b>Gemini CLI</b></summary>

Since 18 June 2026, Google keeps Gemini CLI for Gemini Code Assist Standard and Enterprise licences and
paid API keys. It no longer works with a free personal account, Google AI Pro or Google AI Ultra.

Install the [extension](https://github.com/tsvtnv/gemini-extension), or add just the server:

```bash
gemini mcp add --transport http --scope user warmerly https://my.warmerly.com/api/v2/mcp
```

Start `gemini` and type `/mcp auth warmerly`.
</details>

<details>
<summary><b>Apps that only run local (stdio) servers</b></summary>

Bridge with [mcp-remote](https://github.com/geelen/mcp-remote):

```json
{
  "mcpServers": {
    "warmerly": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://my.warmerly.com/api/v2/mcp"]
    }
  }
}
```
</details>

## Use a key

Use a key when you can't sign in from a browser, or when you want an app to do less than you can.

An owner or admin makes the key in Warmerly, under [API and MCP](https://my.warmerly.com/app/api).
Choose the least it needs: **Read only**, **Read and change**, or **Read, change and send**.
[More about keys](https://warmerly.com/help/use-the-api). Save it in an environment variable called
`WARMERLY_API_KEY`, and never put it in a file you share.

<details open>
<summary><b>Claude Code</b></summary>

```bash
claude mcp add --transport http warmerly https://api.warmerly.com/mcp --header "Authorization: Bearer $WARMERLY_API_KEY"
```

This saves the key in your Claude Code settings on this computer. In PowerShell, write
`$env:WARMERLY_API_KEY` instead of `$WARMERLY_API_KEY`.

To sign in instead, use `claude mcp add --transport http warmerly https://my.warmerly.com/api/v2/mcp`, then run
`/mcp` inside Claude Code. The [Claude plugin](https://github.com/tsvtnv/claude-plugin) does this for you
and adds three skills.
</details>

<details>
<summary><b>OpenAI Codex CLI</b></summary>

```bash
codex mcp add warmerly --url https://api.warmerly.com/mcp --bearer-token-env-var WARMERLY_API_KEY
```

To sign in instead:

```bash
codex mcp add warmerly --url https://my.warmerly.com/api/v2/mcp
codex mcp login warmerly
```
</details>

<details>
<summary><b>VS Code (GitHub Copilot)</b></summary>

Put this in `~/.copilot/mcp-config.json` (all projects) or `.mcp.json` (one project):

```json
{
  "mcpServers": {
    "warmerly": {
      "type": "http",
      "url": "https://api.warmerly.com/mcp",
      "headers": { "Authorization": "Bearer ${WARMERLY_API_KEY}" },
      "tools": ["*"]
    }
  }
}
```
</details>

<details>
<summary><b>Windsurf</b></summary>

Open the MCP config file from the MCP settings panel (`mcp_config.json`):

```json
{
  "mcpServers": {
    "warmerly": {
      "serverUrl": "https://api.warmerly.com/mcp",
      "headers": { "Authorization": "Bearer ${env:WARMERLY_API_KEY}" }
    }
  }
}
```
</details>

<details>
<summary><b>Cline</b></summary>

In **MCP Servers**, open **Configure**, then **Configure MCP Servers**. Put your key in place of YOUR_KEY:

```json
{
  "mcpServers": {
    "warmerly": {
      "type": "streamableHttp",
      "url": "https://api.warmerly.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```
</details>

## Tools

Every call in the [API reference](https://warmerly.com/docs/v2) is a tool, with its name shown under it.
These are the ones you'll use most:

| Area | Tools |
| --- | --- |
| Start here | `get_summary`, `list_workspaces`, `get_usage`, `search_help`, `get_help_article` |
| Mailboxes and warm-up | `list_mailboxes`, `get_mailbox_health`, `get_mailbox_stats`, `update_mailbox`, `pause_mailbox`, `start_warmup`, `update_warmup_settings` |
| Deliverability | `run_domain_check`, `list_domains`, `check_domain`, `get_dns_records`, `get_blacklist_status` |
| Leads | `search_lead_database`, `count_lead_database`, `list_lead_lists`, `add_leads`, `find_email`, `verify_email`, `add_do_not_contact` |
| Campaigns | `create_campaign`, `set_campaign_steps`, `set_campaign_senders`, `set_campaign_schedule`, `add_campaign_leads`, `check_campaign`, `launch_campaign`, `pause_campaign`, `resume_campaign`, `get_campaign_stats` |
| Inbox | `list_threads`, `get_thread`, `search_inbox`, `reply_to_thread`, `update_thread` |

## What it asks first

Launching, resuming or stopping a campaign, sending from the Inbox and most deleting take two steps.
Warmerly first answers with a summary of what will happen, and nothing is done until the app confirms,
within 10 minutes. Some AI apps can confirm without asking you, so leave that setting off if you want to
decide each time.

- It never gets more than your own role allows. For a viewer, it can only look.
- Signing in connects every workspace you belong to. A key made in Warmerly works in one workspace.
- An app you signed in to can't change your plan, manage your team or keys, export leads or take leads
  from the lead database. It can search the lead database; you take the leads in Warmerly.
- Your plan's allowances, each mailbox's daily limit and your do-not-contact list still apply.
- Each app or key can make 120 calls a minute.

To disconnect every app you signed in to, open **Settings**, then **Sign-in and security**, and press
**Disconnect all**. To stop a key, delete it under **API and MCP**.

## Still on the old dashboard?

If you sign in at [old.warmerly.com](https://old.warmerly.com), keep using the old address until your
workspace moves:

```text
https://app.warmerly.com/api/mcp
```

If it's already connected, there is nothing to change. The setup steps and tool names for it are in the
[old version of this page](https://github.com/tsvtnv/mcp/tree/old-dashboard). On the old address, an
AI app can't launch or resume a campaign: you do that yourself.

**When your workspace moves**, remove Warmerly from your AI app and add it again with the new address. The
tools have different names, and keys from the old dashboard don't work on the new one. Here is
[what changes when you move](https://warmerly.com/help/what-changed-in-the-new-dashboard).

## Registry

Warmerly is in the [official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.warmerly)
as `com.warmerly/warmerly`. If the address there is different from the one at the top of this page, use the
one on this page.

## Help and privacy

[Get help](https://warmerly.com/help/manage-connected-ai-apps) · support@warmerly.com ·
[Privacy policy](https://warmerly.com/privacy) · [Terms](https://warmerly.com/terms)
