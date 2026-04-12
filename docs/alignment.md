# Cross-Repo Pipeline Alignment

Comparison of all three pipelines with each difference classified as **Aligned**, **Legitimate** (keep different), **Drift** (fix), or **Evaluate** (needs discussion).

Abbreviations: **HA** = home-automation, **HAPS** = home-automation-plus-security, **HML** = hide-my-list.

---

## Summary

| Classification | Count | Action |
|----------------|-------|--------|
| Aligned | 4 | None |
| Legitimate | 5 | Document rationale, keep as-is |
| Drift | 10 | Converge across repos |
| Evaluate | 2 | Discuss before deciding |

---

## Aligned (No Action Needed)

### Draft PR Handling
All three repos skip AI reviews for draft PRs, supporting TDD workflows with intentionally failing tests.

### Authorization Gates
All three check `author_association` for OWNER/MEMBER/COLLABORATOR before running AI agents.

### Self-Hosted Runner
All run on `[self-hosted, homelab]` with Docker socket access.

### WORKFLOW_PAT for Writes
All use a GitHub PAT (not GITHUB_TOKEN) for writes, enabling downstream workflow triggers.

---

## Legitimate Differences (Keep)

### Upstream Sync (HAPS only)
**Why different:** HAPS is a private plugin repo that depends on HA's public codebase. It needs `upstream-sync.yml` to detect breaking changes in HA and `docker-build.yml` to clone HA at build time. Neither HA nor HML have this dependency relationship.

### Issue Assignment as Pipeline Trigger (HML only)
**Why different:** HML has non-engineer users who create and manage issues. Using issue assignment (rather than slash commands) as the trigger is intentional — it's the workflow those users already know.

### Deprecation Checks (HA only)
**Why different:** Home Assistant API deprecation scanning is domain-specific to the HA project. Irrelevant to HML and HAPS.

### Downstream Rebuild Trigger (HA only)
**Why different:** HA's `notify-pr-merged.yml` fires `repository_dispatch` to HAPS to trigger upstream sync. This is the HA→HAPS relationship; HML has no downstream repos.

### Agent Tooling Breadth (HA has 3 CLIs, others have fewer)
**Why different:** HA pins Claude Code + Codex + Crush to enable head-to-head agent comparison. HAPS doesn't need Crush (uses Codex primarily). HML uses Codex with LiteLLM model routing. The flexibility to swap agents is the goal — the specific set of agents is repo-appropriate.

---

## Drift (Converge)

### 1. Slash Commands for Triggering Reviews and Resolution

| Repo | Review re-trigger | Issue resolution |
|------|-------------------|------------------|
| HA | (none) | `/autoresolve` |
| HAPS | (none) | `@codex` |
| HML | `/review` | (issue assignment) |

**Target state:** All repos support both:
- `/autoresolve` — trigger issue resolution from a comment
- `/review` — re-trigger review pipeline on a PR

Issue assignment as a trigger (HML) is legitimate and should stay, but the slash commands should be available everywhere as alternatives.

HAPS's `@codex` pattern couples the command to a specific agent. `/autoresolve` is agent-agnostic.

### 2. Review Feedback Format

| Repo | Format | Validation |
|------|--------|------------|
| HA | Markdown comments (scraped by LLM) | None |
| HAPS | Markdown comments (scraped by LLM) | None |
| HML | JSON schemas (`reviewer-v1.json`) | `ajv-cli` validation |

**Target state:** JSON-schema-validated review artifacts everywhere.

**Why:** HML's JSON approach produces more deterministic fix rounds because the fixer receives structured blocker IDs instead of parsing prose. Comment scraping is fragile and non-deterministic.

### 3. Merge Decision Mechanism

| Repo | Mechanism | Deterministic? |
|------|-----------|----------------|
| HA | LLM agent reads comments, synthesizes verdict | No |
| HAPS | LLM agent reads comments, synthesizes verdict | No |
| HML | Node.js script reads JSON artifacts, counts unaddressed blockers | Yes |

**Target state:** Deterministic Node.js judge everywhere.

