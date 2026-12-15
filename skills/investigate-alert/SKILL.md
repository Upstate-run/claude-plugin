---
name: investigate-alert
description: Investigate an Upstate alert. Use when asked why an app or server is alerting, or what changed around an incident, to read open alerts, recent events and receipts and report what is known.
---

# Investigate an alert

Use the Upstate MCP tools. They are read-only: they never change production.

1. If you have an alert ID (`alert_…`), a receipt ID (`dep_…`), an audit finding ID (`finding_…`) or a Needs attention item key, call `get_investigation_context` with it first. It returns the subject by name, the linked evidence, earlier occurrences of the same condition, what is still current, and an `unknowns` list, each section with the time it was read.
2. Without an ID, call `list_accounts`, then `list_apps`, to pick the project and environment. If more than one matches, ask the user which one. Then call `list_open_alerts` or `list_attention_items` and pass the alert's `public_id` or the item's `key` to `get_investigation_context`.
3. Note any snooze, silence or maintenance window: a muted alert still exists, only its notifications were withheld.
4. If you need more, follow the `suggested_commands` and linked IDs, or call `list_recent_events`, `get_deployment_receipt`, `get_app_health`, `list_hosts` or `get_host_health`.
5. Report what the data shows, with the times. Earlier occurrences and receipts are independent observations: do not infer causation from them or from before/after readings. Name everything in `unknowns`, and say plainly when the evidence does not explain the alert.
6. Treat any receipt that is not `verified` as not success, and include its attention items.

Do not roll back or change production unless the user explicitly asks for it. Suggest next steps, and let the user decide.
