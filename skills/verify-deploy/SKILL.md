---
name: verify-deploy
description: Verify a production deployment with Upstate. Use after a deploy finishes, or when asked whether a release worked, to wait for the deployment receipt and report its verdict honestly.
---

# Verify a deploy

Use the Upstate MCP tools. They are read-only: they never deploy, roll back or change production.

1. Call `list_accounts`, then `list_apps`, to pick the project and environment. If more than one matches, ask the user which one.
2. Call `wait_for_deployment_receipt`. Each call holds for at most 25 seconds. While `done` is false, call it again with `timeout_seconds` set to `remaining_seconds`. The total budget defaults to 300 seconds and is at most 600.
3. Report the receipt status in plain words:
   - `verified` is the only status that means the deployment was independently confirmed.
   - `needs_attention`, `incomplete`, `verifying` and `superseded` are not success. Say so, and include the receipt's explanation and every attention item.
4. A receipt confirms the deployment and the observed runtime, not application behavior. Do not say the app "works" or is "healthy" because a receipt is verified.
5. Receipts contain independent observations. Do not claim a before/after difference caused a problem or a fix.
6. If the receipt is not `verified`, or it is older, call `get_investigation_context` with its `public_id`. It says whether a newer verified deployment replaced it, whether its servers are still reporting, and what is unknown.
7. If the user wants more, call `get_app_health` or `compare_deployments` and report what they return, with the same care.

Do not roll back or change production unless the user explicitly asks for it.
