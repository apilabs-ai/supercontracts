# Run multiple contracts in one project: Employee onboarding

New to projects? You can start with the [read-only SQL project](../../README.md#optional-first-run-without-service-credentials), which needs no service credentials.

Use **Run Project** to carry out a series of related tasks across different services. This example takes one employee's details and runs Jira, GitHub, Slack, and Gmail contracts in order. It shows how one project can coordinate separate contracts while still letting you inspect each service's result.

The goal is to start a test employee's onboarding from one place. It is **not a fully automatic account setup**: the GitHub invitation may need acceptance, and someone must send the Slack workspace invitation manually.

## What the project does

| In order | Action | What it means for the employee |
| --- | --- | --- |
| 1. Jira | Requests Jira product access and records the returned account ID. | Check that the account has the intended access. |
| 2. GitHub | Requests write access to a test repository. | The employee may need to accept the invitation. |
| 3. Slack | Posts a request in an admin channel. | An admin or permitted member must invite the employee in Slack. |
| 4. Gmail | Sends a welcome email from an authorized mailbox. | The email can explain that Slack access is pending. |

Use a test employee and test repository first. Each service needs its own credential. If one contract fails, the project stops before starting later actions; actions already completed in other services are not undone.

## Before you start

1. Create four profiles in **Auth Vault**, one each for Jira, GitHub, Slack, and Gmail. Copy each profile's `arn:apilabs:secret:...` identifier. Replace the matching `REPLACE_WITH_*_AUTH_VAULT_SECRET_ARN` in the child YAML files before importing. Keep raw tokens out of the YAML and this repository.
2. **Jira:** Replace `YOUR-JIRA-SITE` in `invite-jira-user.yaml` with your Jira Cloud site. Use an **API Key** profile whose header key is `Authorization` and whose value is the complete `Basic <base64(email:API_token)>` string. The Atlassian caller needs organization admin permission.
3. **GitHub:** Use a test repository owned by your personal account or an organization. The contract sends no `permission` value, so GitHub grants its default **write** access. Only run it when you intend to give the employee write access. The token needs repository Administration write permission.
4. **Slack:** Use a bot token with `chat:write`, add the app to an admin channel, and copy that channel's ID. On Slack Free, the contract **only posts an admin request**. It does not send an invitation to the employee.
5. **Gmail:** Authorize the sender with `gmail.send`. Review the sender, recipient, subject, and text of the welcome email before running.

**Check the Slack child after a run.** Slack can return HTTP `200` with `"ok": false`; in that case the message was not posted even though the project may appear to have passed. Confirm the child response says `"ok": true` or `request_sent: true`.

## Import the project

```text
employee-onboarding-example/
├── README.md                              this guide
└── employee-onboarding/                   choose this folder in Import folder
    ├── project.json                       selects the default contract
    ├── skills/employee-onboarding-guide/SKILL.md
    └── supercontracts/
        ├── employee-onboarding.yaml       runs the full sequence
        ├── invite-jira-user.yaml
        ├── invite-github-collaborator.yaml
        ├── request-slack-invite.yaml
        └── send-onboarding-email.yaml
```

After replacing the credential placeholders and Jira site name, open **SuperContracts → Run Project → Import folder** and choose the **inner `employee-onboarding` folder**. The outer folder includes this README and is not the folder to import. Confirm the project shows **ready** and `employee-onboarding.yaml` is selected.

## Run one contract by itself

To see how a project can also hold independently runnable contracts, select `invite-github-collaborator.yaml` in **Contract to run**. Enter `github_username`, `github_owner`, and `github_repo` for a test user and repository. Choose **Run Project**. Only the GitHub child runs; the Jira, Slack, and Gmail contracts do not run. The selected contract overrides the default for this run and does not edit `project.json`.

The GitHub API call can grant the employee the repository's default write access. Review the child result and confirm the intended access. Other children can be selected individually too. For example, the Slack child requires a Jira account ID and GitHub invitation status; when run alone, you must provide those values yourself because the parent did not produce them.

If you also want to run the full onboarding sequence, use a different test employee or account to avoid repeating an invitation, Slack request, or welcome email.

## Run the full onboarding sequence

### Enter the run values

The Run Project form asks for these values. The examples below are illustrative; replace them with your test accounts and repository.

| Field | Example or format |
| --- | --- |
| `employee_email` | `sam@example.com` |
| `employee_name` | `Sam` |
| `github_username` | The employee's GitHub username, such as `sample-user`. |
| `github_owner` | Your GitHub username or organization name. |
| `github_repo` | A test repository, such as `onboarding-demo`. |
| `slack_admin_channel_id` | The admin channel's ID from Slack channel details, such as `C0123456789`. |
| `gmail_raw_email` | The encoded welcome email produced below. |

### Prepare `gmail_raw_email`

Replace both example email addresses and the message text below. Paste the **whole block** into a terminal, then copy its printed output into `gmail_raw_email`:

```sh
python3 - <<'PY'
import base64

msg = (
    "From: hr@example.com\r\n"
    "To: sam@example.com\r\n"
    "Subject: Welcome aboard\r\n"
    "\r\n"
    "Hi Sam,\r\n\r\n"
    "Welcome to the team. Slack access will follow a manual invite.\r\n"
)

print(base64.urlsafe_b64encode(msg.encode()).decode().rstrip("="))
PY
```

The Gmail profile must be authorized to send as the address in `From`.

### Check the full run

1. Select `employee-onboarding.yaml` and choose **Run Project**.
2. Open the **Response** tab or **Results** page. The project run links to the Jira, GitHub, Slack, and Gmail results.
3. Open each child result and check what that service actually accepted. A successful project run does not prove every invitation was accepted or every email was delivered.

| Result | What to check |
| --- | --- |
| Jira | A returned account ID. Jira can return `201` for creation or `200` when the user already has access. |
| GitHub | A `201` or `204` response. The request was accepted or access already existed; invitation acceptance is separate. |
| Slack | `"ok": true` or `request_sent: true` confirms the admin message was posted. The employee still needs a manual invitation. |
| Gmail | A message ID confirms the send request succeeded; it does not confirm delivery. |

**If a child fails, inspect that child before trying again.** Do not rerun the whole project just to retry GitHub: another run could post another Slack request or send another welcome email.

Generated run files are saved in Explorer and are not included in this recipe.

## Customize this example

The `project.json` file selects `employee-onboarding.yaml` as the default. That parent contract runs the child YAML files in order. Selecting a child in Run Project does not change the default.

To add another service, put its YAML file in `supercontracts/`, define its run inputs and any outputs, and add a `run_contract` step to the parent. The [projects guide](../../README.md#how-the-parent-calls-its-children) shows the complete parent YAML and explains its Jira call and the output values passed to Slack. The parent and each child have separate, linked run results, so you can check exactly where a run stopped.

The optional `SKILL.md` is guidance for an external AI assistant helping a user understand the package. The SuperContracts execution engine follows the YAML and does not read that skill during a run.

## If something goes wrong

| Result | Check first |
| --- | --- |
| Jira `403` | The complete `Basic` value, site name, token, and caller's admin permission. |
| GitHub `401 Bad credentials` | The GitHub Auth Vault profile and token permissions. |
| GitHub `422` | Check the child response for the exact validation error and confirm the collaborator and repository details. |
| Slack HTTP `200` with `"ok": false` | The Slack response body, `chat:write` scope, and app membership in the admin channel. |
| Gmail send fails | Sender authorization, MIME headers, and the encoded email input. |
