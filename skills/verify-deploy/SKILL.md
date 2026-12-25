---
name: verify-deploy
description: Verify a production deployment with Upstate. Use after a deploy finishes, or when asked whether a release worked, to wait for the deployment receipt and report its verdict honestly.
---

# Verify a deploy

Use the Upstate MCP tools. They are read-only: they never deploy, roll back or change production.

1. Call `list_accounts`, then `list_apps`, to pick the project and environment. If more than one matches, ask the user which one.
2. Identify the requested deployment's receipt before waiting. If the user supplied its `public_id`, call `get_deployment_receipt` and check that it matches the request. Otherwise use `list_deployment_receipts` for the selected project and environment, and match the requested version and deployment time when known. Use `get_latest_deployment_receipt` when the user asks specifically about the latest deployment. If several receipts could match, ask for the receipt ID. If there is no matching receipt, report missing evidence for the requested deployment.
3. Call `wait_for_deployment_receipt` with that receipt's `public_id` and the selected account. Each call holds for at most 25 seconds. While `done` is false, call it again with the same `public_id` and `timeout_seconds` set to `remaining_seconds`. The total budget defaults to 300 seconds and is at most 600. If the pinned receipt becomes unavailable, report that the evidence is unavailable.
4. Report the receipt ID, version, and status in plain words:
   - `verified` is the only status that means the deployment was independently confirmed.
   - `reported` means the deploy workflow reported that a deploy started or finished, and nothing independently checked it. The receipt's `explanation` says which. This is how a deploy without Kamal ends when the app has no watched group. A receipt of a watched group ends verified, needs_attention or incomplete; its `services` say what was replaced on which server. `reported` is not success: say what was reported and that it is not verified, and include the `explanation` and `next_action`.
   - `needs_attention`, `incomplete`, `verifying` and `superseded` are not success. Say so, and include the receipt's explanation and every attention item.
5. A verified receipt confirms the deployment and the observed runtime, not application behavior. Do not say the app "works" or is "healthy" because a receipt is verified.
6. Do not claim a before/after difference caused a problem or a fix.
7. If the receipt is not `verified`, or it is older, call `get_investigation_context` with its `public_id`. It says whether a newer verified deployment replaced it, whether its servers are still reporting, and what is unknown.
8. If the user wants more, call `get_app_health` or `compare_deployments` and report what they return, with the same care.

Do not roll back or change production unless the user explicitly asks for it.
