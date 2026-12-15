---
name: employee-onboarding-guide
description: Explain the onboarding project, its setup requirements, and the limits of each invitation.
---

# Employee onboarding project

Use this guidance when helping a person configure or understand this project. The skill is for an external AI assistant; the SuperContracts runner executes the YAML without reading this file.

## Before a run

- Use a test employee and a test GitHub repository owned by a personal account or organization. A GitHub repository invitation is not the same as accepted access.
- Replace the four placeholder `secret_arn` values with Auth Vault ARNs. For Jira, use an API-key profile with header key `Authorization` and the complete value `Basic <base64(email:api-token)>`. The runner's HTTP action path does not have a `basic` auth type. The caller must be an Atlassian organization admin. Jira can return 201 when access is created or 200 when the user already has access; the child accepts either 2xx response.
- Replace `YOUR-JIRA-SITE` in `invite-jira-user.yaml` with the Jira Cloud site name. This child uses Jira's legacy compatibility create-user endpoint; confirm it works for the free Jira site before running the parent.
- The GitHub profile needs repository Administration write permission. This contract omits the `permission` field, so GitHub applies its default collaborator access; review that access before running.
- The Slack profile needs a bot token with `chat:write`; invite the app to the admin channel and supply that channel's ID. On Slack Free, `request-slack-invite.yaml` only posts a message asking an admin to invite the employee. It does not grant Slack access or wait for the admin.
- The Gmail profile must authorize the sender with `gmail.send`. Supply `gmail_raw_email` as an RFC 2822 MIME message encoded with base64url, including `To` and `Subject`. Send from an HR or IT mailbox, not the employee's mailbox. The email should say that Slack access follows a manual invitation.

## Reading the result

The parent runs Jira, GitHub, Slack request, and Gmail sequentially. Each child has its own run evidence. A passing GitHub step means the invitation API returned a 2xx status; it does not prove the employee accepted it. The child contract explicitly requires 2xx so a 401 or 422 fails. A passing Slack HTTP step means the request reached Slack; check `request_sent` is `true` to confirm the message was posted. It does not prove the invitation happened. Do not tell the employee all access is active based only on the parent result.

The Jira child exports `account_id`, and the GitHub child exports its HTTP status. The parent passes both to the Slack request. This demonstrates declared child outputs and input mapping.

Do not run the project until the user has filled real credentials, verified Jira's free-plan behavior, and supplied a test employee. Do not run it on behalf of the user merely to inspect the package.
