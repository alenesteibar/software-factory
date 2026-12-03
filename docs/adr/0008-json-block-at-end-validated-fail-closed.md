# 0008. JSON block at the end of agent outputs, validated, fail closed

Status: Accepted

## Context
Originally, subagents put a free-text verdict line (`STATUS:`, `VERDICT:`, `QA:`) at the top of their Markdown response, and the orchestrator read the text to decide what to do next. Putting the decision first forced the model to commit to a verdict before analysing the code or diff, and parsing free-text verdicts in an LLM invited subtle drift (such as approving despite a blocking issue or misreading a malformed header).

## Decision
Require `planner`, `plan-reviewer`, `reviewer`, and `qa` to write their Markdown analysis first and end their response with exactly one fenced ` ```json ` block containing structured fields, with nothing after it (AskDoc [#225](https://github.com/alenesteibar/askdoc/pull/225), [#228](https://github.com/alenesteibar/askdoc/pull/228)). Validate every `output.md` with deterministic Ruby validators (`bin/validate-output <kind> <step>/output.md`), which write `output.json` and exit:
- `0`: valid and proceed (`PROCEED`, `APPROVED`, `PASS`)
- `1`: valid stop or loop (`STOP_*`, `CHANGES_REQUESTED`, `FAIL`)
- `2`: invalid output (`INVALID`) — fail closed, stop the run immediately, and never retry or repair the output.

The validators also check internal consistency (for example, `APPROVED` with a `blocking` issue, or `PASS` with a `passed: false` check, is rejected as `INVALID`).

## Alternatives considered
- **Keep a YAML header or verdict line at the top of the response.** Tried in AskDoc [#225](https://github.com/alenesteibar/askdoc/pull/225) and replaced in [#228](https://github.com/alenesteibar/askdoc/pull/228) because deciding at the end lets the model analyse first and decide after.
- **Ask the orchestrator to repair or retry malformed JSON.** Rejected because silently fixing a broken agent output hides prompt or schema regressions; failing closed surfaces them immediately.

## Consequences
- Reasoning happens before the verdict is emitted, improving decision quality.
- Every routing decision in the pipeline is backed by a deterministic, unit-tested Ruby validator and a durable `output.json` record.
- Formatting mistakes by a subagent stop the run early instead of cascading into wrong branches of the workflow.
