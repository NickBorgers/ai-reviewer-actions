# ai-reviewer-actions

Shared Claude Code CI/CD pipeline infrastructure. Provides reusable GitHub Actions workflows and base prompt templates for automated PR review, test fixing, merge decisions, interactive @claude handling, and workflow failure diagnosis.

## Quick Start

Reference the reusable workflows from your repo's workflow files:

```yaml
jobs:
  context:
    uses: NickBorgers/ai-reviewer-actions/.github/workflows/get-pr-context.yml@v1
    with:
      code_extensions: "rs"
    secrets: inherit

  devcontainer:
    needs: context
    uses: NickBorgers/ai-reviewer-actions/.github/workflows/build-devcontainer.yml@v1
    with:
      devcontainer_image: ghcr.io/yourorg/your-repo-devcontainer
    secrets: inherit

  design-review:
    needs: [context, devcontainer]
    uses: NickBorgers/ai-reviewer-actions/.github/workflows/review-agent-runner.yml@v1
    with:
      review_type: design
      pr_number: ${{ needs.context.outputs.pr_number }}
      head_ref: ${{ needs.context.outputs.head_ref }}
      head_repo: ${{ needs.context.outputs.head_repo }}
      devcontainer_image: ghcr.io/yourorg/your-repo-devcontainer
    secrets:
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
      WORKFLOW_PAT: ${{ secrets.WORKFLOW_PAT }}
```

## Repository Structure

```
ai-reviewer-actions/
├── .github/workflows/
│   ├── get-pr-context.yml              # PR metadata, issue linking, file classification
│   ├── build-devcontainer.yml          # Build + cache devcontainer image on GHCR
│   ├── review-agent-runner.yml         # Run a single Claude review in devcontainer
│   ├── fix-test-failures.yml           # Attempt to fix failing tests
│   ├── merge-decision.yml              # Final GO/NO-GO merge decision
│   ├── claude-interactive.yml          # @claude mention handler + issue auto-resolver
│   └── claude-diagnose-failure.yml     # Workflow failure classification + issue creation
├── actions/
│   ├── authorize/action.yml            # OWNER/MEMBER/COLLABORATOR gate
│   └── setup-devcontainer-mounts/action.yml  # Create ~/.config/gh, ~/.claude, ~/.azure
├── prompts/
│   ├── design-review-base.md           # Base design review prompt
│   ├── code-review-base.md             # Base code review prompt
│   ├── test-review-base.md             # Base test review prompt
│   ├── docs-review-base.md             # Base docs review prompt
│   └── merge-decision-base.md          # Base merge decision prompt
└── README.md
```

## Reusable Workflows

### `get-pr-context.yml`

Extracts PR metadata, linked issues, file classification, authorization, and review status.

**Inputs:**
| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `code_extensions` | Yes | — | File extensions that count as code (e.g. `"rs"` or `"go"`) |
| `tests_check_name` | No | `"All Required Tests"` | Check-run name to verify |
| `tests_passed_override` | No | `""` | Override for workflow_dispatch triggers |
| `run_id_override` | No | `""` | Override for workflow_dispatch triggers |

**Outputs:** `pr_number`, `pr_title`, `pr_body_b64`, `head_ref`, `head_repo`, `is_draft`, `tests_passed`, `run_id`, `triggering_sha`, `issue_number`, `issue_title`, `issue_body_b64`, `fix_attempts`, `reviews_already_passed`, `author_authorized`, `config_only`, `has_code`, `has_docs`

### `build-devcontainer.yml`

Builds and caches the devcontainer image on GHCR. Always checks out from a specified ref (default: `main`) for security.

**Inputs:**
| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `devcontainer_image` | Yes | — | GHCR image name |
| `checkout_ref` | No | `"main"` | Git ref to checkout for building |

### `review-agent-runner.yml`

Generic runner for any Claude review agent. Handles prompt loading from base templates + repo-specific prompts.

**Inputs:**
| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `pr_number` | Yes | — | PR number |
| `head_ref` | Yes | — | PR head branch |
| `head_repo` | Yes | — | PR head repository |
| `devcontainer_image` | Yes | — | GHCR image name |
| `review_type` | Yes | — | Review type (determines prompt file) |
| `model` | No | `"opus"` | Claude model |
| `max_turns` | No | `450` | Max turns |
| `verify_tests` | No | `true` | Poll for test pass before reviewing |
| `can_push` | No | `false` | Whether agent can push changes |

**Prompt Loading:**
1. Reads base prompt from `prompts/{review_type}-base.md` in this repo
2. Reads repo-specific prompt from `.github/review-prompts/{review_type}.md` in the consuming repo
3. Concatenates both (base + repo-specific)
4. Injects variables: `${PR_NUMBER}`, `${PR_TITLE}`, `${PR_BODY}`, `${ISSUE_NUMBER}`, `${ISSUE_TITLE}`, `${ISSUE_BODY}`, `${ISSUE_COMMENTS}`, `${HEAD_REF}`, `${REPO}`

