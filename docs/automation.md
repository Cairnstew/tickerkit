# Automation

`tickerkit` uses [opencode-ci](https://github.com/Cairnstew/opencode-ci) for
budget-aware headless agent runs. Every paid run is gated by the OpenCode Go
usage API before it starts.

## Workflows

| Workflow | Trigger | Result |
|---|---|---|
| `ci.yml` | push, pull request | ruff, offline pytest, wheel + sdist |
| `publish.yml` | `v*` tag | version check and PyPI Trusted Publishing |
| `opencode-harden.yml` | every other UTC day, manual | `harden` + `verify`; scheduled runs open a PR for review (manual defaults to plan) |
| `opencode-issue.yml` | issue opened/reopened, `opencode-fix` label, manual | triage; in fix mode, actionable fixes are merged and closed and invalid issues are closed |
| `opencode-pr-review.yml` | same-repo PR opened/synchronized/reopened/ready for review | `pr-review-fix`; fixes blockers, runs checks, merges when approved |

## Configuration

- Auth: GitHub OIDC with the `production` environment for scheduled/issue
  runs and a Pull Requests-scoped credential for PR review. PR review falls
  back to `OPENCODE_API_KEY` only if the PR credential is unavailable.
- Budget: `.opencode-ci.json` sets a 3pp daily soft cap, 5pp hard cap, and a
  3pp single-run warning. The ledger is cached between runs.
- Models: the built-in chain starts with `opencode-go/deepseek-v4.1-flash`,
  falls back to `opencode-go/muse-spark-1.3-contributor`, then the free
  `opencode-go/longcat-2.5-preview-free`.
- Variables: `OPENCODE_ISSUE_AUTOFIX=true` makes opened/reopened issues run
  in fix mode. Issue and PR auto-merge are on by default; set
  `OPENCODE_ISSUE_AUTOMERGE=false` or `OPENCODE_PR_AUTOMERGE=false` to
  disable them.

Hardening and feature PRs are bot-authored, so those workflows dispatch
`opencode-pr-review.yml` with the PR number; GitHub holds the bot's own
`pull_request` runs for approval.

## Safety

Automatic PR and issue runs are limited to same-repository, non-draft work
by trusted authors. `.github/` and `.opencode-ci.json` are restored before any
automated commit, and the repository's own ruff + pytest checks run before a
PR is merged.
