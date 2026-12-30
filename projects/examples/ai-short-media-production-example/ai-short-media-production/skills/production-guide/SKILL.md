# AI Short Media Production

Use this guidance when helping a person configure or understand this project. The skill is for an external AI assistant; the SuperContracts runner executes the YAML without reading this file.

## Purpose

This project automates one short media job. OpenAI researches the topic and writes a fal.ai prompt. The job is logged in Google Sheets. Slack is notified. fal.ai generates the image. After the fal.ai webhook arrives, the same parent run saves the image to Google Drive, updates the Sheet row, and posts the Drive link to Slack.

## Webhook model

This project uses `continuation_mode: resume_original`. The fal.ai callback resumes the paused parent run. Do not activate a fal webhook automation in this project.

A waiting submit step usually means fal.ai approval is still pending. A paused parent after submit usually means the run is waiting for the fal.ai webhook. Treat those as in-progress states, not failures.

## Before a run

- Replace every Auth Vault, webhook, spreadsheet, Drive folder, and Slack channel placeholder.
- Use a dedicated test spreadsheet and Drive folder. Each run writes the header row and appends a new job row.
- Connect Slack and map the signed-in ApiLabs user so the fal.ai approval request can be delivered.
- fal.ai generation spends provider credit. Run this only when that spend is intended.

## Reading the result

- OpenAI succeeded when the research child returns a `media_prompt`.
- After append, expect header row `topic`, `media_prompt`, `status`, `request_id`, `drive_url`, `drive_file_id`, `fal_status`, `error`, plus a `queued` job row.
- Slack success is `"ok": true`. HTTP `200` alone is not enough.
- After approval, fal.ai submit succeeded when a `request_id` is present and the same Sheet row is `submitted`.
- The job is complete only after the resumed parent writes a Drive file ID and URL and marks the original Sheet row `completed` with that Drive URL. A submitted parent without those later results is still in progress.
- If a child fails, inspect that child before running the parent again. A second run can create another Sheet row, Slack message, approval request, and fal.ai job.

## Nesting rule

Only the parent `media-production.yaml` may use `action: run_contract`. Each called YAML is a leaf and must not call another contract.
