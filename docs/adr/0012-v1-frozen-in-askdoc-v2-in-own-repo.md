# 0012. Keep v1 frozen in AskDoc and build v2 in its own repo

Status: Accepted

## Context
The v1 software factory grew inside the AskDoc Rails repository as a Claude Code skill (`.claude/`) plus a small Ruby support library (`factory/`). While AskDoc was an ideal proving ground, coupling the factory to a Rails app creates friction: specs have to run inside AskDoc's Docker container, AskDoc-specific details (Docker commands, production hostnames, Rails paths) leak into role prompts, and the factory cannot be reused across other repositories.

At the same time, v1 works reliably for AskDoc today, whereas v2 — a standalone Ruby orchestrator that drives the same roles and file contracts deterministically — will require significant new code and experimentation.

## Decision
Keep v1 unchanged and working inside `alenesteibar/askdoc` (frozen except for critical fixes). Extract the factory's git history (`factory/` and `.claude/`) into its own public repository, `alenesteibar/software-factory`, as a standalone Ruby project (no Rails, no Docker) where v2 will be built. Move the Ruby code to the repository root (`lib/factory/`, `bin/`, `spec/`), extract harness-neutral role prompts into `roles/`, and preserve the original `.claude/` files under `reference/claude-code-v1/` for reference.

## Alternatives considered
- **Build the v2 Ruby orchestrator inside AskDoc.** Rejected because it mixes a general-purpose orchestration tool with a Rails web application, forces Rails/Docker coupling onto the factory's test suite, and makes reuse across other repos awkward.
- **Start a brand-new repository without git history.** Rejected because the commit history of `factory/` and `.claude/` records how each guard, validator, and convention evolved from real runs.

## Consequences
- AskDoc keeps a working v1 factory with zero disruption while v2 is developed independently.
- `software-factory` has a fast, standalone RSpec suite that runs directly on the host with only Ruby and `rspec`.
- Git history for `lib/factory/`, `bin/`, `spec/`, and `reference/claude-code-v1/` is preserved from AskDoc.
