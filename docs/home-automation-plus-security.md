# home-automation-plus-security Pipeline Architecture

## Overview

Private Go repository implementing security plugins that extend the public `home-automation` repo. Uses Go workspace with module replacement to overlay private plugins onto the public codebase. The GHA pipeline mirrors home-automation's review system with additions for upstream synchronization.

**Repo:** `NickBorgers/home-automation-plus-security` (private)
**Language:** Go 1.24
**Runner:** Self-hosted (`[self-hosted, homelab]`)
**Relationship:** Private plugin repo for `home-automation` — clones it at build/test time

---

## Workflow Inventory

| Workflow | File | Triggers | Purpose |
|----------|------|----------|---------|
| AI Code Review | `ai-code-review.yml` | `workflow_run` (PR Tests), `pull_request` (reopened), `workflow_dispatch` | Multi-specialist review pipeline |
| AI Assistant | `ai-assistant.yml` | `issue_comment`, `pr_review_comment`, `issues` (opened/assigned), `pr_review`, `repository_dispatch` | Interactive Codex + issue auto-resolution |
| PR Tests | `pr-tests.yml` | `pull_request` (main/master), `push` (codex/** branches), `workflow_dispatch` | Unit tests, integration tests, linting |
| Upstream Sync | `upstream-sync.yml` | `repository_dispatch` (upstream-pr-merged) | Review upstream changes, create issues if needed |
| Diagnose Failure | `ai-diagnose-workflow-failure.yml` | `workflow_run` (PR Tests, docker-build, devcontainer-cache, upstream-sync fail) | Auto-create issues for workflow failures |
| Docker Build | `docker-build.yml` | `push` (main/tags), `repository_dispatch` (upstream-pr-merged), `workflow_dispatch` | Build & push production image with smoke test |
| CI Image | `ci-image.yml` | `push` (main, `.github/ci/**`), `workflow_dispatch` | Build CI agent Docker image |
| Devcontainer Cache | `devcontainer-cache.yml` | `push` (main, `.devcontainer/**`), `workflow_dispatch` | Build & push devcontainer image to GHCR |
| Update AI CLIs | `update-ai-clis.yml` | `schedule` (weekly Mon 9am), `workflow_dispatch` | Auto-bump Claude Code & Codex versions |

---

## Slash Commands & Triggers

| Command / Trigger | Where | What Happens |
|-------------------|-------|--------------|
| `@codex` | PR or issue comment | Codex agent responds inline |
| Issue opened/assigned | Issues | Auto-triggers resolution (creates PR) |
| `repository_dispatch` (resolve-issue) | External | Triggers issue resolution |
| PR review submitted | PR | Codex responds to review feedback |
| PR reopened | PR | Removes `agent-reviews-passed`, forces re-review |

**Note:** Uses `@codex` mention pattern instead of `/autoresolve`. No plain-text validation script.

---

## AI Agent Configuration

### Agents

| Agent | Version | Purpose |
|-------|---------|---------|
| Claude Code | 2.1.87 | Available in CI image |
| Codex CLI | 0.117.0 | Primary agent for interactive and review tasks |

**No Crush CLI** — not installed in this repo's CI image.

### Version Pinning

Single source of truth: `.github/ci/versions.env`

```env
CLAUDE_CODE_VERSION=2.1.87
CODEX_CLI_VERSION=0.117.0
NODE_MAJOR=20
```

### CI Image

`ghcr.io/nickborgers/home-automation-plus-security-ci:latest`

Same pattern as home-automation: `golang:1.24-bookworm` base, pre-installs Claude Code + Codex + gh CLI.

---

## Review Pipeline

### Trigger Flow

Same structure as home-automation:

```
PR created/updated
  |
  v
PR Tests (unit, integration, lint) -- clones home-automation first
  |
  +-- Tests FAIL --> fix-test-failures agent (max 3 attempts)
  |
  +-- Tests PASS --> 5 parallel specialist reviewers
                       |
                       v
                  merge-decision agent (LLM-based)
                       |
                       v
                  agent-reviews-passed label + commit status
```

### Reviewer Roles

Same 5+1 specialist pattern as home-automation:
- Code, Design, Test, Concurrency, Docs (parallel)
- Merge Decision (waits for all, synthesizes verdict)

### Authorization

- Same OWNER/MEMBER/COLLABORATOR check
- Fork PRs blocked (though repo is private, so less relevant)
- Draft PRs skipped

---

## Review Output Format

Same as home-automation:
- Markdown PR comments with structured sections
- JSONL output artifacts (7-day retention)
- Merge-decision agent reads all review comments

---

## Fix/Resolution Process

### Test Failure Auto-Fix

Same as home-automation: 3 attempts, label-tracked (`ai-fix-attempt-N`), prompt-based.

### Issue Resolution

| Aspect | Detail |
|--------|--------|
| Trigger | `@codex` comment, issue opened, issue assigned, `repository_dispatch` |
| Label | `ai-started` applied when work begins |
| Retry | Remove `ai-started` label to re-trigger |
| Prompt | `resolve-issue.md` |

---

## Merge Decision

Same as home-automation: LLM-based agent, GO/NO-GO verdict, `agent-reviews-passed` label.

---

## PR Lifecycle

Same as home-automation, with one addition:
- **`repository_dispatch` (upstream-pr-merged)** triggers Docker build and upstream sync

---

## Reusable Actions

### `run-ci-agent` (`.github/actions/run-ci-agent/action.yml`)

Same composite action pattern as home-automation. Same inputs (`image`, `prompt_file`, `output_file`, `env`, `pull`, `pre_script`). Same docker-based execution model.

---

## Auth & Security

Same pattern as home-automation:
- `WORKFLOW_PAT` for all writes
- `AI_API_KEY` as repo variable
- Author association check
- Loop prevention via comment heading pattern matching

---

## Repo-Specific Features

### Upstream Sync (`upstream-sync.yml`)

Triggered by `repository_dispatch` when a PR merges in the public `home-automation` repo.

**What it does:**
1. Clones public `home-automation` repo
2. AI agent reviews the merged PR's changes
3. If breaking/security changes detected, creates an issue in this repo
4. Prompt: `upstream-sync.md`

### Home-Automation Cloning (Build/Test)

Because this is a plugin repo, tests and builds need the public repo's code:

**PR Tests flow:**
1. Checkout private repo to `private-repo/`
2. Checkout public `home-automation` to `public-repo/`
3. Copy `public-repo/homeautomation-go/` into workspace
4. Copy `public-repo/configs/` for Docker build context
5. Create Go workspace: `go.work` with `replace homeautomation => ./homeautomation-go`
6. Run tests against combined workspace

**Plugin priority system:**
```go
// Public repo registers default security plugin (priority 0)
// This repo registers override security plugin (priority 100 — wins)
```

**Local dev:** `.devcontainer/update-homeautomation.sh` fetches latest from public repo.

### Devcontainer Cache (`devcontainer-cache.yml`)

Builds and pushes devcontainer image to GHCR on changes to `.devcontainer/`. Speeds up dev environment setup.

---

## Prompt Files

Located in `.github/ci/prompts/`:

| File | Used By |
|------|---------|
| `review-code.md` | Code review |
| `review-design.md` | Design review |
| `review-test.md` | Test review |
| `review-concurrency.md` | Concurrency review |
| `review-docs.md` | Docs review |
| `merge-decision.md` | Merge decision |
| `fix-test-failures.md` | Test failure auto-fix |
| `resolve-issue.md` | Issue resolution |
| `ai-comment-pr.md` | Interactive PR comment |
| `ai-comment-issue.md` | Interactive issue comment |
| `diagnose-workflow-failure.md` | Workflow failure diagnosis |
| `upstream-sync.md` | Upstream change review |

---

## Concurrency & Dedup

Same pattern as home-automation:
- Reviews: `cancel-in-progress: false`
- Interactive: per-issue concurrency group
- Fix-test-failures: serial retry

---

## Environment & Secrets

| Name | Type | Purpose |
|------|------|---------|
| `AI_API_KEY` | Repo variable | Codex API key |
| `WORKFLOW_PAT` | Secret | GitHub PAT (write + workflow trigger scope) |
| `GITHUB_TOKEN` | Auto | Read-only GitHub access |

---

## Differences from home-automation

| Aspect | home-automation | This repo |
|--------|----------------|-----------|
| Visibility | Public | Private |
| AI agents | Claude + Codex + Crush | Claude + Codex (no Crush) |
| Trigger command | `/autoresolve` | `@codex` |
| CLI versions | 2.1.92 / 0.118.0 / 0.55.0 | 2.1.87 / 0.117.0 |
| Upstream sync | N/A (is upstream) | `upstream-sync.yml` |
| Deprecation check | Yes (HA-specific) | No |
| Downstream trigger | Yes (`notify-pr-merged`) | No (is downstream) |
| Build requires clone | No | Yes (clones home-automation) |
| Devcontainer cache | No | Yes (`devcontainer-cache.yml`) |
