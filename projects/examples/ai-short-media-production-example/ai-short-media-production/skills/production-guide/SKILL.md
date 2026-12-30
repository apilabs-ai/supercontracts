# AI Short Media Production

Use this guidance when helping a person configure or understand this project. The skill is for an external AI assistant; the SuperContracts runner executes the YAML without reading this file.

## Purpose

This project automates one short media job. OpenAI researches the topic and writes a fal.ai prompt. The job is logged in Google Sheets. Slack is notified. fal.ai generates the image. After the fal.ai webhook arrives, the same parent run saves the image to Google Drive, updates the Sheet row, and posts the Drive link to Slack.

## Webhook model

This project uses `continuation_mode: resume_original`. The fal.ai callback resumes the paused parent run. Do not activate a fal webhook automation in this project.

For the other webhook pattern, use [AI Short Media (Linked Webhook)](../../../../ai-short-media-linked-webhook-example/README.md). That project starts a separate webhook run after fal.ai finishes.

## Before a run

- Replace every Auth Vault, webhook, spreadsheet, Drive folder, and Slack channel placeholder.
- Use a dedicated test spreadsheet and Drive folder. Each run writes the header row and appends a new job row.
- Connect Slack and map the signed-in ApiLabs user so the fal.ai approval request can be delivered.
- fal.ai generation spends provider credit. Run this only when that spend is intended.

## Nesting rule

Only the parent `media-production.yaml` may use `action: run_contract`. Each called YAML is a leaf and must not call another contract.
