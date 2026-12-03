# Software Factory

A small agent software factory that turns a GitHub issue into a reviewed, CI-verified, QA-checked pull request — with no human in the loop until the PR is ready to merge.

Only a human merges the PR.

## How it works

An orchestrator coordinates six specialized roles. Every role runs as a fresh subagent with an empty context window, its own tool list, and explicit file inputs inside a per-run folder. Deterministic scripts — not LLMs — decide whether CI passes, whether agent outputs are valid, whether protected paths were touched, and how the PR body is assembled.

```mermaid
flowchart LR
  issue["GitHub issue<br/>(spec + approval)"] --> planner["Planner<br/>(Sonnet)"]
  planner --> plan_rev["Plan reviewer<br/>(Opus)"]
  plan_rev -->|CHANGES_REQUESTED<br/>once| planner
  plan_rev -->|APPROVED| impl["Implementer<br/>(Sonnet)"]
  impl --> ci["CI<br/>(deterministic judge)"]
  ci -->|FAIL| impl
  ci -->|PASS| rev["Reviewer<br/>(Opus, no plan)"]
  rev -->|CHANGES_REQUESTED| impl
  rev -->|APPROVED| qa["QA<br/>(Sonnet, http/ui)"]
  qa -->|FAIL| impl
  qa -->|PASS or none| pr["PR writer<br/>(Sonnet) + pr-body"]
  pr --> human["Human review<br/>& merge"]
```

Key ideas:
- **The issue is the spec and the approval.** A `plan-reviewer` checks the plan against eight explicit criteria instead of pausing for manual plan approval.
- **Fresh context and independence.** Every role and retry round starts fresh. The code `reviewer` sees only the issue and the run diff — never the plan or the implementer's reasoning.
- **Deterministic gates.** `bin/ci` is the judge of code quality. `bin/validate-output` validates the trailing JSON block of every structured agent response and fails closed on invalid output. `bin/check-paths` blocks edits to sensitive or factory paths. `bin/pr-body` assembles the final PR description from verified run artifacts.

## Safety model

Safety is layered so no single prompt instruction is a single point of failure:

1. **Tool allowlists (harness-enforced).** `planner`, `plan-reviewer`, `reviewer`, and `pr-writer` are read-only (`Read`, `Grep`, `Glob` only). Every subagent disallows `Agent` so none can spawn others. Playwright MCP tools exist only inside `qa`.
2. **Fail-closed guard hooks (harness-enforced).** `PreToolUse` hooks block unsafe shell and browser calls with exit code `2`, and trap any unexpected error so hooks fail closed:
   - Orchestrator: allowlists only `gh issue view` and `gh pr create` (blocking `gh pr merge`, `gh api`, etc.), and blocks force pushes, pushes to `main`, and `rm -rf`.
   - Implementer: blocks `git push`, all `gh` commands, and `rm -rf`.
   - QA: blocks `gh`, git write subcommands, `rm -rf`, and production hosts.
3. **Protected paths (`bin/check-paths`).** Changes to sensitive files (`Gemfile`, `.github/**`, `bin/ci`, credentials, `.env*`) stop the run unless the issue carries `factory:allow-protected` (which adds a warning banner to the PR). Changes to factory files (`.claude/**`, `factory/**`) are never allowed.
4. **Validated outputs (`bin/validate-output`).** Structured agent outputs are validated deterministically; missing, malformed, or contradictory verdicts stop the run immediately.
5. **Bounded loops.** 1 plan revision, 2 consecutive CI failures, and a global cap of 6 implementer invocations per run, plus `maxTurns` per subagent.
6. **GitHub ruleset and human merge.** `main` requires pull requests and green CI checks with no bypass actors; the human reviews and merges.

For the reasoning behind each decision, see the [Architecture Decision Records](docs/adr/README.md).

## Current status

