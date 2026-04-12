# hide-my-list Pipeline Architecture

## Overview

Privacy-focused list management application. Has the most structured AI review pipeline of the three repos, featuring JSON-schema-validated review artifacts, a deterministic Node.js judge (no LLM in verdict), and SHA-keyed deduplication to prevent synchronize loops. Supports both a legacy v1 pipeline and a new v2 pipeline (toggled by feature flag).

**Repo:** `NickBorgers/hide-my-list` (public)
**Runner:** Self-hosted
**Non-engineer users:** Issues are also created by non-engineers, so issue assignment (not slash commands) triggers the auto-pipeline

---

## Workflow Inventory

### v2 Pipeline (active when `vars.REVIEW_PIPELINE_V2 == 'true'`)

| Workflow | File | Triggers | Purpose |
|----------|------|----------|---------|
| Review Entry | `review-entry.yml` | `pull_request` (opened/sync/reopened/ready), `issue_comment` (`/review`) | Single entry point — auth, dedup, dispatch |
| Review Pipeline | `review-pipeline.yml` | `workflow_call` (from entry) | Orchestrator: gather → reviewers → fixer → judge → finalize |
| Review Reviewer | `review-reviewer.yml` | `workflow_call` (from pipeline) | Per-role read-only reviewer |
| Review Fixer | `review-fixer.yml` | `workflow_call` (from pipeline) | Single-writer fix stage (only stage that can push) |
| Review Judge | `review-judge.yml` | `workflow_call` (from pipeline) | Deterministic Node.js verdict aggregator |
| Review Finalize | `review-finalize.yml` | `workflow_call` (from pipeline) | Apply verdict (labels, comments, status) |
| Coverage Evaluator | `review-coverage-evaluator.yml` | `push` (main) | Post-merge: evaluates review coverage adequacy |

### v1 Pipeline (legacy, active when `vars.REVIEW_PIPELINE_V2 != 'true'`)

| Workflow | File | Triggers | Purpose |
|----------|------|----------|---------|
| Codex Code Review | `codex-code-review.yml` | `workflow_run` (PR Tests), `issue_comment` (`/review`), `pull_request` (closed), `workflow_dispatch` | Monolithic review + merge agent |

### Shared Workflows

| Workflow | File | Triggers | Purpose |
|----------|------|----------|---------|
| PR Tests | `pr-tests.yml` | `pull_request`, `workflow_dispatch` | Script validation, doc validation, YAML lint, actionlint, devcontainer smoke test |
| Codex Agent | `codex.yml` | `issue_comment` (`@codex`), `issues` (opened/reopened/unlabeled) | Ad-hoc Codex for issue triage + comment responses |
| Diagnose Failure | `codex-diagnose-workflow-failure.yml` | `workflow_run` (multiple workflows) | Auto-create issues for GHA config problems |
| CI Image | `ci-image.yml` | Push triggers | Build CI agent Docker image |
| Pages | `pages.yml` | Push triggers | Deploy docs to GitHub Pages |
| Docker Build | `docker-build-push.yml` | Manual | Push Docker images to GHCR |
| Cleanup Branches | `cleanup-stale-pr-branches.yml` | Scheduled | Remove abandoned PR branches |

---

## Slash Commands & Triggers

| Command / Trigger | Where | What Happens |
|-------------------|-------|--------------|
| `/review` | PR comment | Forces re-review (bypasses terminal GO verdict short-circuit) |
| `@codex` | PR or issue comment | Ad-hoc Codex response (separate from review pipeline) |
| Issue opened/reopened | Issues | Codex auto-creates resolution PR |
| Issue assigned | Issues | Same as above (supports non-engineer workflow) |
| Remove `codex-started` label | Issue | Retry gesture — re-runs resolution |
| PR opened/synchronized | PR | Auto-triggers v2 review pipeline |

**Non-engineer note:** Issue assignment is the primary trigger because non-engineers also create and manage issues. The `/review` command is only for re-triggering reviews on PRs, not for initial pipeline entry.

---

## AI Agent Configuration

### Agents

| Agent | Where | Purpose |
|-------|-------|---------|
| Codex CLI | Review stages, issue resolution | Primary agent for all automated tasks |
| Claude Code | Manual sessions only | Not triggered by workflows |

