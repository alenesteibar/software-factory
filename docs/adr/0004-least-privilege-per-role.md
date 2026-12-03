# 0004. Least privilege per role

Status: Accepted

## Context
Prompt instructions like "never edit files" or "never push" are soft: a model can ignore them under long contexts or prompt injection. Different factory roles need very different capabilities — a planner or reviewer only needs to read code, while an implementer needs to edit files and commit locally, and QA needs a browser against localhost.

## Decision
Grant each role only the tools it needs via harness-enforced tool allowlists (`tools` and `disallowedTools`) and attach role-specific `PreToolUse` hooks where Bash or MCP access is required:
- `planner`, `plan-reviewer`, `reviewer`, `pr-writer`: `Read`, `Grep`, `Glob` only (no `Edit`, `Write`, or `Bash`).
- `implementer`: file editing and `Bash`, with `implementer-guard.sh` blocking `git push`, `gh`, and `rm -rf`.
- `qa`: read-only tools, `Bash`, and an inline Playwright MCP server (`mcpServers` scoped only to `qa`, AskDoc [#221](https://github.com/alenesteibar/askdoc/pull/221)), with `qa-guard.sh` blocking `gh`, git writes, `rm -rf`, and production hosts.
- Every subagent disallows `Agent`, so no subagent can spawn others.
- Safety hooks live in the skill and agent definitions rather than global project settings (AskDoc [#216](https://github.com/alenesteibar/askdoc/pull/216), [#218](https://github.com/alenesteibar/askdoc/pull/218)), so normal manual sessions are not disrupted.

## Alternatives considered
- **Give every agent all tools and rely on prompt instructions.** Rejected because prompts are not a security boundary.
- **Put deny rules in shared `.claude/settings.json`.** Tried in AskDoc [#212](https://github.com/alenesteibar/askdoc/pull/212)–[#216](https://github.com/alenesteibar/askdoc/pull/216) and removed in [#218](https://github.com/alenesteibar/askdoc/pull/218) because global rules blocked legitimate manual work such as `git push --force-with-lease` after amending a commit.

## Consequences
- Read-only roles physically cannot modify files or run shell commands.
- Playwright browser tools exist only inside QA, keeping other agents' tool lists small and safe.
- Users must run the v1 skill in its own session and `/clear` afterwards because skill hooks remain active for the rest of the session.
