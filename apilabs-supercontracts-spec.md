# SuperContracts supported authoring reference

This reference is generated from `apilabs_go/dynos1/apitesting/authoring/specs/`. It covers syntax accepted by the current runtime. Use the separate design notes for proposed features. The catalog version is 1.0.0. To regenerate after changing those sections, run `go run ./cmd/export-authoring-spec --out ../supercontracts` from `apilabs_go`.

# Contract YAML: document and HTTP routes

A classic manual contract has named routes, flows, and tests. Use `get_template({template_id:"contract"})` for a complete starter. The runner executes YAML steps in order; it does not ask an AI model to choose steps.

```yaml
contract: {watermark: apilabs, version: "1.0"}
run: check_record
api: {name: Records, base_url: "https://example.invalid"}
auth: {type: api_key, in: header, secret_arn: REPLACE_WITH_AUTH_VAULT_SECRET_ARN}
routes:
  fetch_record:
    method: GET
    path: /records/example
flows:
  check_record:
    steps:
      - {step: fetch, action: fetch_record}
tests:
  check_record: {execute: check_record}
```

`contract` metadata is optional; when present, `watermark` or its alias `format` is required. `version` aliases `dsl_version` and defaults to `1.0`. `run` names the default test. One test is selected automatically; with multiple tests, set `run` or provide a run override.

`api` supplies `name`, `base_url`, optional `version` and `description`. An HTTP `routes.<name>` needs `method` and a `path` beginning with `/`. Routes may define `description`, `headers`, `params`, `request.body`, `request.encoding` (`json` or `form`), and `responses`. Route-level `api`, `base_url`, and `auth` can select or override the target. `apis` and `models` are supported for multi-API and typed request/response contracts.

`auth` describes how the runner applies an Auth Vault secret: `type`, `in`, and `secret_arn` (or `secret`). The referenced credential must be accessible to the run owner. Use the actual Auth Vault format for the service. A route action names a key under `routes`; an action cannot name an undeclared route.

## Multiple API hosts

`apis.<name>` declares `base_url`, `auth`, and optional `name`, `version`, and `description`. A route selects one with `api: <name>`. If a route has an inline `base_url`, that URL takes precedence; an inline route `auth` takes precedence for that route. Otherwise the route uses its named API or the top-level `api.base_url` and `auth`. Each used host needs an accessible secret.

## Route parameters and models

`routes.<name>.params.<param>` supports `type`, `in` (`path`, `query`, or `body`), `required`, and `description`. Required path/query/body parameters must be present in the calling step's `inputs`. `routes.<name>.request.body` can name a model; `request.encoding` is `json` or `form`.

`models.<name>` can define `description`, `type`, `items`, `required`, and `fields`. Each field can be a shorthand type string or a map with `type`, `description`, `required`, `nullable`, `pattern`, `minLength`, `enum`, and `example`. A route's `responses.<status>` may be a model name or `{description: ..., body: <model>}`. References to unknown models fail validation.

```yaml
models:
  Record: {id: string, active: boolean}
routes:
  get_record:
    method: GET
    path: /records/{record_id}
    params:
      record_id: {type: string, in: path, required: true}
    responses:
      200: {body: Record}
```

Native `run_sql` and `run_contract` flows can omit HTTP API and routes. See `sql` and `nested`. For guarded service YAML, see `guarded`; it is a different document shape.


---

# Flows and steps

`flows.<name>.steps` is an ordered, nonempty list. Every step needs a unique `step` name and an `action` naming a route or supported native action. `inputs` supplies route parameters and request values; required path, query, and body parameters must be supplied. A step may read a previous step result; see `expressions`.

```yaml
flows:
  inspect:
    steps:
      - step: fetch
        action: get_record
        inputs: {record_id: "{input.record_id}"}
        retry_until:
          attempts: 3
          delay: 2s
          timeout: 20s
          verify: "fetch.response.status == 200"
          retry_statuses: [404]
```

`wait_before` accepts a positive Go duration up to `1m`. `retry_until` is for GET, HEAD, or OPTIONS only. It requires `attempts` 1–20, positive `delay` and `timeout` no more than `2m`, and a `verify` comparison against that same step's response. Optional `retry_statuses` contains distinct 4xx codes. Timing cannot be combined with loops or a `run_contract` step.

