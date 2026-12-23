# Upstate for Claude Code and Codex

Connects your coding agent to [Upstate](https://upstate.cloud) to read deployment
receipts, app health and alerts, and investigate production evidence. Access is
read-only.

## Install

### Claude Code

In Claude Code:

```
/plugin marketplace add Upstate-run/claude-plugin
/plugin install upstate@upstate
```

Then run `/mcp`, choose **upstate**, and sign in.

### Codex

From your terminal:

```sh
codex plugin marketplace add Upstate-run/claude-plugin
codex plugin add upstate@upstate
```

Complete the Upstate sign-in in your browser when prompted. Start a new Codex
session after installation to load the skills and tools.

In the ChatGPT desktop app, add the Upstate marketplace using the CLI's first
command, restart the app, and open the Plugins Directory. Select the Upstate
marketplace and install the plugin. Connect Upstate when asked.

Both clients discover browser OAuth from the hosted MCP endpoint. Pick the accounts
the connection may read. No token is pasted.

#### Already connected Upstate directly to Codex?

Codex CLI 0.177.4 gives a standalone MCP server named `upstate` priority over the
plugin's server. This can happen after `codex mcp add` or `upstate agents install`
and can hide the plugin connection even when the standalone entry is disabled.

To use the plugin instead:

1. Find the standalone `[mcp_servers.upstate]` entry in your Codex configuration,
   usually `~/.codex/config.toml` or your trusted repository's `.codex/config.toml`.
2. Make a private backup of that file. If the entry's URL is exactly
   `https://upstate.cloud/mcp`, remove just that entry and its nested settings.
   Keep all other server entries and plugin settings.
3. Leave your OAuth login in place and avoid `codex mcp logout`. Open a new Codex
   session, check the connection with `/mcp`, and sign in again if prompted.

## What you get

- The Upstate MCP server (`https://upstate.cloud/mcp`).
- `verify-deploy`: identify the deployment receipt, wait for it and report its verdict honestly.
- `investigate-alert`: read open alerts, events and receipts and report what is known.
- `deploy-app`: deploy an app to a server you already have with Kamal and wait for the receipt. It runs `upstate` and `kamal` on your computer and asks before changing your server.
- `fix-error`: take one error from Upstate, fix it in your repository at the version that ran, and check after the deploy whether it was seen again. It asks before opening a pull request.

Try asking "Verify the deploy that just finished", "Investigate this alert." or "Fix the newest error."

Docs: https://upstate.cloud/docs/coding-agents
