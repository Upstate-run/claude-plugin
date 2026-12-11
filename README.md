# Upstate for Claude Code

Connects Claude Code to [Upstate](https://upstate.cloud) so it can read deployment receipts, app health and alerts, and verify a deploy honestly. Access is read-only.

## Install

In Claude Code:

```
/plugin marketplace add Upstate-run/claude-plugin
/plugin install upstate@upstate
```

Then run `/mcp`, choose **upstate**, and sign in. Your browser opens; pick the accounts this connection may read. No token is pasted.

## What you get

- The Upstate MCP server (`https://upstate.cloud/mcp`).
- `verify-deploy`: wait for the deployment receipt and report its verdict honestly.
- `investigate-alert`: read open alerts, events and receipts and report what is known.

Try: "Are my apps healthy?" or "Verify the deploy that just finished."

Docs: https://upstate.cloud/docs/coding-agents