`for_each` references an earlier response array; `as` names the iteration variable (default `item`). Optional `dedup` takes an iterator `key` reference and `scope`. Optional `upsert` takes an iterator `external_id`, a `search_action` naming a route, optional `search_inputs`, and `on_found: skip`. `on_found: update` is not supported. Dedup and upsert are alternatives and require `for_each`. `parallel_group` may group 2–4 contiguous independent HTTP read steps; do not put writes, SQL, nested runs, loops, timing, or dependencies between grouped steps there.

`flows.<name>.outputs` exports declared scalar values from completed step responses; see `nested`. Webhook-only `extract`, `branches`, and step-level `verify` are explained in `webhook`. A manual step may write `md` when `persistence.markdown` is declared.


---

# Run inputs

`run_inputs` declares caller-supplied values at the top level of a classic contract. Keys match `[a-zA-Z_][a-zA-Z0-9_]*`. Types are `string`, `number`, or `boolean`. Each definition supports `required`, `default`, and `description`.

```yaml
run_inputs:
  record_id:
    type: string
    required: true
    description: Record to inspect
flows:
  inspect:
    steps:
      - step: fetch
        action: get_record
        inputs: {record_id: "{input.record_id}"}
```

Pass values as the run API's `inputs` map, or in a parent step's `inputs.run_inputs` map. The Run Project UI can render fields from these definitions. Unknown keys, missing required values, and wrong types are rejected. Number values may be numbers or numeric strings. An exact `"{input.record_id}"` reference keeps the value's type; a placeholder inside longer text is string interpolation.

`args` belongs to the separate guarded service document and is not a substitute for classic `run_inputs`.


---

# Tests and assertions

`tests.<name>.execute` names a flow. `run` selects the test to run. One test needs no explicit `run`; for several tests, choose one in YAML or in the run request.

```yaml
tests:
  inspect:
    execute: inspect
    expect: {fetch: 200}
    expect_headers:
      fetch:
        content-type: {contains: application/json}
    expect_duration:
      fetch: {max_ms: 2000}
    verify:
      - "fetch.response.body.active == true"
```

`expect` maps step names to exact HTTP status codes. `expect_headers` maps step names and header names to `equals`, `contains`, or `exists`. Header names are case insensitive. `expect_duration` supports positive `min_ms` and `max_ms`; min cannot exceed max. `verify` is a list of response comparisons described in `expressions`.

A successful HTTP request is not automatically proof of the expected business outcome. Add `expect` or `verify` for required status and response values. This is especially important for invitations and other writes.


---

# DuckDB SQL steps

`action: run_sql` runs read-only SQL over authorized Explorer file ARNs. The step needs `inputs.sql` and either `inputs.file_arn` or `inputs.files`. The SQL and files must be appropriate for the current user.

```yaml
contract: {watermark: apilabs, version: "1.0"}
run: report
flows:
  report:
    steps:
      - step: query
        action: run_sql
        inputs:
          files:
            sales: arn:apilabs:file:REPLACE_WITH_FILE_ID
          sql: |
            SELECT COUNT(*) AS records FROM sales
tests:
  report: {execute: report}
```

A SQL-only contract may omit `api`, `auth`, and `routes`. A SQL step cannot use `wait_before`, `retry_until`, or `for_each`. File ARNs in a sample must be replaced with files the run owner can access. See `get_guide({topic:"contracts"})` for authoring workflow.


---

# Parent and child contract runs

A parent is a normal contract inside a project. Its flow can use `action: run_contract` to run another contract. The child has its own YAML, test, run ID, result, and permissions. Children can also run independently. This is a sequential orchestration feature, not a new top-level DSL.

```yaml
contract: {watermark: apilabs, version: "1.0"}
run: process
run_inputs:
  record_id: {type: string, required: true}
flows:
  process:
    steps:
      - step: lookup
        action: run_contract
        inputs:
          contract: ./lookup.yaml
          run: lookup_record
          run_inputs: {record_id: "{input.record_id}"}
      - step: report
        action: run_contract
        inputs:
          contract: ./report.yaml
          run: create_report
          run_inputs: {record_id: "{lookup.response.body.id}"}
tests:
  process: {execute: process}
```

