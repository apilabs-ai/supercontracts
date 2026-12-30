# Automate short media generation: finish in a separate fal.ai webhook run

This project automates one short media job from research through a saved Drive file. It uses OpenAI to research the topic and write a fal.ai prompt, Google Sheets to log the job, Slack to notify and approve, fal.ai to generate the image, a fal.ai webhook to report completion, and Google Drive to store the result.

The webhook pattern in this project is a **linked webhook workflow**. The manual parent stops after fal.ai is submitted. When fal.ai finishes, the webhook starts `complete-fal-media.yaml`, which saves the image, updates the original Sheet row, and notifies Slack. To keep the **same parent run** open until that finish work is done, use [AI Short Media Production](../ai-short-media-production-example/README.md).

These contracts call paid and write-capable services. Use test accounts, a dedicated spreadsheet, and a dedicated Drive folder. fal.ai generation spends provider credit.

## What the project does

| In order | Service | What happens |
| --- | --- | --- |
| 1. Research | OpenAI | Researches the sample topic and writes one fal.ai image prompt. |
| 2. Log the job | Google Sheets | Writes the header row, then appends a new job row. |
| 3. Notify | Slack | Posts that a fal.ai submission is ready for approval. |
| 4. Submit | fal.ai | Waits for SuperContract approval, then queues image generation. |
| 5. Record submit | Google Sheets | Updates the same row to `submitted` with the fal.ai request ID. |
| 6. Finish | fal.ai webhook | Starts a separate `complete-fal-media.yaml` run. |
| 7. Save or fail | Google Drive, Sheets, Slack | On `OK`, the image is saved and the original row is completed. On `ERROR`, the row is marked failed and Slack is notified. |

The sample topic is a short educational visual about how a solar eclipse happens. You can change that topic in `research-and-draft.yaml`, `append-production-row.yaml`, `update-sheet.yaml`, `submit-to-fal.yaml`, and the Slack notify text in `media-production.yaml`.

## How this webhook model works

`submit-to-fal.yaml` uses `webhook_operation` with `continuation_mode: linked_workflow`. It stores the fal.ai request ID and non-secret context such as `sheet_row`. `callback_workflow_arn` names the `complete-fal-media.yaml` file in this same project.

`complete-fal-media.yaml` is a webhook parent. After you activate it, a verified fal.ai callback starts a new project run. That run reads `event.correlation.context` to find the original Sheet row.

Importing the project does not activate the webhook. Activate `complete-fal-media.yaml` in the Automations tab after import, using `delivery_mode: uncorrelated`.

## Before you start

1. Create Auth Vault profiles and copy each `arn:apilabs:secret:...` value:
   - OpenAI API key for `research-and-draft.yaml`
   - Google OAuth profile with Sheets and Drive access for `append-production-row.yaml`, `update-sheet.yaml`, and `save-to-drive.yaml`
   - fal.ai API key for `submit-to-fal.yaml`
   - Slack OAuth profile with `chat:write` for `notify-slack.yaml`
2. Create one fal.ai webhook connection in Webhook integrations. Copy its `arn:apilabs:webhook:...` ARN. Reuse that same connection; do not create a second fal.ai webhook for this project.
3. Create a Google spreadsheet with a `Sheet1` tab, and a Drive folder. Copy the spreadsheet ID and folder ID.
4. Invite the Slack app to a channel and copy that channel ID.
5. Connect Slack in Profile → Integrations and map your ApiLabs user to your Slack account so the approval request can be delivered.
6. Replace every placeholder below before importing. Keep raw tokens out of the YAML and this repository.

| Placeholder | Replace with |
| --- | --- |
| `REPLACE_WITH_OPENAI_AUTH_VAULT_SECRET_ARN` | OpenAI Auth Vault ARN |
| `REPLACE_WITH_GOOGLE_AUTH_VAULT_SECRET_ARN` | Google Auth Vault ARN |
| `REPLACE_WITH_FAL_AUTH_VAULT_SECRET_ARN` | fal.ai Auth Vault ARN |
| `REPLACE_WITH_SLACK_AUTH_VAULT_SECRET_ARN` | Slack Auth Vault ARN |
| `REPLACE_WITH_FAL_WEBHOOK_ID` | fal.ai webhook ID from the webhook ARN |
| `REPLACE_WITH_GOOGLE_SPREADSHEET_ID` | Spreadsheet ID |
| `REPLACE_WITH_GOOGLE_DRIVE_FOLDER_ID` | Drive folder ID |
| `REPLACE_WITH_SLACK_CHANNEL_ID` | Slack channel ID |
| `REPLACE_WITH_COMPLETE_FAL_MEDIA_FILE_ID` | File ID of this project's `complete-fal-media.yaml` after import |

