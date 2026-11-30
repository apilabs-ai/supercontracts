---
name: author-contract
description: Create or update a SuperContract while preserving Auth Vault and guardrail boundaries.
---

Use `list_contracts` before changing an existing contract. Load the selected contract with `get_contract`, then use `save_contract` only after the user has reviewed the intended YAML.

Never put raw provider access tokens, API keys, browser cookies, or approval tokens in generated YAML. Reference provider credentials by their apilabs-ai Auth Vault `secret_arn`. For a new action, prefer a narrow default-deny policy and a read-only or validate-only first run.

For webhook workflows, use `list_webhook_endpoints` to find an existing endpoint ARN for `trigger.webhook_arn`. `save_contract` only saves the YAML. Use `manage_workflow` with the saved `connection_id` to register or change lifecycle state when the user requests it; use `list_workflows` to inspect status. A webhook event starts an active workflow; `run_contract` does not activate it.

When saving a contract, clearly identify the target folder and whether the operation creates or updates a file.
