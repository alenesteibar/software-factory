# 0006. Hooks fail closed

Status: Accepted

## Context
Under Claude Code's `PreToolUse` hook contract, exit code `0` allows a tool call, exit code `2` blocks it, and any other non-zero exit code (such as `1` from a missing binary, a syntax error, or a failed `source`) is treated as a non-blocking error and lets the tool call proceed. An early incident before AskDoc [#218](https://github.com/alenesteibar/askdoc/pull/218) showed how easily a broken parser environment (an uninstalled rbenv Ruby) can cause hooks to error out.

## Decision
Every guard hook starts with `set -euo pipefail` and installs an `EXIT` trap (`trap 'rc=$?; (( rc == 0 )) || exit 2' EXIT`, added in AskDoc [#222](https://github.com/alenesteibar/askdoc/pull/222)) so that any unexpected failure — unparseable JSON, missing helper script, or runtime error — exits with `2` and blocks the tool call. `read-command.sh` prefers `jq` and falls back to `ruby -rjson`, failing closed if neither can parse the payload.

## Alternatives considered
- **Fail open on hook errors (default exit 1).** Rejected because a broken hook would silently disable all safety guards while the factory keeps running.
- **Only handle JSON parse errors explicitly.** Tried first in AskDoc [#218](https://github.com/alenesteibar/askdoc/pull/218), but the study report noted that any other error (such as failing to source `read-command.sh`) would still exit `1` and allow the command.

## Consequences
- Any bug or environment problem in a hook immediately halts the factory with a visible `BLOCKED:` message instead of silently letting unsafe commands run.
- Hooks must be covered by automated tests (including harmless commands that must exit `0`) so a bug does not accidentally lock up the pipeline.