`inputs.contract` and `inputs.run` must be literal strings. Optional `inputs.run_inputs` is a map; no other input keys are accepted. A nested step cannot have timing, loops, parallel grouping, dedup, or upsert. Child references are resolved within the same project or to an authorized standalone contract; cross-project children are not supported. A parent with nested steps must run from its project.

A webhook parent in a project may use the same `run_contract` step. Values in `inputs.run_inputs` can reference verified event fields such as `{event.body.employee.email}`. Only mapped names are passed to the child. A `run_contract` step can sit inside a webhook `branches` / `otherwise` path so a child runs only when that condition is selected. Standalone webhook YAML that is not in a project cannot call children.

A child may declare `flows.<name>.outputs.<key>: {type: string|number|boolean, from: step.response.body.path}` to export scalar data. A later parent step can reference the earlier child's response. Parent and child run IDs remain linked for inspection and recovery. The parent fails if a child fails; approvals pause the parent pending a decision.


---

# Webhook workflow YAML and Markdown

Webhook workflows use the classic contract envelope with a `trigger`. They are activated through the webhook workflow UI/API and cannot be manually run via Run Project.

```yaml
contract: {watermark: apilabs, version: "1.0"}
trigger:
  type: webhook
  webhook_arn: arn:apilabs:webhook:REPLACE_WITH_WEBHOOK_ID
  event_type_filter: [record.updated]
persistence:
  markdown: {location: contract_folder, file: state.md}
api: {name: Records, base_url: "https://example.invalid"}
auth: {type: api_key, in: header, secret_arn: REPLACE_WITH_AUTH_VAULT_SECRET_ARN}
routes:
  fetch_record: {method: GET, path: /records/example}
flows:
  handle_update:
    steps:
      - step: fetch
        action: fetch_record
        md:
          section: Last checked
          mode: update
          values: {status: "{fetch.response.status}"}
tests:
  handle_update: {execute: handle_update}
```

`trigger.type` must be `webhook`; `webhook_arn` identifies an existing webhook. `event_type_filter` is optional. `persistence.markdown.location` must be `contract_folder`, and `file` must be a sibling `.md` filename, with no path components.

A workflow step can use `extract: {from: ..., format: json, schema: ...}`, `md: {section: ..., mode: update|append, values: ...}`, `verify`, and ordered `branches` with `when` and an optional final `otherwise`. Branch steps have no action and cannot also extract, verify, write Markdown, or wait. Webhook workflows do not support loops, parallel groups, dedup, upsert, or SQL. A manually run classic contract may also use `md` with the required persistence declaration, but extract, branching and step-level verify require a webhook trigger.

When the YAML belongs to a project, activation stores the project ID and child hashes. Delivery starts a project run identified as webhook-triggered. A project webhook parent may call a child with `action: run_contract` and map selected event fields into the child's `run_inputs`:

```yaml
- step: onboarding
  action: run_contract
  inputs:
    contract: ./employee-onboarding.yaml
    run: onboard_employee
    run_inputs:
      employee_email: "{event.body.employee.email}"
      employee_name: "{event.body.employee.name}"
```

Only names listed in `inputs.run_inputs` are passed. Child input names must be declared by the child. Missing or invalid required values fail the parent before that child starts. Standalone webhook YAML that is not in a project continues to execute its own steps and cannot call children.

Creating or importing webhook YAML leaves it inactive. Editing the activated YAML or a referenced child pauses the workflow until reactivation. Hash checks on list and delivery remain the fallback when an edit bypasses the project save APIs.


---

# Project package and project.json

A project is an Explorer folder with a `project.json` manifest and at least one YAML under `supercontracts/`. Optional agent guidance lives under `skills/<name>/SKILL.md`, outside `supercontracts/`.

```text
example-project/
├── project.json
├── supercontracts/
│   ├── default.yaml
│   └── other.yaml
└── skills/
    └── guide/
        └── SKILL.md
```