**Why:** The LLM-based merge decision introduces non-determinism at the most critical pipeline stage. HML's judge is a pure function: `unaddressed_blockers = reviewer_blockers - fixer_addressed; verdict = (count == 0) ? GO : NO-GO`. Same inputs always produce same output.

### 4. Fix Loop Tracking & State Persistence

| Repo | State storage | SHA-keyed? |
|------|---------------|------------|
| HA | PR labels (`ai-fix-attempt-N`) | No |
| HAPS | PR labels (`ai-fix-attempt-N`) | No |
| HML | Commit statuses (`review/cycle`, `review/pipeline`, etc.) | Yes |

**Target state:** Commit-status-based state everywhere.

**Why:** PR labels are manually removable, not tied to specific commits, and can't express per-SHA state. Commit statuses are atomic, SHA-keyed, and queryable via API.

### 5. Agent Invocation Action

| Repo | Action | Approach |
|------|--------|----------|
| HA | `run-ci-agent` | General-purpose agent wrapper (any prompt, any agent) |
| HAPS | `run-ci-agent` | Same (forked from HA) |
| HML | `review-codex-run` | Review-specific wrapper (role, read_only, output dirs) |

**Target state:** Evaluate whether to converge on `run-ci-agent` (general) or `review-codex-run` (specialized), or layer the specialized one on top of the general one.

Both have value: `run-ci-agent` is reusable for non-review tasks (diagnosis, deprecation checks), while `review-codex-run` enforces review-specific constraints (read-only mode, output schema validation).

### 6. Deduplication Mechanism

| Repo | Mechanism | Failure mode |
|------|-----------|--------------|
| HA | Concurrency groups | Silent skip (queued run dropped) |
| HAPS | Concurrency groups | Silent skip |
| HML | SHA-keyed commit-status claims | Explicit refusal (claim exists) |

**Target state:** SHA-keyed dedup everywhere.

**Why:** Concurrency groups can silently drop queued runs. SHA-keyed claims are explicit — you can see that a SHA was already claimed and why. The fixer's pre-push claim also prevents synchronize loops by construction.

### 7. Workflow Failure Diagnosis

| Repo | Approach |
|------|----------|
| HA | `ai-diagnose-workflow-failure.yml` — creates issues for any workflow failure |
| HAPS | Similar to HA |
| HML | `codex-diagnose-workflow-failure.yml` — fingerprints failures, dedupes by (workflow, branch, commit) |

**Target state:** HML's fingerprinting approach everywhere.

**Why:** Without dedup, repeated failures flood the issue tracker with duplicate issues. HML's fingerprinting reuses existing issues for the same failure signature.

### 8. CI Image Management

All three repos maintain separate CI images with similar Dockerfiles.

**Target state:** Shared base image or standardized Dockerfile template.

**Why:** Three independent images means three places to update when adding a new tool or changing base OS. A shared base with repo-specific layers would reduce maintenance.

### 9. Version Pinning Strategy

| Repo | Approach |
|------|----------|
| HA | `.github/ci/versions.env` (sourced by Dockerfile + workflows) |
| HAPS | `.github/ci/versions.env` (same pattern) |
| HML | Pinned in CI Dockerfile directly |

**Target state:** `versions.env` pattern everywhere.

**Why:** Single source of truth that both Dockerfile and workflows can read. Easier for auto-update workflows to bump.

### 10. CLI Version Drift

| CLI | HA | HAPS |
|-----|-----|------|
| Claude Code | 2.1.92 | 2.1.87 |
| Codex CLI | 0.118.0 | 0.117.0 |

**Target state:** Same versions across repos (or same auto-update cadence).

**Why:** HAPS is behind HA on both CLIs. Both have `update-ai-clis.yml` but they run independently. Versions should stay in sync to avoid behavior differences.

---

## Evaluate (Discuss)

### Coverage Evaluator (HML only)

HML runs a post-merge coverage evaluator that assesses whether the review pipeline had adequate reviewer coverage. Could benefit HA and HAPS by identifying gaps in reviewer specialization.

**Question:** Is this worth porting? It uses Opus (expensive) with a strong NO ACTION bias. May only be valuable for repos that are still evolving their reviewer roles.

