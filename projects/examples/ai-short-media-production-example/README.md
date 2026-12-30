# Automate short media generation: resume the same run after the fal.ai webhook

This project automates one short media job from research through a saved Drive file. It uses OpenAI to research the topic and write a fal.ai prompt, Google Sheets to log the job, Slack to notify and approve, fal.ai to generate the image, a fal.ai webhook to report completion, and Google Drive to store the result.

The webhook pattern in this project is **resume the original run**. After fal.ai finishes, the same parent run continues and completes Drive, Sheet, and Slack work. To finish that work in a **separate webhook-triggered run** instead, use [AI Short Media (Linked Webhook)](../ai-short-media-linked-webhook-example/README.md).

These contracts call paid and write-capable services. Use test accounts, a dedicated spreadsheet, and a dedicated Drive folder. fal.ai generation spends provider credit.

## What the project does

| In order | Service | What happens |
| --- | --- | --- |
| 1. Research | OpenAI | Researches the sample topic and writes one fal.ai image prompt. |
| 2. Log the job | Google Sheets | Writes the header row, then appends a new job row. |
| 3. Notify | Slack | Posts that a fal.ai submission is ready for approval. |
| 4. Submit | fal.ai | Waits for SuperContract approval, then queues image generation. |
| 5. Record submit | Google Sheets | Updates the same row to `submitted` with the fal.ai request ID. |
| 6. Wait | fal.ai webhook | The parent run pauses until fal.ai calls back. |
| 7. Save | Google Drive | The resumed parent uploads the completed image. |
| 8. Complete | Google Sheets and Slack | The same row is marked `completed`, and Slack receives the Drive link. |

The sample topic is a short educational visual about how a solar eclipse happens. You can change that topic in `research-and-draft.yaml`, `append-production-row.yaml`, `update-sheet.yaml`, `submit-to-fal.yaml`, and the Slack notify text in `media-production.yaml`.

## How this webhook model works

`submit-to-fal.yaml` uses `webhook_operation` with `continuation_mode: resume_original`. ApiLabs stores the fal.ai request ID, pauses the parent run, and resumes the remaining parent steps when the verified callback arrives. Those later steps read `{webhook.response.body...}` from that callback.

Do not activate a fal.ai webhook automation in this project. Activation belongs to the [linked-webhook example](../ai-short-media-linked-webhook-example/README.md).

This example continues a successful image callback. A fal.ai `ERROR` callback can fail the resumed Drive step because that step expects an image URL.

## Before you start

1. Create Auth Vault profiles and copy each `arn:apilabs:secret:...` value:
   - OpenAI API key for `research-and-draft.yaml`
   - Google OAuth profile with Sheets and Drive access for `append-production-row.yaml`, `update-sheet.yaml`, and `save-to-drive.yaml`
   - fal.ai API key for `submit-to-fal.yaml`
   - Slack OAuth profile with `chat:write` for `notify-slack.yaml`
2. Create one fal.ai webhook connection in Webhook integrations. Copy its `arn:apilabs:webhook:...` ARN. The same connection can be reused later by the linked-webhook example.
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

## Import the project

```text
ai-short-media-production-example/
├── README.md                                 this guide
└── ai-short-media-production/                choose this folder in Import folder
    ├── project.json
    ├── skills/production-guide/SKILL.md
    └── supercontracts/
        ├── media-production.yaml             default parent
        ├── research-and-draft.yaml
        ├── append-production-row.yaml
        ├── notify-slack.yaml
        ├── submit-to-fal.yaml
        ├── update-sheet.yaml
        └── save-to-drive.yaml
```

After replacing the placeholders, open **SuperContracts → Run Project → Import folder** and choose the inner `ai-short-media-production` folder. Confirm the project shows **ready** and `media-production.yaml` is selected. Importing the project does not activate a webhook.

## Run the project

1. Select `media-production.yaml` and choose **Run Project**.
2. Approve the fal.ai submission when Slack or the SuperContracts approval request arrives.
3. Wait for fal.ai to finish. The parent stays in a waiting state until the webhook resumes it.
4. Open **Response** or **Results**. The parent run links to the research, Sheet, Slack, fal.ai, and Drive child results.

| Result | What to check |
| --- | --- |
| OpenAI | A `media_prompt` value in the research child. |
| Sheet after append | Header row `topic`, `media_prompt`, `status`, `request_id`, `drive_url`, `drive_file_id`, `fal_status`, `error`, plus a `queued` job row. |
| Slack | `"ok": true` in the notify child. HTTP `200` alone is not enough. |
| fal.ai submit | A `request_id`, after approval. |
| Drive | A file ID and URL after the webhook resumes the parent. |
| Sheet after completion | The original job row is `completed` and includes the Drive URL. |

Each run writes `Sheet1!A1:H1` again and appends another job row. Later updates PUT the saved `sheet_row` from the original append.

If a child fails, inspect that child before running the parent again. A second run can create another Sheet row, Slack message, approval request, and fal.ai job.

## Other way to use the fal.ai webhook

[AI Short Media (Linked Webhook)](../ai-short-media-linked-webhook-example/README.md) uses the same services and the same first half of the flow. After submit, that parent stops. The fal.ai webhook then starts `complete-fal-media.yaml`, which saves the image, updates the original Sheet row from saved correlation, and notifies Slack.

## If something goes wrong

| Result | Check first |
| --- | --- |
| OpenAI `401` | The OpenAI Auth Vault profile and API key. |
| Sheets or Drive permission error | The Google profile, spreadsheet ID, folder ID, and sharing. |
| Slack HTTP `200` with `"ok": false` | The Slack profile, `chat:write` scope, and app membership in the channel. |
| Approval never arrives | Slack connection and the signed-in user's Slack mapping. |
| fal.ai submit fails | The fal.ai Auth Vault profile and remaining provider credit. |
| Parent stays waiting | The fal.ai webhook ARN, public receive URL, and callback delivery. |
| Resume fails on the Drive step | The callback status and whether `payload.images.0.url` is present. |