The callback file ARN is not known until the project is imported. You can import first, copy the new file ARN from the project package, put it in `submit-to-fal.yaml`, and save that YAML. Then activate the webhook.

## Import the project

```text
ai-short-media-linked-webhook-example/
├── README.md                                    this guide
└── ai-short-media-linked-webhook/               choose this folder in Import folder
    ├── project.json
    ├── skills/linked-webhook-guide/SKILL.md
    └── supercontracts/
        ├── media-production.yaml                default parent
        ├── research-and-draft.yaml
        ├── append-production-row.yaml
        ├── notify-slack.yaml
        ├── submit-to-fal.yaml
        ├── update-sheet.yaml
        ├── save-to-drive.yaml
        └── complete-fal-media.yaml              webhook parent
```

After replacing the Auth Vault, webhook, spreadsheet, Drive, and Slack placeholders, open **SuperContracts → Run Project → Import folder** and choose the inner `ai-short-media-linked-webhook` folder. Confirm the project shows **ready** and `media-production.yaml` is selected.

## Activate the webhook and run

1. Open the imported project package and copy the file ARN of `complete-fal-media.yaml`.
2. Put that ARN in `submit-to-fal.yaml` as `callback_workflow_arn`, replacing `arn:apilabs:file:REPLACE_WITH_COMPLETE_FAL_MEDIA_FILE_ID`.
3. Open the **Automations** tab and activate `complete-fal-media.yaml`.
4. Select `media-production.yaml` and choose **Run Project**.
5. Approve the fal.ai submission when Slack or the SuperContracts approval request arrives.
6. Wait for fal.ai to finish. The parent run ends after the Sheet is marked `submitted`. Completion appears as a separate webhook-triggered run.

| Result | What to check |
| --- | --- |
| OpenAI | A `media_prompt` value in the research child. |
| Sheet after append | Header row `topic`, `media_prompt`, `status`, `request_id`, `drive_url`, `drive_file_id`, `fal_status`, `error`, plus a `queued` job row. |
| Slack | `"ok": true` in the notify child. HTTP `200` alone is not enough. |
| fal.ai submit | A `request_id`, after approval. |
| Parent run | Ends after submit is recorded. Drive work is not part of this parent. |
| Webhook run | On `OK`, a Drive file ID and URL, a completed Sheet row, and a Slack message with the Drive link. On `ERROR`, a failed Sheet row and a Slack failure message. |

Each run writes `Sheet1!A1:H1` again and appends another job row. The webhook completion updates the original `sheet_row` saved in correlation context.

If a child fails, inspect that child before running the parent again. A second run can create another Sheet row, Slack message, approval request, and fal.ai job.

## Other way to use the fal.ai webhook

[AI Short Media Production](../ai-short-media-production-example/README.md) uses the same services and the same first half of the flow. After fal.ai finishes, that project resumes the original parent run and completes Drive, Sheet, and Slack work in that same run. It does not activate `complete-fal-media.yaml`.

## If something goes wrong

| Result | Check first |
| --- | --- |
| OpenAI `401` | The OpenAI Auth Vault profile and API key. |
| Sheets or Drive permission error | The Google profile, spreadsheet ID, folder ID, and sharing. |
| Slack HTTP `200` with `"ok": false` | The Slack profile, `chat:write` scope, and app membership in the channel. |
| Approval never arrives | Slack connection and the signed-in user's Slack mapping. |
| fal.ai submit fails | The fal.ai Auth Vault profile and remaining provider credit. |
| Parent finishes, but no completion run | `callback_workflow_arn`, webhook activation, and `uncorrelated` delivery. |
| Completion run cannot find the Sheet row | Correlation context from the original submit, including `sheet_row`. |