### Model Routing

Uses LiteLLM for model routing within Codex:
- Review stages: typically claude-3.5-sonnet (high reasoning)
- Cost-optimized stages: gpt-4-mini (3 of 6 stages)
- Coverage evaluator: Opus (strong reasoning to avoid false positives)

Inside containers: `OPENAI_API_KEY=fake-key` — actual routing via LiteLLM config in the CI image.

### CI Image

`ghcr.io/nickborgersprobably/hide-my-list-ci:latest`

Includes Codex CLI, Node.js, git, gh CLI, devcontainer CLI.

---

## Review Pipeline (v2)

### Architecture

The v2 pipeline is a multi-stage directed graph with strict separation of concerns:

```
review-entry.yml (auth + dedup + dispatch)
  |
  v
review-pipeline.yml (orchestrator)
  |
  +-- gather (classify diff → roles, read cycle counter, check cap)
  |
  +-- reviewers (parallel, per-role, READ-ONLY)
  |     +-- review-design
  |     +-- review-security
  |     +-- review-psych
  |     +-- review-docs
  |     +-- review-prompt
  |
  +-- fixer (SINGLE WRITER — only stage that can push)
  |     +-- reads all reviewer artifacts
  |     +-- claims new SHA BEFORE pushing (prevents synchronize loop)
  |
  +-- judge (READ-ONLY — deterministic Node.js, NO LLM)
  |     +-- reads reviewer artifacts + fix-result
  |     +-- emits GO or NO-GO
  |
  +-- finalize (applies verdict: labels, comments, status)
  |
  +-- cleanup-claim (advance commit statuses to terminal state)
```

### Reviewer Roles

| Role | Prompt | Focus |
|------|--------|-------|
| Design | `design.md` | Architecture, intent validation |
| Security | `security.md` | Security & infrastructure |
| Psych | `psych.md` | Psych research alignment |
| Docs | `docs.md` | Documentation consistency |
| Prompt | `prompt.md` | Prompt engineering & clarity |

### Role Classification

`review-classify` action determines which roles apply to a given diff:
- If all changes are docs-only → only docs reviewer
- If all changes are config-only → streamlined (but security always reviews review-orchestration files)
- Spec-critical `.md` files (AGENTS.md, SOUL.md, TOOLS.md, etc.) are NOT treated as docs-only

---

## Review Output Format (JSON Schemas)

### Reviewer Output (`schema/reviewer-v1.json`)

```json
{
  "schema_version": "1",
  "role": "design|security|psych|docs|prompt",
  "reviewed_sha": "<40-char hex>",
  "cycle": 1,
  "decision": "approve|request_changes|comment|abstain",
  "summary": "...",
  "blocking_issues": [
    {
      "id": "des-1",
      "severity": "critical|high|medium",
      "message": "...",
      "file": "path/to/file",
      "line": 42,
      "category": "...",
      "source": "reviewer|inline_comment"
    }
  ],
  "non_blocking_notes": [...],
  "fix_suggestions": [
    {
      "id": "des-1",
      "applicable": "mechanical|manual",
      "patch_hint": "...",
      "confidence": 0.85
    }
  ],
  "followup_issues": [...]
}
```

**Validation:** Every reviewer artifact is validated against `schema/reviewer-v1.json` using `ajv-cli` before proceeding.

**Inline comment ingestion:** Each reviewer calls `gh api repos/.../pulls/{n}/comments` to read inline PR comments and folds substantive change requests into `blocking_issues[]` with `source: "inline_comment"`.

### Fix Result (`schema/fix-result-v1.json`)

```json
{
  "schema_version": "1",
  "input_sha": "<40-char hex>",
  "new_sha": "<40-char hex>",
  "addressed": ["design/des-1", "security/sec-2"],
  "skipped": [
    {
      "id": "design/des-3",
      "reason": "Manual fix required; involved semantic refactoring..."
    }
  ]
}
```

**Namespacing:** All `addressed[]` and `skipped[]` entries use `<role>/<id>` format to prevent cross-reviewer cross-clearing.

### Verdict Output

```json
{
  "verdict": "GO|NO-GO",
  "reasons": [...],
  "unaddressed_blocker_ids": [...]
}
```

