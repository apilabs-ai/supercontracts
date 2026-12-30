# Projects and nested SuperContracts

A project keeps related SuperContract YAML files in one Explorer folder. **Run Project** runs one selected YAML contract. A project can start with one contract; later, a parent contract can call other contracts in order. The YAML defines the work, while `project.json` names the default contract.

An AI assistant connected through the SuperContracts MCP server can call `get_guide` to choose a pattern and `get_template` to retrieve generic starter files. Use `project_single` for one default contract, `project_independent` for several selectable contracts, or `project_orchestrated` for a parent that calls children. Replace the placeholders and validate each YAML before running it. The guides and templates are served by the apilabs.ai backend, so an MCP client can retrieve the current examples without embedding DSL syntax in its own code.

For a project with two independent read-only SQL contracts, see the [Sales and Reconciliation Analytics example](./examples/sales-reconciliation-analytics-example/README.md). It includes synthetic CSV data and setup steps for replacing Explorer file ARN placeholders.

For automated short-media generation, see the [AI Short Media Production example](./examples/ai-short-media-production-example/README.md) and the [AI Short Media linked-webhook example](./examples/ai-short-media-linked-webhook-example/README.md). Both projects research a topic, generate an image with fal.ai, log the job in Google Sheets, save the result to Drive, and notify Slack. They differ in how the fal.ai webhook finishes the job.

## Explore a project with multiple contracts

The [employee onboarding example](./examples/employee-onboarding-example/README.md) shows a project whose default parent contract calls four child contracts in order: Jira, GitHub, a Slack admin request, and Gmail. Each child has its own YAML, Auth Vault credential, and linked result.

```text
employee-onboarding/
├── project.json
├── skills/employee-onboarding-guide/SKILL.md
└── supercontracts/
    ├── employee-onboarding.yaml          default parent
    ├── invite-jira-user.yaml             child
    ├── invite-github-collaborator.yaml   child
    ├── request-slack-invite.yaml         child
    └── send-onboarding-email.yaml        child
```

### Project manifest and default contract

The complete [onboarding manifest](./examples/employee-onboarding-example/employee-onboarding/project.json) is:

```json
{
  "schema_version": "1.0",
  "name": "employee-onboarding",
  "display_name": "Employee Onboarding",
  "description": "Run Jira and GitHub onboarding steps, request a manual Slack invitation, and send a welcome email.",
  "entrypoints": {
    "contract": "./supercontracts/employee-onboarding.yaml",
    "skill": "./skills/employee-onboarding-guide/SKILL.md"
  }
}
```

`entrypoints.contract` selects `employee-onboarding.yaml` when the project opens. Selecting a different contract for one run does not edit this default. `entrypoints.skill` links optional guidance for an external AI assistant; the execution engine does not use it to run the YAML.

### Choose what to run

In **Run Project**, open the imported package and select a YAML file in **Contract to run**:

| Select | What runs | When to use it |
| --- | --- | --- |
| `invite-github-collaborator.yaml` | Only the GitHub contract. Enter its GitHub username, owner, and repository inputs. | Test or perform this one operation. The choice applies only to this run; `project.json` keeps the same default. |
| `employee-onboarding.yaml` | The parent calls Jira, GitHub, the Slack admin request, then Gmail in order. Enter the parent's onboarding inputs. | Start the coordinated sequence and inspect its linked child results. |

The GitHub child can run on its own because it does not need a result from another child. The Slack child can also be selected alone, but then you must supply the Jira account ID and GitHub status that the parent would otherwise pass to it.

Follow the [onboarding recipe](./examples/employee-onboarding-example/README.md) for credentials, import steps, run values, and result checks. These contracts make external changes. Use test accounts, and avoid running a child and then the whole parent for the same person if that would repeat an invitation or email. On Slack Free, the Slack contract posts an admin request; it does not invite the employee.

### How the parent calls its children

This is the complete [parent contract](./examples/employee-onboarding-example/employee-onboarding/supercontracts/employee-onboarding.yaml) from the onboarding project:

```yaml
contract:
  watermark: apilabs
  version: "1.0"

run: onboard_employee

run_inputs:
  employee_email: {type: string, required: true, description: "Test employee email address"}
  employee_name: {type: string, required: true, description: "Employee display name"}
  github_username: {type: string, required: true, description: "Employee GitHub username"}
  github_owner: {type: string, required: true, description: "Owner of a test repository (personal account or organization)"}
  github_repo: {type: string, required: true, description: "Test repository name"}
  slack_admin_channel_id: {type: string, required: true, description: "Channel where an admin can handle the Slack invite"}
  gmail_raw_email: {type: string, required: true, description: "Base64url-encoded MIME welcome email, including To header"}

flows:
  onboard_employee:
    description: "Invite in Jira, invite to GitHub, request a manual Slack invitation, then send the welcome email."
    steps:
      - step: jira
        action: run_contract
        inputs:
          contract: ./invite-jira-user.yaml
          run: invite_jira_user
          run_inputs:
            employee_email: "{input.employee_email}"
            employee_name: "{input.employee_name}"

      - step: github
        action: run_contract
        inputs:
          contract: ./invite-github-collaborator.yaml
          run: invite_github_collaborator
          run_inputs:
            github_username: "{input.github_username}"
            github_owner: "{input.github_owner}"
            github_repo: "{input.github_repo}"

      - step: slack_request
        action: run_contract
        inputs:
          contract: ./request-slack-invite.yaml
          run: request_slack_invite
          run_inputs:
            employee_email: "{input.employee_email}"
            employee_name: "{input.employee_name}"
            github_username: "{input.github_username}"
            jira_account_id: "{jira.response.body.account_id}"
            github_invitation_status: "{github.response.body.invitation_status}"
            admin_channel_id: "{input.slack_admin_channel_id}"

      - step: welcome_email
        action: run_contract
        inputs:
          contract: ./send-onboarding-email.yaml
          run: send_onboarding_email
          run_inputs:
            gmail_raw_email: "{input.gmail_raw_email}"

tests:
  onboard_employee:
    execute: onboard_employee
```

**1. Collect run values.** The top-level `run_inputs` declares fields for the Run Project form. For example, this required string field asks for the employee's email:

```yaml
run_inputs:
  employee_email: {type: string, required: true, description: "Test employee email address"}
```

**2. Call a child.** The first flow step uses `action: run_contract`. `inputs.contract` points to a YAML file in this project's `supercontracts/` folder, `inputs.run` names a test in that child, and `inputs.run_inputs` passes values from the parent:

```yaml
- step: jira
  action: run_contract
  inputs:
    contract: ./invite-jira-user.yaml
    run: invite_jira_user
    run_inputs:
      employee_email: "{input.employee_email}"
      employee_name: "{input.employee_name}"
```

**3. Pass results to a later child.** These entries in the Slack step map declared outputs from the earlier Jira and GitHub children to the Slack child's inputs:

```yaml
jira_account_id: "{jira.response.body.account_id}"
github_invitation_status: "{github.response.body.invitation_status}"
```

The steps run in YAML order. The final `tests.onboard_employee` entry selects the parent flow to execute.

The child YAML files define the actual service calls and their outputs: [Jira](./examples/employee-onboarding-example/employee-onboarding/supercontracts/invite-jira-user.yaml), [GitHub](./examples/employee-onboarding-example/employee-onboarding/supercontracts/invite-github-collaborator.yaml), [Slack](./examples/employee-onboarding-example/employee-onboarding/supercontracts/request-slack-invite.yaml), and [Gmail](./examples/employee-onboarding-example/employee-onboarding/supercontracts/send-onboarding-email.yaml). All four files must be present in the project package for the parent to run.

### Contract inputs and outputs

`run_inputs` accepts `string`, `number`, or `boolean`, with optional `required`, `description`, and `default`. An entire `{input.name}` reference keeps its declared type. Standalone contracts can also declare `run_inputs` for direct Run Contract or MCP runs.

Each `run_contract` step names a literal `inputs.contract` and the child's test in `inputs.run`. `inputs.run_inputs` maps values to that child's declared inputs. A child flow can export scalar values through `outputs.<name>.type` and `outputs.<name>.from`; the parent reads them through `{step.response.body.output_name}`. Missing or mistyped exports fail the child run. A child without declared outputs returns no business outputs to the parent. Outputs declared by a standalone contract are used when a project parent calls it, not exposed as a separate result of a direct standalone run.

The parent may use `./child.yaml` for another YAML file in the same project's `supercontracts/` folder, or an authorized `arn:apilabs:file:<id>` for a standalone Explorer contract. A project child cannot be referenced by ARN, and a child in another project cannot be used in this release. The parent must be a contract in a project. Children may still be run individually.

## Inspect a multi-contract run

