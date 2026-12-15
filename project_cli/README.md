# apilabs.ai Project CLI

The apilabs.ai CLI registers a project folder from your computer in your apilabs.ai account. The project appears in **Explorer → Projects**, where you can open it and run its contracts. The CLI uploads the project package; it does not run contracts on your computer.

## Install

Choose one method:

- **npm:** After the first release is published, run `npm install -g @apilabs/cli`. Node.js and npm are needed only for this installation method.
- **Direct download:** Download the archive for your operating system from the [SuperContracts releases](https://github.com/apilabs-ai/supercontracts/releases). Extract `apilabs` (or `apilabs.exe` on Windows) and place it on your `PATH`. The release includes `SHA256SUMS` so you can verify the download.

The first release supports macOS on Apple Silicon or Intel, Windows on x64, and Linux on x64. Check installation with `apilabs version`.

The current macOS test build is not Apple signed or notarized. If macOS blocks it, verify the archive checksum first, then follow [Apple's Open Anyway instructions](https://support.apple.com/en-us/102445). Run `apilabs` from Terminal after extracting it.

## Sign in and add a project

```sh
apilabs auth login
apilabs auth status
apilabs project add ./employee-onboarding
```

`auth login` opens the apilabs.ai website in your browser. Sign in with Google or email and allow CLI access. The browser returns a one-time code to the CLI on your computer. Your CLI session lasts up to 30 days; `apilabs auth logout` ends it early.

The project folder must contain a `project.json` manifest and at least one YAML contract under `supercontracts/`. It may contain an optional skill under `skills/<name>/SKILL.md`. For example:

```text
employee-onboarding/
├── project.json
├── supercontracts/
│   ├── onboard-employee.yaml
│   └── invite-github-collaborator.yaml
└── skills/
    └── onboarding-guide/
        └── SKILL.md
```

See [Projects and nested SuperContracts](../projects/README.md) for the complete `project.json` syntax and examples of a parent contract calling children. The CLI checks and uploads the package; the selected YAML defines what runs in the hosted service.

The CLI uploads only these supported project files. It leaves `README.md`, `runs/`, `.git/`, and other local files on your computer. Contracts can refer to Auth Vault credentials by ARN; the CLI does not retrieve those secret values. Adding a project does not execute its contracts.

For the first release, each uploaded file must be no larger than 1 MB and the supported project files together must be no larger than 5 MB.

On success, `project add` prints an ARN such as `arn:apilabs:project:<id>`. Keep that ARN when you want to update the same hosted project from another computer. If an upload is incomplete, the CLI shows the project ARN and the failed files; rerun the same `project add` command to continue it.

## Manage a hosted project

```sh
apilabs project list
apilabs project info employee-onboarding
apilabs project arn employee-onboarding
apilabs project update ./employee-onboarding
apilabs project delete employee-onboarding
```

`project info`, `arn`, and `delete` accept the unique folder name or a project ARN. Display names are not used for lookup. Access is checked against the account signed in to the CLI.

After adding a project, edit its local files and run `project update <folder>`. The CLI shows which hosted files will be added, changed, or deleted. If any file would be deleted, you must confirm before the update starts. On another computer, identify the hosted project explicitly:

```sh
apilabs project update ./employee-onboarding --project arn:apilabs:project:<id>
```

`project delete` deletes the **hosted** Explorer project and its generated run folders after confirmation. It does not delete your local folder. Past run records remain in Results, but links to files inside the deleted project may no longer work.

Use the apilabs.ai website or MCP `get_project` and `run_project` to run a registered project. Select a different contract for one run without changing the manifest. The first CLI release does not include `project run`.