### PR Comments

`review-publish` action renders reviewer JSON as human-readable GitHub PR comments. Humans read comments; judge reads JSON artifacts directly.

---

## Fix/Resolution Process

### Fixer Stage (v2)

1. Downloads all reviewer artifacts
2. Runs Codex with narrow prompt: "address these specific blocker IDs"
3. **Claims new SHA on `review/pipeline` commit status BEFORE pushing** — this is the key loop prevention mechanism
4. Pushes to `origin/<head_ref>` only if head hasn't moved
5. Writes `fix-result.json` with `addressed[]` and `skipped[]`

**If head moved:** Rewrites artifact to `new_sha=reviewed_sha`, adds everything to `skipped[]`, exits without push.

### Judge Stage (v2)

Pure deterministic Node.js script (`.github/scripts/review/judge.mjs` → `aggregate.mjs`):
- Reads all reviewer JSON + fix-result.json
- Sums unaddressed blocking issues (reviewer blockers minus fixer's `addressed[]`)
- Emits GO (all blockers addressed) or NO-GO (unaddressed remain)
- **No LLM, no git credentials, cannot push**

### Cycle Control

| Aspect | Detail |
|--------|--------|
| Max cycles | 2 |
| Cycle counter | Stored on commit status `review/cycle`; read-cycle action walks commit chain |
| GO is terminal | If reviewed SHA has `All Required Agent Reviews = success`, entry refuses dispatch |
| `/review` override | Only command that bypasses terminal GO short-circuit |
| Cap exhaustion | Emits NO-GO with label |

### Issue Resolution (via `codex.yml`)

| Aspect | Detail |
|--------|--------|
| Trigger | Issue opened, reopened, assigned, or `codex-started` label removed |
| Label | `codex-started` applied when work begins |
| Agent | Codex |
| Separate from review pipeline | Resolution creates PRs; review pipeline reviews them |

---

## Merge Decision

- **Type:** Deterministic (Node.js `aggregate.mjs` — no LLM)
- **Verdict states:** GO / NO-GO (v1 had GO-CLEAN / GO-WITH-RESERVATIONS / NO-GO)
- **GO behavior:** `agent-reviews-passed` label, `All Required Agent Reviews = success` status, merge comment
- **NO-GO behavior:** `needs-human-review` label, sticky comment, keeps PR open (does NOT close or auto-create issue)

---

## PR Lifecycle

| Event | Pipeline Behavior |
|-------|-------------------|
| PR opened | PR Tests run; review-entry dispatches pipeline |
| PR synchronized | Dedup check on new SHA; pipeline runs if unclaimed |
| Tests pass | Required gate for reviews |
| Reviews complete (GO) | `agent-reviews-passed` label + commit status |
| Reviews complete (NO-GO) | `needs-human-review` label + sticky comment |
| `/review` comment | Forces re-review (bypasses GO terminal) |
| Fixer pushes commit | Pre-claimed SHA prevents synchronize loop |
| PR merged | Coverage evaluator runs post-merge |
| Draft PR | Skipped |

---

## Reusable Actions

### v2 Pipeline Actions (`.github/actions/`)

| Action | Purpose |
|--------|---------|
| `review-state` | Read/write SHA-keyed state via commit statuses (read-cycle, write-status, read-status) |
| `review-dedup` | Atomically claim SHA via commit-status `pending` state |
| `review-classify` | Classify diff into reviewer roles; detect docs-only, config-only |
| `review-codex-run` | Run Codex in CI image (docker run wrapper with env forwarding) |
| `review-publish` | Render reviewer JSON artifact as GitHub PR comment |

### v1 Legacy Actions

| Action | Purpose |
|--------|---------|
| `reviewer-setup` | Verify PR Tests passed on current head |
| `run-devcontainer` | Run commands inside devcontainer (avoids post-step cleanup crash) |

### `review-codex-run` Details

| Input | Description |
|-------|-------------|
| `role` | Reviewer role name |
| `prompt_path` | Path to prompt `.md` file |
| `image` | CI Docker image |
| `pr_number` | PR being reviewed |
| `reviewed_sha` | Immutable SHA being reviewed |
| `cycle` | Current cycle number |
| `read_only` | Whether agent can write files |

**Key difference from `run-ci-agent`:** This action is review-pipeline-specific, not a general agent wrapper. It creates `.review-output/` directories, handles UID/git ownership workarounds, and enforces read-only mode for reviewers.

---

## Auth & Security

| Mechanism | Detail |
|-----------|--------|
| `WORKFLOW_PAT` | GitHub PAT for all writes (comments, push, statuses) |
| `AI_API_KEY` | API key (routed through LiteLLM) |
| Author check | OWNER/MEMBER/COLLABORATOR for review pipeline |
| Judge isolation | `contents: read` only — cannot write anything |
| Fixer isolation | Can push to PR branch only; claims SHA atomically |

---

## Repo-Specific Features

### Issue Assignment Trigger

Non-engineers create and manage issues in this repo. Issue assignment (not slash commands) triggers the auto-resolution pipeline via `codex.yml`. This is why `/review` is only for PR re-review, not issue resolution.

### Coverage Evaluator (`review-coverage-evaluator.yml`)

Runs post-merge on push to main. Evaluates whether the review pipeline had adequate reviewer coverage. Can propose adding new reviewer roles. Uses Opus model with strong bias toward NO ACTION.

### v1/v2 Feature Flag

`vars.REVIEW_PIPELINE_V2` toggles between legacy monolithic pipeline and new structured pipeline. v1 is gated off when v2 is active. Allows gradual rollout and rollback.

### Deterministic Judge

The judge (`review-judge.yml`) is a pure Node.js script with no LLM. It reads JSON artifacts and applies deterministic logic:
- Sum unaddressed blockers = reviewer blockers - fixer addressed
- GO if zero unaddressed, NO-GO otherwise

This eliminates LLM non-determinism from the verdict.

### Pre-Push SHA Claiming

The fixer writes a `pending` commit status on the new SHA's `review/pipeline` context BEFORE `git push`. When the `synchronize` event fires, the entry workflow's dedup check finds the SHA already claimed and exits. This makes fix→re-review loops impossible by construction.

---

## Prompt Files

Located in `.github/scripts/review/prompts/`:

| File | Used By |
|------|---------|
| `design.md` | Design reviewer |
| `security.md` | Security reviewer |
| `psych.md` | Psych research alignment reviewer |
| `docs.md` | Documentation reviewer |
| `prompt.md` | Prompt engineering reviewer |
| `fixer.md` | Agentic fixer (narrow scope) |

**Key principle:** Each prompt is self-contained and loaded independently. Constraints that apply to all reviewers must be duplicated in each file.

---

## Concurrency & Dedup

| Mechanism | Detail |
|-----------|--------|
| Entry-level | `review-entry-v2-${head_ref}` serializes events per branch |
| Pipeline-level | `review-pipeline-v2-${reviewed_sha}` serializes stages per SHA |
| SHA dedup | Commit-status `pending` claim; new events refused if pending exists |
| Terminal states | `success`/`failure` allow re-claim on new events |

---

## State Persistence

| State | Storage | Rationale |
|-------|---------|-----------|
| Pipeline ownership | Commit status `review/pipeline` | Atomic, not manually removable |
| Cycle number | Commit status `review/cycle` | Survives across workflow runs |
| Per-reviewer result | Commit status `review/reviewer-<role>` | Per-SHA, per-role tracking |
| Fix result | Commit status `review/fix` | Tracks fixer completion |
| Verdict | Commit status `review/verdict` | Machine-readable terminal state |
| Review artifacts | GitHub Actions artifacts | 7-day retention |

**Contrast with HA/HAPS:** Those repos use PR labels for state (e.g., `ai-fix-attempt-N`), which are manually removable and not SHA-keyed.

---

## Environment & Secrets

| Name | Type | Purpose |
|------|------|---------|
| `AI_API_KEY` | Repo variable | API key (routed through LiteLLM) |
| `WORKFLOW_PAT` | Secret | GitHub PAT for writes |
| `AGENT_WEBHOOK_URL` | Repo variable | Webhook for OpenClaw agent notifications |
| `REVIEW_PIPELINE_V2` | Repo variable | Feature flag for v2 pipeline |
| `GITHUB_TOKEN` | Auto | Read-only (GHCR login, checkout) |