### `fix-test-failures.yml`

Runs Claude to fix failing tests with retry loop and newer-commit detection.

**Inputs:**
| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `pr_number` | Yes | — | PR number |
| `head_ref` | Yes | — | PR head branch |
| `head_repo` | Yes | — | PR head repository |
| `devcontainer_image` | Yes | — | GHCR image name |
| `fix_attempts` | Yes | — | Current fix attempt count |
| `triggering_sha` | Yes | — | SHA for newer-commit detection |
| `run_id` | Yes | — | PR Tests run ID |
| `test_command` | Yes | — | Command to run tests |
| `lint_command` | No | `""` | Command to run linting |
| `max_fix_attempts` | No | `"3"` | Max attempts before giving up |

### `merge-decision.yml`

Final GO/NO-GO merge decision agent that synthesizes all review results.

**Inputs:**
| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `pr_number` | Yes | — | PR number |
| `head_ref` | Yes | — | PR head branch |
| `head_repo` | Yes | — | PR head repository |
| `devcontainer_image` | Yes | — | GHCR image name |
| `review_results` | Yes | — | JSON string of review results |

**Outputs:** `decision` (`"GO"` or `"NO-GO"`)

### `claude-interactive.yml`

Handles @claude mentions in comments and auto-resolves new issues.

**Inputs:**
| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `devcontainer_image` | Yes | — | GHCR image name |
| `event_name` | Yes | — | Triggering event name |
| `is_at_claude` | No | `"true"` | Whether this is an @claude mention |
| `is_new_issue` | No | `"false"` | Whether to auto-resolve a new issue |
| `model` | No | `"opus"` | Claude model |
| `max_turns` | No | `400` | Max turns for comments |
| `max_turns_issue` | No | `600` | Max turns for issue resolution |
| `repo_rules_file` | No | `.github/claude-repo-rules.md` | Path to repo-specific rules |

### `claude-diagnose-failure.yml`

Classifies workflow failures and creates issues for GitHub Actions configuration problems.

**Inputs:**
| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `devcontainer_image` | Yes | — | GHCR image name |
| `workflow_name` | Yes | — | Failed workflow name |
| `run_id` | Yes | — | Failed run ID |
| `run_url` | Yes | — | Failed run URL |
| `head_branch` | Yes | — | Branch |
| `head_sha` | Yes | — | Commit SHA |
| `conclusion` | Yes | — | Workflow conclusion |
| `language_specific_test_failures` | No | `""` | Additional NOT ACTIONS_FAILURE entries |

## Composite Actions

### `authorize`

Checks `author_association` for OWNER/MEMBER/COLLABORATOR.

```yaml
- uses: NickBorgers/ai-reviewer-actions/actions/authorize@v1
  id: auth
- if: steps.auth.outputs.authorized == 'true'
  ...
```

### `setup-devcontainer-mounts`

Creates host directories required by devcontainer bind mounts.

```yaml
- uses: NickBorgers/ai-reviewer-actions/actions/setup-devcontainer-mounts@v1
```

## Prompt Templates

Base prompts in `prompts/` provide standard review structure. Consuming repos extend them with `.github/review-prompts/{type}.md` for domain-specific criteria.

| Base Prompt | Provides | Extend with |
|-------------|----------|-------------|
| `design-review-base.md` | Intent validation, design critique, output format | Domain-specific design principles |
| `code-review-base.md` | Quality, safety, error handling, brief output format | Language-specific patterns |
| `test-review-base.md` | Coverage, edge cases, flaky test detection | Language-specific test patterns |
| `docs-review-base.md` | Completeness, accuracy, code-doc consistency | Repo-specific doc standards |
| `merge-decision-base.md` | Review synthesis, conflict check, GO/NO-GO | (usually not extended) |

## What a Consuming Repo Looks Like

```
your-repo/
├── .github/
│   ├── workflows/
│   │   ├── claude-code-review.yml      # Thin orchestrator (~80-100 lines)
│   │   ├── claude.yml                  # Thin wrapper (~30 lines)
│   │   └── claude-diagnose.yml         # Thin wrapper (~40 lines)
│   ├── review-prompts/
│   │   ├── design.md                   # Repo-specific design review additions
│   │   ├── code.md                     # Repo-specific code review rules
│   │   ├── test.md                     # Repo-specific test review rules
│   │   └── ...
│   └── claude-repo-rules.md           # Rules for interactive @claude agent
├── .devcontainer/                      # Stays per-repo
└── CLAUDE.md                          # Stays per-repo
```

## Required Secrets

Consuming repos must have these secrets configured:

| Secret | Description |
|--------|-------------|
| `CLAUDE_CODE_OAUTH_TOKEN` | OAuth token for Claude Code CLI |
| `WORKFLOW_PAT` | Personal Access Token with workflow permissions (for pushing and triggering workflows) |