- **v1 (Claude Code skill) — working and frozen in AskDoc.** The original skill-based orchestrator lives in [alenesteibar/askdoc](https://github.com/alenesteibar/askdoc) and continues to run there unchanged. A copy of its `.claude/` definitions is kept under `reference/claude-code-v1/` for reference.
- **v2 (Ruby orchestrator) — in progress in this repo.** This standalone Ruby repository holds the extracted deterministic components (`lib/factory/`, `bin/`, `spec/`), harness-neutral role prompts (`roles/`), and ADRs (`docs/adr/`). Next, the skill's coordination loop will be replaced by a deterministic Ruby orchestrator that drives the same roles and run-folder contract.

## Repository layout

- `lib/factory/` — output validators, protected path checker, and PR body builder
- `bin/` — CLI entry points (`validate-output`, `check-paths`, `pr-body`, `rspec`)
- `spec/` — standalone RSpec suite (runs on the host, no Rails or Docker)
- `roles/` — harness-neutral role prompts (`planner`, `plan-reviewer`, `implementer`, `reviewer`, `qa`, `pr-writer`)
- `config.yml` — protected and never-allowed path patterns
- `docs/adr/` — Architecture Decision Records
- `reference/claude-code-v1/` — original v1 Claude Code skill, agents, and hooks from AskDoc

## Running the specs

Requires Ruby (see `.ruby-version`) and Bundler:

```bash
bundle install
bin/rspec
```

## History

The v1 factory was built and hardened iteratively inside [alenesteibar/askdoc](https://github.com/alenesteibar/askdoc) before being extracted here with its git history intact.

Two milestones stand out:
- **First real factory run — [askdoc#219](https://github.com/alenesteibar/askdoc/pull/219):** Issue #209 (missing ownership checks in `UsersController` and `DocumentsController`) went end-to-end through planning, plan review, implementation, CI (635 examples green on the first try), and code review. Its run log also revealed the first orchestrator drift (passing a diff by path instead of inline), validating the "skill first, move drift to code" approach.
- **Allowlist hardening — [askdoc#222](https://github.com/alenesteibar/askdoc/pull/222):** After a security audit showed `gh api .../merge` bypassed the `gh pr merge` denylist, `factory-guard.sh` was switched to a strict `gh` allowlist (`gh issue view` and `gh pr create` only), every hook gained a fail-closed `EXIT` trap, and the global implementer cap was added.

All merged AskDoc PRs that built v1:

- [#212](https://github.com/alenesteibar/askdoc/pull/212) — Add Claude Code `factory-run` skill and subagents
- [#213](https://github.com/alenesteibar/askdoc/pull/213) — Add plan reviewer and remove manual plan approval from `factory-run`
- [#214](https://github.com/alenesteibar/askdoc/pull/214) — Set model and effort for factory subagents
- [#215](https://github.com/alenesteibar/askdoc/pull/215) — Remove `git push` ask rule from Claude settings
- [#216](https://github.com/alenesteibar/askdoc/pull/216) — Scope `gh pr merge` block to the `factory-run` skill
- [#218](https://github.com/alenesteibar/askdoc/pull/218) — Scope factory permission guards to `factory-run` and implementer hooks
- **[#219](https://github.com/alenesteibar/askdoc/pull/219)** — **First real run:** Enforce authentication and ownership checks in `UsersController` and `DocumentsController`
- [#220](https://github.com/alenesteibar/askdoc/pull/220) — Add QA agent, guard hook, and `factory-run` QA flow
- [#221](https://github.com/alenesteibar/askdoc/pull/221) — Add Playwright MCP to the QA subagent
- **[#222](https://github.com/alenesteibar/askdoc/pull/222)** — **Allowlist & hardening:** Harden factory guard hooks, implementer cap, and QA notes
- [#223](https://github.com/alenesteibar/askdoc/pull/223) — Add severity rules to reviewer and plan-reviewer subagents
- [#224](https://github.com/alenesteibar/askdoc/pull/224) — Clean up factory hook leftovers
- [#225](https://github.com/alenesteibar/askdoc/pull/225) — Factory phase 1: validated structured subagent outputs
- [#226](https://github.com/alenesteibar/askdoc/pull/226) — Add readability and design conventions to `AGENTS.md` (and `implementer.md`)
- [#228](https://github.com/alenesteibar/askdoc/pull/228) — Machine-readable JSON block at the end of agent outputs
- [#230](https://github.com/alenesteibar/askdoc/pull/230) — Add `/factory-test-run` skill to test factory changes from a branch
- [#231](https://github.com/alenesteibar/askdoc/pull/231) — Run factory orchestrator skills on Sonnet by default
- [#232](https://github.com/alenesteibar/askdoc/pull/232) — Make `ui` QA a superset of `http` QA
- [#233](https://github.com/alenesteibar/askdoc/pull/233) — Add `pr-writer` subagent and `pr-body` builder for factory PRs
- [#234](https://github.com/alenesteibar/askdoc/pull/234) — Pass factory subagent inputs as files and contain Playwright output
- [#235](https://github.com/alenesteibar/askdoc/pull/235) — Require clean working tree before starting factory runs
- [#237](https://github.com/alenesteibar/askdoc/pull/237) — Tidy factory run folders: Playwright output per run, step numbering and file names
- [#238](https://github.com/alenesteibar/askdoc/pull/238) — Add protected paths check for factory runs
