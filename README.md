# AI Reviewer Pipeline Architecture

Central documentation for the AI-powered code review and issue resolution pipelines used across three repositories.

## Repos Documented

| Repo | Description | Pipeline Maturity |
|------|-------------|-------------------|
| [home-automation](docs/home-automation.md) | Home automation system (Go, plugin architecture) | Agent swappability, 3 CLI tools, weekly auto-update |
| [home-automation-plus-security](docs/home-automation-plus-security.md) | Private security plugin for home-automation | Forked from home-automation pipeline, adds upstream sync |
| [hide-my-list](docs/hide-my-list.md) | Privacy-focused list management | Most structured: JSON schemas, deterministic judge, SHA-keyed dedup |

## How to Use

1. **Per-repo docs** describe each pipeline's interfaces, behaviors, and unique features
2. **[Alignment doc](docs/alignment.md)** compares all three, classifying each difference as legitimate, drift, or needs evaluation

## Status

- **Phase 1** (current): Document existing pipelines and classify differences
- **Phase 2** (next): Implement alignment changes based on classification decisions
