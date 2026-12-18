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

## What you get

- The Upstate MCP server (`https://upstate.cloud/mcp`).
- `verify-deploy`: identify the deployment receipt, wait for it and report its verdict honestly.
- `investigate-alert`: read open alerts, events and receipts and report what is known.

Try asking "Verify the deploy that just finished" or "Investigate this alert."

Docs: https://upstate.cloud/docs/coding-agents