After a parent run, open **Response** or **Results**. The parent has one run ID, and each child call has a linked child run ID. Open a child result to inspect its request, response, and failure reason. For the expected Jira, GitHub, Slack, and Gmail results, see the [recipe checks](./examples/employee-onboarding-example/README.md#check-the-full-run). MCP clients can use `get_project`, `run_project`, and `get_run` for the same run evidence.

Child calls run in YAML order. A failure stops later steps; completed actions are not undone. If an external action's outcome cannot be confirmed, the run can enter **Needs review** rather than repeating it automatically. Cancellation stops work at a safe checkpoint and does not undo actions already sent.

The first release allows at most 10 child calls in a parent, one child at a time, and one level of nesting. `run_contract` steps do not support `wait_before`, loops, parallel groups, or dedup/upsert. Ordinary HTTP steps in the parent and children retain their own supported timing options. Manually run project contracts do not use webhook triggers. The parent or child can still contain its own ordinary HTTP or SQL steps.

## Optional first run without service credentials

This simpler walkthrough uses one read-only SQL contract and a small CSV file. It does not require a provider account or an Auth Vault credential. You need access to apilabs.ai Explorer and Run Project.

1. Download [sales.csv](./sample-data/sales.csv). In **Explorer**, upload it as a CSV file and copy its `arn:apilabs:file:...` ARN. The CSV is data for the contract; it is not part of the project package.
2. Open **SuperContracts → Run Project → New project**. Set the folder name to `sales-summary` and the display name to `Sales Summary`.
3. In the **Contracts** step, create `regional-sales-summary.yaml` and paste the YAML below. Replace the entire example ARN under `files.sales` with the ARN you copied in step 1, then save the file.
4. Skip the optional **Skills** step. In **Run**, confirm that `regional-sales-summary.yaml` is selected as the default and choose **Run Project**.
5. Open the **Response** tab. A successful run shows a SQL results table with two regions: `North` totals **125** and `South` totals **50**. The run and its generated files are also available in **Results** and the project's `runs/` folder in Explorer.

```yaml
contract:
  watermark: apilabs
  version: "1.0"

flows:
  sales_summary:
    steps:
      - step: totals_by_region
        action: run_sql
        inputs:
          files:
            sales: arn:apilabs:file:PASTE_FILE_ID_HERE
          sql: |
            SELECT region, SUM(amount) AS total_amount
            FROM sales
            GROUP BY region
            ORDER BY region

tests:
  sales_summary:
    execute: sales_summary
    expect:
      totals_by_region: 200
```

**If it does not run:** confirm that `files.sales` contains the full ARN of the uploaded CSV, and that the file is accessible to the same signed-in account. A project being marked **Ready** confirms its package and default YAML are valid; it does not check the referenced data file before execution.

The wizard creates this project structure. You can also [import a project folder](#project-files-and-manifest) or upload one with the [apilabs.ai Project CLI](https://github.com/apilabs-ai/supercontracts/releases/tag/apilabs-cli-v1.0.2).

```text
sales-summary/
├── project.json
└── supercontracts/
    └── regional-sales-summary.yaml
```

## Project files and manifest

The wizard generates `project.json`, and you can edit it later. You can also import a folder with the same structure or use the [Project CLI](https://github.com/apilabs-ai/supercontracts/releases/tag/apilabs-cli-v1.0.2) to upload it. A project package contains `project.json`, YAML files directly under `supercontracts/`, and optional `skills/<name>/SKILL.md` files. Data files such as the quickstart CSV are uploaded separately to Explorer.

The [onboarding manifest above](#project-manifest-and-default-contract) shows the required fields: `schema_version`, `name`, `display_name`, and `entrypoints.contract`. `schema_version` must be `1.0`, and `name` must match the project folder name. `description` is optional. `entrypoints.contract` must name a YAML file in this project's `supercontracts/` folder. You may add more YAML files and select one for a single run without changing the manifest. To change the default for future runs, edit `entrypoints.contract` or choose a new default in the UI.

To link an optional skill, create `skills/<name>/SKILL.md` and set `entrypoints.skill` to that file's relative path, as the [onboarding package](./examples/employee-onboarding-example/employee-onboarding/project.json) does. The referenced file must exist in the project.

An external AI assistant connected through MCP can read the skill for guidance about choosing a contract or interpreting results. The SuperContracts execution engine does not read it while running the YAML. Keep credentials in Auth Vault, referenced by ARN from contract YAML, rather than in `project.json` or `SKILL.md`.

## Optional Markdown output

A manually run parent or child can write a Markdown file during its own run. Add this declaration at the top level of a contract:

```yaml
persistence:
  markdown: {location: contract_folder, file: notes.md}
```

Then add `md` to an ordinary flow step. For example, a route step named `lookup` could be written as:

```yaml
- step: lookup
  action: find_employee
  inputs:
    email: "{input.email}"
  md:
    section: Employee lookup
    mode: update
    values:
      employee_id: "{lookup.response.body.id}"
```

Use `mode: append` to add to a section. The file is generated with that contract run's artifacts; a project parent and each child have separate run files. `state.md` is generated by the system and is not a name to choose for a project contract's Markdown output.

You can apply this pattern to onboarding or other workflows by giving each reusable operation its own contract and keeping the execution order in the parent YAML.
