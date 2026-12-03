# 0011. Protected paths

Status: Accepted

## Context
Even with tool allowlists and Bash hooks, the `implementer` can edit any file in the repository. Without a path boundary, a run could silently modify CI workflows (`.github/**`), `bin/ci`, `Gemfile`, credentials, `.env*`, or the factory's own rules and hooks (`.claude/**`, `factory/**`) — either by mistake or via prompt injection in an issue body.

## Decision
Define two path lists in `config.yml` and enforce them with a deterministic Ruby script `bin/check-paths <run dir> [--allow-protected]` (AskDoc [#238](https://github.com/alenesteibar/askdoc/pull/238)):
- `protected_paths`: sensitive files (`.github/**`, `bin/ci`, `Gemfile`, `Gemfile.lock`, `config/credentials*`, `config/*.key`, `.env*`, plus factory paths). Touching them stops the run with exit code `2` unless the issue carries the `factory:allow-protected` label, in which case `bin/check-paths` exits `1` and `bin/pr-body` prepends a `[!WARNING]` banner listing the touched files.
- `never_allowed`: factory code and configuration (`.claude/**`, `factory/**`). Touching them always exits `2` and stops the run, even with `factory:allow-protected`.

Run `bin/check-paths` after every implementer round and again right before opening the PR. Fail closed on missing or invalid `config.yml`, missing `base-sha`, or `git diff` errors.

## Alternatives considered
- **Rely on the reviewer and PR review to catch sensitive file edits.** Rejected because an LLM reviewer can miss a subtle CI or hook change, and the factory should refuse to open a PR that modifies its own safety guards.
- **Block sensitive paths in a PreToolUse Edit/Write hook.** Rejected as the sole mechanism because the implementer also has `Bash` and could still edit files via shell commands; checking `git diff <base-sha>...HEAD` catches every change regardless of how it was made.

## Consequences
- The factory cannot modify its own instructions, hooks, or validators during a run.
- Intentional changes to `Gemfile` or CI workflows are still possible when explicitly opt-in via the `factory:allow-protected` label, and are highlighted at the top of the PR.
- `git diff --name-only --no-renames -z` ensures non-ASCII paths and renames cannot bypass glob matching.
