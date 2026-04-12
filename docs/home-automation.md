# home-automation Pipeline Architecture

## Overview

Public Go repository implementing a plugin-based home automation system. Deployed as a Docker container to a homelab. The GHA pipeline provides AI-powered code review, issue resolution, test auto-fixing, and deprecation scanning.

**Repo:** `NickBorgers/home-automation` (public)
**Language:** Go 1.24
**Runner:** Self-hosted (`[self-hosted, homelab]`)

---

## Workflow Inventory

| Workflow | File | Triggers | Purpose |
|----------|------|----------|---------|
| AI Code Review | `ai-code-review.yml` | `workflow_run` (PR Tests), `pull_request` (reopened), `workflow_dispatch` | Multi-specialist review pipeline |
| AI Assistant | `ai-assistant.yml` | `issue_comment`, `pr_review_comment`, `pr_review`, `issues` (opened/assigned/unlabeled) | Interactive AI + issue auto-resolution |
| PR Tests | `pr-tests.yml` | `pull_request`, `workflow_dispatch` | Unit tests, integration tests, linting |
| Diagnose Failure | `ai-diagnose-workflow-failure.yml` | `workflow_run` (any failure) | Auto-diagnose workflow failures |
| Deprecation Check | `ha-deprecation-check.yml` | `schedule` (monthly), `workflow_dispatch` | Home Assistant API deprecation scan |
| Docker Build | `docker-build-push.yml` | `push` (main/tags), `workflow_dispatch` | Build & push production image |
| CI Image | `ci-image.yml` | `push` (main, `.github/ci/**`), `workflow_dispatch` | Build CI agent Docker image |
| Update AI CLIs | `update-ai-clis.yml` | `schedule` (weekly Mon 9am), `workflow_dispatch` | Auto-bump Claude/Codex/Crush versions |
| Notify PR Merged | `notify-pr-merged.yml` | `pull_request` (closed+merged) | Trigger downstream private repo rebuild |

---

## Slash Commands & Triggers

| Command / Trigger | Where | What Happens |
|-------------------|-------|--------------|
| `/autoresolve` | Issue comment | AI agent creates a PR to resolve the issue |
| Issue opened/assigned | Issues | Auto-triggers resolution (same as `/autoresolve`) |
| Remove `ai-started` label | Issue | Retry gesture — re-runs issue resolution |
| PR comment | PR | AI responds to comment inline |
| PR review submitted | PR | AI responds to review feedback |
| PR reopened | PR | Removes `agent-reviews-passed` label, forces re-review |

**Command validation:** `/autoresolve` must appear as plain text (not in a code block). Validated by `.github/scripts/has_plain_token.py`.

---

## AI Agent Configuration

### Agents

| Agent | Version | Purpose |
|-------|---------|---------|
| Claude Code | 2.1.92 | Primary code review and resolution agent |
| Codex CLI | 0.118.0 | Alternative agent (swappable) |
| Crush CLI | 0.55.0 | Third agent option for comparison |

### Version Pinning

Single source of truth: `.github/ci/versions.env`

```env
CLAUDE_CODE_VERSION=2.1.92
CODEX_CLI_VERSION=0.118.0
CRUSH_CLI_VERSION=0.55.0
NODE_MAJOR=20
```

Both the CI image (`.github/ci/Dockerfile`) and devcontainer (`.devcontainer/Dockerfile`) read from this file.

### Auto-Update

`update-ai-clis.yml` runs weekly, checks GitHub releases API for new versions of all 3 CLIs, and creates a PR with version bumps.

### Agent Swappability

To swap which agent runs reviews:
1. Edit `versions.env` to change pins
2. CI image rebuilds automatically (`ci-image.yml`)
3. All agent invocations go through the `run-ci-agent` composite action, which sources `.devcontainer/configure-ai.sh` and `.devcontainer/run-ai.sh`

### CI Image

