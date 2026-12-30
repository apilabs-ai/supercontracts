# AI Short Media (Linked Webhook)

Use this guidance when helping a person configure or understand this project. The skill is for an external AI assistant; the SuperContracts runner executes the YAML without reading this file.

## Purpose

This project automates one short media job. OpenAI researches the topic and writes a fal.ai prompt. The job is logged in Google Sheets. Slack is notified. fal.ai generates the image. After the fal.ai webhook arrives, a separate webhook-triggered run saves the image to Google Drive, updates the original Sheet row, and posts the Drive link to Slack.

## Webhook model

This project uses `continuation_mode: linked_workflow`. The manual parent stops after submit. Activate `complete-fal-media.yaml` on the fal.ai webhook. After import, copy that file's `arn:apilabs:file:...` ARN into `submit-to-fal.yaml` as `callback_workflow_arn`.

For the other webhook pattern, use [AI Short Media Production](../../../../ai-short-media-production-example/README.md). That project resumes the same parent run after fal.ai finishes.

## Before a run

- Replace every Auth Vault, webhook, spreadsheet, Drive folder, Slack channel, and callback file ARN placeholder.
- Importing the project does not activate the webhook. Activate `complete-fal-media.yaml` in the Automations tab.
- Use a dedicated test spreadsheet and Drive folder. Each run writes the header row and appends a new job row.
- Connect Slack and map the signed-in ApiLabs user so the fal.ai approval request can be delivered.
- fal.ai generation spends provider credit. Run this only when that spend is intended.

## Nesting rule

Only a parent may use `action: run_contract`. A child must be a leaf and must not call another contract. The manual parent and the webhook parent may each call leaf children.
