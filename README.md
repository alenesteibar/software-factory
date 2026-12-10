# Software Factory

A small agent software factory that turns a GitHub issue into a reviewed, CI-verified, QA-checked pull request — with no human in the loop until the PR is ready to merge.

Only a human merges the PR.

## How it works

An orchestrator coordinates six specialized roles. Every role runs as a fresh subagent with an empty context window, its own tool list, and explicit file inputs inside a per-run folder. Deterministic scripts — not LLMs — decide whether CI passes, whether agent outputs are valid, whether protected paths were touched, and how the PR body is assembled.

```mermaid
flowchart LR
  issue["GitHub issue<br/>(spec + approval)"] --> planner["Planner"]
  planner --> plan_rev["Plan reviewer"]
  plan_rev -->|CHANGES_REQUESTED<br/>once| planner
  plan_rev -->|APPROVED| impl["Implementer"]
  impl --> ci["CI<br/>(deterministic judge)"]
  ci -->|FAIL| impl
  ci -->|PASS| rev["Reviewer<br/>(no plan)"]
  rev -->|CHANGES_REQUESTED| impl
  rev -->|APPROVED| qa["QA<br/>(http/ui)"]
  qa -->|FAIL| impl
  qa -->|PASS or none| pr["PR writer<br/>+ pr-body"]
  pr --> human["Human review<br/>& merge"]
```

Key ideas:
- **The issue is the spec and the approval.** A `plan-reviewer` checks the plan against eight explicit criteria instead of pausing for manual plan approval.
- **Fresh context and independence.** Every role and retry round starts fresh. The code `reviewer` sees only the issue and the run diff — never the plan or the implementer's reasoning.
- **Deterministic gates.** `bin/ci` is the judge of code quality. `bin/validate-output` validates the trailing JSON block of every structured agent response and fails closed on invalid output. `bin/check-paths` blocks edits to sensitive or factory paths. `bin/pr-body` assembles the final PR description from verified run artifacts.

## Safety model

Safety is layered so no single prompt instruction is a single point of failure. Layers 1 and 2 are enforced today by the v1 Claude Code harness (see `reference/claude-code-v1/`); the v2 orchestrator will need its own equivalents.

1. **Tool allowlists (harness-enforced).** `planner`, `plan-reviewer`, `reviewer`, and `pr-writer` are read-only (`Read`, `Grep`, `Glob` only). Every subagent disallows `Agent` so none can spawn others. Playwright MCP tools exist only inside `qa`.
2. **Fail-closed guard hooks (harness-enforced).** `PreToolUse` hooks block unsafe shell and browser calls with exit code `2`, and trap any unexpected error so hooks fail closed:
   - Orchestrator: allowlists only `gh issue view` and `gh pr create` (blocking `gh pr merge`, `gh api`, etc.), and blocks force pushes, pushes to `main`, and `rm -rf`.
   - Implementer: blocks `git push`, all `gh` commands, and `rm -rf`.
   - QA: blocks `gh`, git write subcommands, `rm -rf`, and production hosts.
3. **Protected paths (`bin/check-paths`).** Changes to sensitive files (`Gemfile`, `.github/**`, `bin/ci`, credentials, `.env*`) stop the run unless the issue carries `factory:allow-protected` (which adds a warning banner to the PR). Changes to factory files (`.claude/**`, `factory/**`) are never allowed.
4. **Validated outputs (`bin/validate-output`).** Structured agent outputs are validated deterministically; missing, malformed, or contradictory verdicts stop the run immediately.
5. **Bounded loops.** 1 plan revision, 2 consecutive CI failures, and a global cap of 6 implementer invocations per run, plus `maxTurns` per subagent.
6. **GitHub ruleset and human merge.** `main` requires pull requests and green CI checks with no bypass actors; the human reviews and merges.

## Current status

- **v1 (Claude Code skill) — working and frozen in AskDoc.** The original skill-based orchestrator lives in [alenesteibar/askdoc](https://github.com/alenesteibar/askdoc) and continues to run there unchanged. A copy of its `.claude/` definitions is kept under `reference/claude-code-v1/` for reference.
- **v2 (Ruby orchestrator) — in progress in this repo.** This standalone Ruby repository holds the extracted deterministic components (`lib/factory/`, `bin/`, `spec/`) and the role prompts (`roles/`), which still contain some AskDoc-specific commands. Next, the skill's coordination loop will be replaced by a deterministic Ruby orchestrator that drives the same roles and run-folder contract.

## Repository layout

- `lib/factory/` — output validators, protected path checker, and PR body builder
- `bin/` — CLI entry points (`validate-output`, `check-paths`, `pr-body`, `ci`)
- `spec/` — standalone RSpec suite (runs on the host, no Rails or Docker)
- `roles/` — role prompts (`planner`, `plan-reviewer`, `implementer`, `reviewer`, `qa`, `pr-writer`)
- `config.yml` — protected and never-allowed path patterns
- `reference/claude-code-v1/` — original v1 Claude Code skill, agents, and hooks from AskDoc

## Running the specs

Requires Ruby (see `.ruby-version`) and Bundler:

```bash
bundle install
bin/ci
```