`ghcr.io/nickborgers/home-automation-ci:latest`

Base: `golang:1.24-bookworm`. Pre-installs Claude Code, Codex, Crush, gh, yamllint, ripgrep, Playwright. Runs as non-root user `ci` (UID 1000).

---

## Review Pipeline

### Trigger Flow

```
PR created/updated
  |
  v
PR Tests (unit, integration, lint)
  |
  +-- Tests FAIL --> fix-test-failures agent (max 3 attempts)
  |                    |
  |                    +-- pushes fix, re-triggers PR Tests
  |
  +-- Tests PASS --> 5 parallel specialist reviewers
                       |
                       v
                  merge-decision agent
                       |
                       v
                  agent-reviews-passed label + commit status
```

### Reviewer Roles

| Role | Prompt | Scope |
|------|--------|-------|
| Code Review | `review-code.md` | Code quality, shadow state, error handling |
| Design Review | `review-design.md` | Architecture, intent validation against issue |
| Test Review | `review-test.md` | Test coverage, edge cases, assertions |
| Concurrency Review | `review-concurrency.md` | Race conditions, mutex usage, WebSocket writes |
| Docs Review | `review-docs.md` | Documentation completeness and accuracy |
| Merge Decision | `merge-decision.md` | Synthesizes all reviews, emits GO/NO-GO |

All run in parallel except merge-decision, which waits for all others.

**Skipped when not applicable:**
- Concurrency review: skipped if no `.go` files changed
- All except merge-decision: skipped for config-only PRs
- All: skipped for draft PRs

### Authorization

- PR author must be OWNER/MEMBER/COLLABORATOR
- Fork PRs blocked with explanatory comment
- Auto-generated comments detected and filtered (prevents feedback loops)

---

## Review Output Format

- **Per-reviewer:** Markdown PR comment with structured sections (`## Code Review`, `### Blocking Issues`, `### Worth Considering`, `### Conclusion`)
- **Conclusion states:** Approved / Needs changes / Blocking
- **Agent output:** Captured as `.jsonl` (streaming JSON lines), uploaded as artifacts (7-day retention)
- **Cross-stage communication:** Via PR comment threads — merge-decision agent reads all review comments to synthesize verdict

---

## Fix/Resolution Process

### Test Failure Auto-Fix

| Aspect | Detail |
|--------|--------|
| Max attempts | 3 |
| Tracking | PR labels: `ai-fix-attempt-1`, `ai-fix-attempt-2`, `ai-fix-attempt-3` |
| Input | Failed test output from the test run |
| Prompt | `fix-test-failures.md` |
| On success | Tests re-trigger, reviews proceed |
| On exhaustion | Comment posted: "Automated Fix Failed - Human intervention required" |

### Issue Resolution

| Aspect | Detail |
|--------|--------|
| Trigger | `/autoresolve` comment, issue opened, issue assigned |
| Branch | `ai/issue-${ISSUE_NUMBER}` |
| Label | `ai-started` applied when work begins |
| Retry | Remove `ai-started` label to re-trigger |
| Prompt | `resolve-issue.md` |

---

## Merge Decision

- **Type:** LLM-based (agent reads all review comments, synthesizes verdict)
- **Verdict states:** GO / NO-GO
- **Comment format:** `## Merge Decision` with verdict and rationale
- **Branch protection gate:** `all-reviews-passed` job creates commit status
- **Label:** `agent-reviews-passed` applied on GO

---

## PR Lifecycle

| Event | Pipeline Behavior |
|-------|-------------------|
| PR opened | PR Tests run |
| Tests pass | Reviews trigger |
| Tests fail | Fix-test-failures runs (up to 3x) |
| Reviews complete (GO) | `agent-reviews-passed` label + commit status |
| Reviews complete (NO-GO) | Comment with required changes |
| PR reopened | `agent-reviews-passed` removed, re-review forced |
| PR merged | `notify-pr-merged.yml` triggers downstream rebuild |
| Draft PR | All AI skipped (supports TDD workflows) |