```json
{
  "schema_version": "1.0",
  "name": "example-project",
  "display_name": "Example Project",
  "description": "Two selectable contracts",
  "entrypoints": {
    "contract": "./supercontracts/default.yaml",
    "skill": "./skills/guide/SKILL.md"
  }
}
```

`name` must match the Explorer folder; `display_name` and a valid default `entrypoints.contract` are required for a ready project. The default path points to a YAML in this project's `supercontracts/`. A webhook workflow can be the default; that YAML is event-only and is not offered as a manual Run Project choice. `entrypoints.skill` is optional. File paths are limited to `project.json`, immediate `supercontracts/*.yaml|*.yml`, and `skills/*/SKILL.md` within the package.

Run Project runs one selected YAML that does not declare `trigger: webhook`. It uses the manifest default unless the caller selects another manual contract for that run; selection does not edit `project.json`. Multiple independent YAMLs can be run one at a time. For coordination, select a parent YAML containing `run_contract` steps (see `nested`). The skill is retrievable guidance for an external AI assistant, not instructions executed by the runner. Generated run files are stored under the project run folder.

Project status is `incomplete`, `runnable`, or `event_ready`. A webhook-only default that parses successfully is `event_ready`. Importing a project never creates a schedule or activates a webhook.

Schedules and activated webhooks are project automations stored outside the package. A schedule selects one project contract and optional saved `run_inputs`. One webhook connection may have many activated YAML automations; each YAML may itself call children. Changing the default contract does not move an existing schedule or webhook. Editing a webhook YAML or referenced child pauses the webhook until reactivation. Deleting the selected contract or project disables the affected automations.


---

# Guarded service contract YAML

This is a separate runnable document shape from classic `routes/flows/tests`. It binds named actions to a REST or MCP connector and applies inline allow/block rules. Use `get_template({template_id:"guardrail"})` for a policy-only example; that template is a Guardrail profile, not this guarded service document.

```yaml
supercontract: guarded_service
version: "1"
action: read_record
mode: validate
args: {id: example}
service:
  name: example
  connector:
    type: rest
    endpoint: https://example.invalid
tools:
  - {name: read_record, upstream_tool: read_record}
guardrails:
  - {id: allow_read, when: 'action == "read_record"', decision: ALLOW}
default: {decision: BLOCK}
```

`mode` is `validate` or `execute`. `action` and `args` select one action; alternatively `flow` is an ordered list of `action`, `args`, and optional `label`. The selected action must appear in `tools`. `service.connector.type` is `rest` (default) or `mcp`; MCP needs `endpoint` or `arn`. Connector auth can use `auth_secret`. `guardrails[].decision` and `default.decision` are `ALLOW` or `BLOCK`; the default is BLOCK. Validate against the intended connector before execution.


---

# Guardrail policy YAML

A Guardrail profile is policy YAML bound separately to a domain or action. It does not execute an HTTP route itself. It differs from both classic contract YAML and guarded service YAML.

```yaml
version: "1"
guardrails:
  - id: block_delete
    when: action == "delete_record"
    decision: BLOCK
    reason: Delete requires review.
default:
  decision: BLOCK
```

Rules have `id`, `when`, `decision`, and optional `reason`. Profile documents may also declare `domain`, `api_endpoint`, `mcp_endpoint`, `auth`, `connectivity`, `domains`, `intents`, `notifications`, and `default`. Supported decisions include `ALLOW`, `BLOCK`, and `APPROVAL_REQUIRED` where the profile and action support approval. Bind and test the profile using the Guardrails UI/API. `get_template({template_id:"guardrail"})` returns a safe policy-only starter.


---

# Agents, policies, intents, and evidence in classic contracts

Classic contract YAML can include governance metadata. These fields are distinct from a standalone Guardrail profile. The parser validates the shapes and converts agents, policies, and intents for policy evaluation; effective access also depends on configured profile bindings and the run context.

```yaml
agents:
  reviewer:
    description: Read-only reviewer
    allow:
      workflows: [inspect]
      operations: [get_record]
    deny: [delete_record]
intents:
  inspect_data:
    allows: [get_record]
evidence:
  capture: [request, response]
policies:
  approval_for_write:
    type: approval
    match: {action: delete_record}
```

