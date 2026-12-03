# 0005. Allowlist instead of denylist for commands

Status: Accepted

## Context
The initial orchestrator hook (`factory-guard.sh`) used a denylist to block `gh pr merge`. During the security review in the study report, testing showed that `gh api -X PUT .../pulls/N/merge` bypassed the denylist — and because the repository's GitHub ruleset required 0 approvals, the factory's `gh` token could have merged its own PR.

## Decision
Switch `gh` enforcement in `factory-guard.sh` from a denylist to an allowlist (AskDoc [#222](https://github.com/alenesteibar/askdoc/pull/222)): only `gh issue view` and `gh pr create` are permitted, and every other `gh` subcommand (`gh pr merge`, `gh api`, `gh repo`, etc.) is blocked.

## Alternatives considered
- **Expand the denylist to also block `gh api` and `gh pr edit`.** Rejected because denylists are a losing game against CLI flags, aliases, and subcommands; new dangerous subcommands remain allowed by default.
- **Remove `gh` access from the orchestrator entirely.** Rejected in v1 because the orchestrator must fetch the issue and open the PR; in v2, the Ruby orchestrator itself will make those two `gh` calls directly so no LLM ever touches `gh`.

## Consequences
- Blocks `gh pr merge`, `gh api`, and any other unexpected `gh` call by default.
- Because the allowlist checks every occurrence of `gh` in a command, `gh pr create` must use `--body-file` rather than an inline body that might mention `gh`.
- Destructive git operations (`git push --force`, pushing to `main`, `rm -rf`) are still guarded by pattern checks and backed by the GitHub ruleset on `main`.