---

## Reusable Actions

### `run-ci-agent` (`.github/actions/run-ci-agent/action.yml`)

Universal agent invocation wrapper. All AI workflows use this.

| Input | Description |
|-------|-------------|
| `image` | Docker image URI (default: CI image) |
| `prompt_file` | Path to prompt template (`.md` with `${VAR}` references) |
| `output_file` | Absolute path for JSONL output capture |
| `env` | Newline-separated KEY=VALUE pairs |
| `pull` | Whether to docker pull before run (default: true) |
| `pre_script` | Bash snippet run before prompt expansion |

**How it works:**
1. GHCR auth + docker pull
2. Stage env file + pre-script in `$RUNNER_TEMP`
3. `docker run` with workspace mount, env file, pre-script mount
4. Inside container: source `configure-ai.sh`, source pre-script, `envsubst` prompt, execute via `run-ai.sh`
5. Copy output back to workspace

**Key patterns:**
- Base64 encoding for PR/issue bodies (avoids shell escaping)
- `envsubst` with variable whitelist (prevents expansion of shell commands in prompts)
- World-writable output staging for cross-UID compatibility

---

## Auth & Security

| Mechanism | Detail |
|-----------|--------|
| `WORKFLOW_PAT` | GitHub PAT for all writes (comments, labels, push, status). Required because `GITHUB_TOKEN` can't trigger downstream workflows |
| `AI_API_KEY` | API key stored as repo variable |
| Author check | OWNER/MEMBER/COLLABORATOR only |
| Fork blocking | External contributors can't trigger AI reviews |
| Loop prevention | Auto-generated comments detected by heading patterns (`## Code Review`, etc.) |

---

## Repo-Specific Features

### Deprecation Check (`ha-deprecation-check.yml`)

Monthly scan for Home Assistant API deprecations. Uses AI agent with `deprecation-check.md` prompt. 30-day artifact retention. Creates issues for found deprecations.

### Downstream Trigger (`notify-pr-merged.yml`)

When a PR merges to main, sends `repository_dispatch` to `home-automation-plus-security` to trigger upstream sync and rebuild.

### Weekly CLI Auto-Update (`update-ai-clis.yml`)

Checks GitHub releases API for Claude Code, Codex, and Crush. Creates PR with version bumps in `versions.env`.

---

## Prompt Files

Located in `.github/ci/prompts/`:

| File | Used By |
|------|---------|
| `review-code.md` | Code review job |
| `review-design.md` | Design review job |
| `review-test.md` | Test review job |
| `review-concurrency.md` | Concurrency review job |
| `review-docs.md` | Docs review job |
| `merge-decision.md` | Merge decision job |
| `fix-test-failures.md` | Test failure auto-fix |
| `resolve-issue.md` | Issue resolution |
| `ai-comment-pr.md` | Interactive PR comment response |
| `ai-comment-issue.md` | Interactive issue comment response |
| `diagnose-workflow-failure.md` | Workflow failure diagnosis |
| `deprecation-check.md` | HA deprecation scanning |

---

## Concurrency & Dedup

| Workflow | Strategy |
|----------|----------|
| AI Code Review | `cancel-in-progress: false` (complete first review) |
| PR Tests | `cancel-in-progress: true` (latest push wins) |
| Fix-test-failures | Serial retry loop |
| Interactive assistant | Per-issue concurrency group |

---

## Environment & Secrets

| Name | Type | Purpose |
|------|------|---------|
| `AI_API_KEY` | Repo variable | Claude/Codex/Crush API key |
| `WORKFLOW_PAT` | Secret | GitHub PAT (write + workflow trigger scope) |
| `PRIVATE_REPO_TRIGGER_TOKEN` | Secret | Downstream private repo rebuild trigger |
| `GITHUB_TOKEN` | Auto | Read-only GitHub access |
