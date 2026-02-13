# Copilot CLI Documentation Action

[![Copilot Automation](https://github.com/austonivison/copilot-cli-documentation-action/actions/workflows/copilot-cli-automation.yml/badge.svg)](https://github.com/austonivison/copilot-cli-documentation-action/actions/workflows/copilot-cli-automation.yml)

A GitHub Actions workflow that **automatically generates documentation** for every merged pull request using the [`austenstone/copilot-cli`](https://github.com/austenstone/copilot-cli) action, then opens a follow-up PR with the generated docs.

## How It Works

When a pull request is merged into `main`, the workflow:

1. **Checks out** the repository at the base branch with full git history.
2. **Sanitizes the PR title** into a filename-safe slug (e.g., `Add OAuth Support` → `add-oauth-support`).
3. **Retrieves the PR diff** using `gh pr diff` and saves it to a file.
4. **Sends the diff and PR metadata to Copilot CLI** (using `claude-opus-4.6`) with a documentation-generation prompt.
5. **Writes a markdown file** to `docs/changes/<slug>.md` containing the generated documentation.
6. **Commits the file** to a new branch (`docs/auto-pr-<number>`) and **opens a PR** back to `main`.

```
PR merged → Workflow triggers → Copilot generates docs → New PR with documentation
```

## Prerequisites

Before using this workflow you need two repository secrets and one repository setting:

### Secrets

| Secret | Description |
|---|---|
| `COPILOT_TOKEN` | A token used to authenticate with the Copilot CLI action. See the [`austenstone/copilot-cli`](https://github.com/austenstone/copilot-cli) docs for how to obtain one. |
| `GH_PAT` | A GitHub Personal Access Token with `repo` scope. This is required (instead of the default `GITHUB_TOKEN`) so that the documentation PR can trigger other workflows if needed. |

### Repository Setting

Enable **"Allow GitHub Actions to create and approve pull requests"** in your repository:

> **Settings → Actions → General → Workflow permissions**

Without this, the workflow will still commit and push the branch, but `gh pr create` will fail (the workflow prints a manual URL as a fallback).

## Usage

1. **Copy the workflow file** into your repository:

   ```
   .github/workflows/copilot-cli-automation.yml
   ```

   You can copy it directly from [`.github/workflows/copilot-cli-automation.yml`](.github/workflows/copilot-cli-automation.yml) in this repo.

2. **Add the required secrets** (`COPILOT_TOKEN` and `GH_PAT`) under **Settings → Secrets and variables → Actions**.

3. **Enable the repository setting** described above.

4. **Merge a pull request** into `main` — the workflow will run automatically and open a new PR with the generated documentation in `docs/changes/`.

## Customization

The workflow is a standard GitHub Actions YAML file — edit it to fit your needs:

| What | Where | Notes |
|---|---|---|
| **AI model** | `model:` input | Change `claude-opus-4.6` to any model supported by the Copilot CLI action. |
| **Prompt** | `prompt:` input | Adjust the instructions to change documentation style, depth, or format. |
| **Output path** | `docs/changes/` in the prompt and the `Prepare docs directory` step | Move generated docs to any directory you prefer. |
| **Branch naming** | `BRANCH=` in the commit step | Change the `docs/auto-pr-<number>` convention. |
| **Trigger** | `on: pull_request` | Add more branches, change event types, or trigger on other events. |

## Reusable Workflow

This repo also provides a [reusable workflow](.github/workflows/copilot-cli-reusable.yml) that can be called from any repository in your organization — no need to copy the full workflow into every repo.

### Caller Workflow Example

Create `.github/workflows/auto-docs.yml` in your repository:

```yaml
name: 'Auto Documentation'
on:
  pull_request:
    types: [closed]
    branches: [main]

jobs:
  generate-docs:
    if: github.event.pull_request.merged == true
    uses: AustonIvison/copilot-cli-documentation-action/.github/workflows/copilot-cli-reusable.yml@main
    with:
      pr-number: ${{ github.event.pull_request.number }}
      pr-title: ${{ github.event.pull_request.title }}
      pr-body: ${{ github.event.pull_request.body }}
      base-ref: ${{ github.event.pull_request.base.ref }}
    secrets:
      COPILOT_TOKEN: ${{ secrets.COPILOT_TOKEN }}
      GH_PAT: ${{ secrets.GH_PAT }}
```

### Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `pr-number` | Yes | — | The pull request number |
| `pr-title` | Yes | — | The pull request title |
| `pr-body` | No | `''` | The pull request body/description |
| `base-ref` | No | `main` | The base branch the PR was merged into |
| `model` | No | `claude-opus-4.6` | The Copilot CLI model to use |
| `docs-path` | No | `docs/changes` | Directory path for generated documentation |

### Secrets

Both `COPILOT_TOKEN` and `GH_PAT` must be available in the calling repository or set as [organization-level secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions#creating-secrets-for-an-organization).

> **Note:** For cross-organization use, the repository containing this reusable workflow must be **public** (or the calling repo must have access granted via repository access policies).

## Example Output

After merging a PR titled **"Add OAuth Support"**, the workflow creates:

```
docs/changes/add-oauth-support.md
```

The file contains AI-generated documentation covering new features, architecture changes, and usage instructions based on the PR diff and description.

## License

This project is provided as-is. Add a license file to suit your needs.