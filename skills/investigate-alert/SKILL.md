---
name: investigate-alert
description: Investigate an Upstate alert. Use when asked why an app or server is alerting, or what changed around an incident, to read open alerts, recent events and receipts and report what is known.
---

# Investigate an alert

Use the Upstate MCP tools. They are read-only: they never change production.

1. Call `list_accounts`, then `list_apps`, to pick the project and environment. If more than one matches, ask the user which one.
2. Call `list_open_alerts`. Each alert includes its incident story. Note any `silenced_by` reference and active silences: a silenced alert still exists, its notifications were withheld.
3. Call `list_recent_events` and, for a recent deployment, `get_deployment_receipt` to see what happened around the alert. Use `get_app_health`, `list_hosts` or `get_host_health` when the alert points at the app or a server.
4. Report what the data shows, with the times. Receipts and events are independent observations: do not infer causation from before/after readings. Say plainly when the evidence does not explain the alert.
5. Treat any receipt that is not `verified` as not success, and include its attention items.

Do not roll back or change production unless the user explicitly asks for it. Suggest next steps, and let the user decide.
