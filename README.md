# perawallet/.github

Org-wide defaults for Pera repositories.

## What lives here

| Path | What it does |
|---|---|
| `profile/README.md` | The organization's public profile page |
| `CONTRIBUTING.md`, `SECURITY.md`, `SUPPORT.md`, `CODE_OF_CONDUCT.md`, `GOVERNANCE.md` | Defaults for any repo without its own copy |
| `.github/ISSUE_TEMPLATE/`, `.github/pull_request_template.md` | Default issue forms and the one PR template every repo uses; repos keep no PR template of their own. A repo with its own `ISSUE_TEMPLATE` folder gets none of the default issue forms |
| `.github/workflows/` | Reusable workflows |
| `actions/` | Composite actions |
| `workflow-templates/` | Starter workflows shown under **Actions → New workflow** in every org repo |
| `labels.yml` | The standard label set |

## Reusable workflows

Call one from a job in your repo:

```yaml
jobs:
  secret-scan:
    uses: perawallet/.github/.github/workflows/secret-scan.yml@v1
```

Repos call the shared workflows and actions at the `v1` tag. A non-breaking change moves `v1` to the new commit after it merges; a breaking change (a removed or renamed input, a new required permission or secret) ships as `v2`, and repos move to it in their own PRs.

| Workflow | Trigger to call it from | Permissions the calling job needs |
|---|---|---|
| `secret-scan.yml` | `pull_request`, `push` | `contents: read` |
| `pr-title.yml` (conventional commit title, optionally prefixed `STAGING - ` or `PRODUCTION - `) | `pull_request` (include `edited`) | none |
| `cla.yml` (public repos) | `pull_request` (include `edited`) | none |
| `actionlint.yml` (also checks actions are SHA-pinned and shellchecks `*.sh`) | `pull_request` | `contents: read` |
| `pnpm-audit.yml` (inputs: `audit-level`, `pnpm-version` default 11.29.1 whatever the repo's pnpm, `node-version`, `working-directory` default `.`) | `pull_request` | `contents: read` |
| `sbom.yml` | `push`, `schedule` | `contents: read` |
| `dependency-review.yml` (public repos) | `pull_request` | `contents: read` |
| `codeql.yml` (public repos) | `pull_request`, `push`, `schedule` | `contents: read`, `security-events: write`, `actions: read` |
| `labeler.yml` | `pull_request_target` | `contents: read`, `pull-requests: write` |
| `stale.yml` | `schedule` | `issues: write`, `pull-requests: write` |

There is one set of workflows for all repos. What differs is which ones a repo calls, and the starter workflows in `workflow-templates/` wire that up. The org ruleset requires two aggregate jobs, `ci-passed` in `ci-pr-checks.yml` and `pr-meta-passed` in `ci-pr-meta.yml`; each fails if any job in its `needs` failed or was cancelled, so every other job of the workflow goes in its `needs` (never a `continue-on-error` job). PR title and CLA run in their own workflow so editing a PR does not rerun or cancel CI:

| Starter workflow | For |
|---|---|
| `ci-pr-checks.yml` | Every repo: secret scan, workflow lint, pnpm audit, the repo's own checks and `ci-passed`. Public repos add dependency review |
| `ci-pr-meta.yml` | Every repo: PR title and `pr-meta-passed`, re-run on PR edits. Public repos add CLA |
| `ci-pre-merge.yml` | Repos with push CI: secret scan and the repo's checks on the default branch |
| `pera-housekeeping.yml` | Every repo: path labels and stale closer |
| `pera-public-checks.yml` | Public repos: CodeQL, SBOM |
| `pera-scorecard.yml` | Public repos: OpenSSF Scorecard |

The public-only checks depend on code scanning and the dependency graph, which are free on public repos and need GitHub Advanced Security on private ones.

## Composite actions

```yaml
- uses: perawallet/.github/actions/setup-pnpm@v1
```

Installs pnpm from `packageManager`, Node from `.tool-versions` with the pnpm cache, then runs `pnpm install --frozen-lockfile`.

## Changing things here

Repos pick up a change only when `v1` moves, but treat this repo like shared production code: moving the tag reaches every repo at once. Third-party actions are pinned to a commit SHA with the version in a comment; bump both together.