`agents.<id>` supports `allow` (operations, workflows, environments, repositories), `deny`, `constraints`, and `escalate_on`; a nested `permissions.allow` / `permissions.deny` form is also parsed. `intents.<id>.allows` is required; `requires_analysis` is optional. `evidence.capture` names evidence to retain. Named `policies` types accepted by the parser are `approval`, `rate_limit`, `redaction`, `evidence`, and `retry`; the exact decision depends on the runtime policy evaluator, not the existence of a field alone. Use a bound Guardrail profile for explicit enforcement and validate the intended decision before execution.


---

# AppTalk contract YAML

AppTalk uses a specialized classic contract type to configure form-to-CRM sync. It is not an ordinary HTTP route flow.

```yaml
contract: {watermark: apilabs, version: "1.0", type: apptalk-contract}
run: validate_sync
apptalk:
  name: Example sync
  form_provider: google_forms
  form_auth_arn: arn:apilabs:secret:REPLACE
  form_id: REPLACE
  crm_provider: hubspot
  crm_auth_arn: arn:apilabs:secret:REPLACE
  crm_module: contacts
  mappings:
    - {sourceLabel: Email, destFieldApiName: email}
flows:
  validate_sync:
    steps:
      - {step: validate, action: validate}
tests:
  validate_sync: {execute: validate_sync}
```

Supported form providers: `google_forms`, `jotform`, `gravity_forms`. Supported CRM providers: `zoho`, `bigin`, `hubspot`. A mapping needs `sourceLabel` or `sourceFieldId`, plus `destFieldApiName` or `destFieldLabel`; optional `transform` and `required`. `sync_policy`, `auth_inputs`, and `cleanup` are specialized settings. Flow actions are `validate`, `create_config`, `test_sync`, and `cleanup`; use the AppTalk UI and authorized provider credentials. Avoid copying placeholder ARNs into a run.


---

# References and comparison expressions

This section covers the reference and comparison forms implemented by the current classic runner. It is not a general purpose expression language.

## Response references

Step input values can reference a previous step response as `step_name.response.status` or `step_name.response.body.path.to.value`. The step name begins with a letter or underscore; subsequent characters can be letters, digits, or underscores. Body path segments contain letters, digits, or underscores; numeric segments access array items.

```text
response-reference = step-name ".response." ("status" | "body" ["." segment {"." segment}])
step-name          = (letter | "_") {letter | digit | "_"}
segment            = letter | digit | "_" followed by zero or more of those characters
```

In input strings, wrap a reference in braces for interpolation: `"{fetch.response.body.id}"`. An exact bare reference resolves to its value. An exact brace reference is substituted into a string. Interpolation inside longer text always produces a string. References to future or unknown steps are invalid. A missing body path fails resolution.

```yaml
inputs:
  id: "fetch.response.body.id"
  title: "Record {fetch.response.body.id}"
```

Top-level declared run inputs use `{input.name}` within step inputs. An exact placeholder retains its scalar type. Missing values fail the run. A parent can pass a child result to a later child using `{lookup.response.body.id}`.

## Response comparisons

Test `verify` comparisons use a response path, one of `==`, `!=`, `>`, `>=`, `<`, `<=`, and a literal. The right side can be a quoted string, number, boolean (`true` or `false`), or `null`. Ordering comparisons are numeric. Status comparisons use integer literals and cannot compare against `null`.

```yaml
verify:
  - "fetch.response.status == 200"
  - "fetch.response.body.active == true"
  - "fetch.response.body.count >= 1"
  - "fetch.response.body.id != null"
```

Step `retry_until.verify` uses the same comparison form and must refer to that step itself. Webhook `branches[].when` and Guardrail `when` are different evaluators; do not assume all expressions are interchangeable. See `webhook` and `guardrail`. This section covers syntax the current runtime uses, not proposed expression features from older design drafts.

## Other expression contexts

Webhook branch conditions decide which branch of a webhook workflow runs. Guardrail `when` conditions evaluate action and arguments against a policy envelope. Those expressions have their own evaluators; a response comparison from `tests.verify` should not be copied into a Guardrail rule without validating it there.
