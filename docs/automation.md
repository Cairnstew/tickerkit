# Automation

`tickerkit` uses [opencode-ci](https://github.com/Cairnstew/opencode-ci) for
budget-aware headless agent runs. Every paid run is gated by the OpenCode Go
usage API before it starts.

## Workflows

| Workflow | Trigger | Result |
|---|---|---|
| `ci.yml` | push, pull request | ruff, offline pytest, wheel + sdist |
| `publish.yml` | `v*` tag | version check and PyPI Trusted Publishing |
| `opencode-harden.yml` | every other UTC day, manual | `harden` + `verify`, opens a PR for review |
| `opencode-issue.yml` | issue opened/reopened, `opencode-fix` label, manual | triage; actionable fixes are merged and closed, invalid issues are closed |
| `opencode-pr-review.yml` | same-repo PR opened/synchronized, manual | `pr-review-fix`; fixes blockers, runs checks, merges when approved |

## Configuration

- Auth: GitHub OIDC with the `production` environment for scheduled/issue
  runs. PR review runs use OIDC without an environment and fall back to
  `OPENCODE_API_KEY`.
- Budget: `.opencode-ci.json` sets a 3pp daily soft cap, 5pp hard cap, and a
  3pp single-run warning. The ledger is cached between runs.
- Models: the built-in chain starts with `opencode-go/deepseek-v4.1-flash`,
  falls back to `muse-spark-1.3-contributor`, then the free
  `longcat-2.5-preview-free`.
- Variables: `OPENCODE_ISSUE_AUTOFIX=true` and
  `OPENCODE_ISSUE_AUTOMERGE=true` drive issue automation;
  `OPENCODE_PR_AUTOMERGE=true` enables PR auto-merge.

## Safety

Automatic PR and issue runs are limited to same-repository, non-draft work
by trusted authors. `.github/` and `.opencode-ci.json` are restored before any
automated commit, and the repository's own ruff + pytest checks run before a
PR is merged.