### v1/v2 Feature Flag (HML only)

HML maintains both a legacy v1 pipeline and new v2 pipeline, toggled by `vars.REVIEW_PIPELINE_V2`. This enabled gradual rollout.

**Question:** When porting v2 patterns to HA/HAPS, should we use the same feature-flag approach for safe rollout, or cut over directly? HA/HAPS pipelines are simpler (no v2 yet), so a direct cutover may be lower risk than maintaining two paths.

---

## Recommended Alignment Order

Based on dependencies and impact:

1. ~~**Slash commands** — Add `/autoresolve` + `/review` to all repos~~ **DONE** — PRs: HA [#986](https://github.com/NickBorgers/home-automation/pull/986), HAPS [#213](https://github.com/NickBorgers/home-automation-plus-security/pull/213), HML [#415](https://github.com/NickBorgersProbably/hide-my-list/pull/415)
2. ~~**Remove `@codex` mentions + interactive agent jobs** — Replace with `/autoresolve` in HAPS and HML, remove interactive "respond to comment" jobs from all 3 repos~~ **DONE** — PRs: HAPS [#215](https://github.com/NickBorgers/home-automation-plus-security/pull/215)+[#217](https://github.com/NickBorgers/home-automation-plus-security/pull/217), HML [#417](https://github.com/NickBorgersProbably/hide-my-list/pull/417), HA [#987](https://github.com/NickBorgers/home-automation/pull/987)
3. ~~**Version pinning**~~ **ALREADY DONE** — HML already had `versions.env`
4. ~~**CLI version sync** — Align versions, ensure auto-update workflows match~~ **DONE** — PRs: HAPS [#216](https://github.com/NickBorgers/home-automation-plus-security/pull/216), HML [#418](https://github.com/NickBorgersProbably/hide-my-list/pull/418)
5. **JSON review schemas** — Port `reviewer-v1.json` and `fix-result-v1.json` to HA/HAPS
6. **Deterministic judge** — Port `aggregate.mjs` to HA/HAPS (depends on #5)
7. **SHA-keyed dedup** — Port commit-status claiming to HA/HAPS (depends on #6)
8. **Commit-status state** — Replace label-based tracking with commit statuses
9. **Failure diagnosis dedup** — Port fingerprinting to HA/HAPS
10. **Agent invocation convergence** — Decide on `run-ci-agent` vs `review-codex-run` layering
11. **CI image consolidation** — Shared base image or template
12. **Fixer merge conflict resolution** — Still needed. The naive rebase approach violated the frozen-SHA review contract (reviewers reviewed original tree, rebase introduces unreviewed main commits). Needs a more careful design — possibly a pre-review rebase stage before reviewers run, or a post-verdict rebase-and-retest.

### HML v2 Pipeline Maturity (prerequisite for porting to HA/HAPS)

**DONE** — HML [#421](https://github.com/NickBorgersProbably/hide-my-list/pull/421) merged with 3 of 4 fixes (fixer correctly removed the rebase as architecturally unsound):

- **UID permissions** — Clean stale fixer artifacts before Codex run (UID 1001→1000 mismatch)
- **/review reliability** — Per-comment concurrency group prevents cross-comment interference
- ~~**Merge conflict resolution**~~ — Removed by fixer; violates frozen-SHA contract. Back on backlog as #12.
- **PR metadata freshness** — Reviewers fetch current PR title/body via API instead of using stale push-time state

### Caveman mode for CI agents (token reduction)

**MERGED** — HML [#422](https://github.com/NickBorgersProbably/hide-my-list/pull/422). Vendored [caveman](https://github.com/JuliusBrussee/caveman) v1.5.1 rules, prepended to reviewer/fixer prompts via `review-codex-run`. Full intensity. Version pinned in `.github/ci/versions.env`. Validation test: HML [#425](https://github.com/NickBorgersProbably/hide-my-list/pull/425).

Will carry to HA/HAPS as part of migration:
- **Codex**: prompt prepend in `review-codex-run` (same pattern)
- **Claude Code**: project-level `.claude/settings.json` with SessionStart hook + prompt prepend in `run-ci-agent`
