# AI Short Media (Linked Webhook)

Use this guidance when helping a person configure or understand this project. The skill is for an external AI assistant; the SuperContracts runner executes the YAML without reading this file.

## Purpose

This project automates one short media job. OpenAI researches the topic and writes a fal.ai prompt. The job is logged in Google Sheets. Slack is notified. fal.ai generates the image. After the fal.ai webhook arrives, a separate webhook-triggered run saves the image to Google Drive, updates the original Sheet row, and posts the Drive link to Slack.

## Webhook model

This project uses `continuation_mode: linked_workflow`. The manual parent stops after submit. Activate `complete-fal-media.yaml` on the fal.ai webhook. After import, copy that file's `arn:apilabs:file:...` ARN into `submit-to-fal.yaml` as `callback_workflow_arn`.

A waiting submit step usually means fal.ai approval is still pending. Treat that as an in-progress state, not a failure. Parent success only means submit was recorded.

## Before a run

- Replace every Auth Vault, webhook, spreadsheet, Drive folder, Slack channel, and callback file ARN placeholder.
- Importing the project does not activate the webhook. Activate `complete-fal-media.yaml` in the Automations tab.
- Use a dedicated test spreadsheet and Drive folder. Each run writes the header row and appends a new job row.
- Connect Slack and map the signed-in ApiLabs user so the fal.ai approval request can be delivered.
- fal.ai generation spends provider credit. Run this only when that spend is intended.

## Reading the result

- OpenAI succeeded when the research child returns a `media_prompt`.
- After append, expect header row `topic`, `media_prompt`, `status`, `request_id`, `drive_url`, `drive_file_id`, `fal_status`, `error`, plus a `queued` job row.
- Slack success is `"ok": true`. HTTP `200` alone is not enough.
- After approval, fal.ai submit succeeded when a `request_id` is present and the same Sheet row is `submitted`. The parent ending there is expected. Drive work is not part of that parent run.
- Completion is the later webhook-triggered `complete-fal-media.yaml` run. On `OK`, expect a Drive file ID and URL, a `completed` original Sheet row, and a Slack message with the Drive link. On `ERROR`, expect a `failed` original Sheet row and a Slack failure message.
- If the parent finishes and no completion run appears, check `callback_workflow_arn`, webhook activation, and `uncorrelated` delivery. If a completion run cannot find the Sheet row, check the saved correlation context, including `sheet_row`.
- If a child fails, inspect that child before running the parent again. A second parent run can create another Sheet row, Slack message, approval request, and fal.ai job.

## Nesting rule

Only a parent may use `action: run_contract`. A child must be a leaf and must not call another contract. The manual parent and the webhook parent may each call leaf children.
