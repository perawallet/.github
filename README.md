# perawallet/.github

Org-wide defaults for Pera repositories.

## What lives here

| Path | What it does |
|---|---|
| `profile/README.md` | The organization's public profile page |
| `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `CODE_OF_CONDUCT.md`, `GOVERNANCE.md` | Defaults for any repo without its own copy |
| `.github/ISSUE_TEMPLATE/`, `.github/pull_request_template.md` | Default issue forms and PR template. A repo with its own `ISSUE_TEMPLATE` folder gets none of the defaults |
| `.github/workflows/` | Reusable workflows |
| `actions/` | Composite actions |
| `workflow-templates/` | Starter workflows shown under **Actions → New workflow** in every org repo |
| `labels.yml` | The standard label set |

## Reusable workflows

Call one from a job in your repo:

```yaml
jobs:
  secret-scan:
    uses: perawallet/.github/.github/workflows/secret-scan.yml@main
```

| Workflow | Trigger to call it from | Permissions the calling job needs |
|---|---|---|
| `secret-scan.yml` | `pull_request`, `push` | `contents: read` |
| `pr-title.yml` | `pull_request` (include `edited`) | none |
| `cla.yml` (public repos) | `pull_request` (include `edited`) | none |
| `actionlint.yml` (also checks actions are SHA-pinned and shellchecks `*.sh`) | `pull_request` | `contents: read` |
| `pnpm-audit.yml` | `pull_request` | `contents: read` |
| `sbom.yml` | `push`, `schedule` | `contents: read` |
| `dependency-review.yml` (public repos) | `pull_request` | `contents: read` |
| `codeql.yml` (public repos) | `pull_request`, `push`, `schedule` | `contents: read`, `security-events: write`, `actions: read` |
| `labeler.yml` | `pull_request_target` | `contents: read`, `pull-requests: write` |
| `stale.yml` | `schedule` | `issues: write`, `pull-requests: write` |

There is one set of workflows for all repos. What differs is which ones a repo calls, and the starter workflows in `workflow-templates/` wire that up:

| Starter workflow | For |
|---|---|
| `pera-pr-checks.yml` | Every repo: PR title, secret scan, workflow lint, pnpm audit |
| `pera-node-ci.yml` | pnpm repos: lint, typecheck, test, build |
| `pera-housekeeping.yml` | Every repo: path labels and stale closer |
| `pera-public-checks.yml` | Public repos: CLA, dependency review, CodeQL, SBOM |
| `pera-scorecard.yml` | Public repos: OpenSSF Scorecard |

The public-only checks depend on code scanning and the dependency graph, which are free on public repos and need GitHub Advanced Security on private ones.

## Composite actions

```yaml
- uses: perawallet/.github/actions/setup-pnpm@main
```

Installs pnpm from `packageManager`, Node from `.tool-versions` with the pnpm cache, then runs `pnpm install --frozen-lockfile`.

## Changing things here

Every repo that calls a workflow at `@main` picks up a change as soon as it merges, so treat this repo like shared production code. Third-party actions are pinned to a commit SHA with the version in a comment; bump both together.
