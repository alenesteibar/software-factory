# 0001. Skill first, then code

Status: Accepted

## Context
Building a software factory requires orchestrating several roles (planning, reviewing, implementing, running CI, QA, and writing PRs). Early on, it was unclear which steps an LLM could follow reliably from instructions and which steps needed deterministic code. Writing a full orchestrator in Ruby from day one would have slowed iteration while the workflow itself was still changing.

## Decision
Start with a Markdown skill (`.claude/skills/factory-run/SKILL.md`) where the main Claude Code session acts as the orchestrator. Log every run and its deviations, and move a step into tested Ruby code only when logs show the model drifting or when determinism is required for safety (output validation in AskDoc [#225](https://github.com/alenesteibar/askdoc/pull/225)/[#228](https://github.com/alenesteibar/askdoc/pull/228), PR assembly in [#233](https://github.com/alenesteibar/askdoc/pull/233), protected path checks in [#238](https://github.com/alenesteibar/askdoc/pull/238)).

## Alternatives considered
- **Write a Ruby or Python orchestrator from day one.** Rejected because the roles, handoffs, and stop rules changed rapidly across the first two dozen PRs; editing Markdown let us test ideas in minutes instead of rewriting a state machine.
- **Keep everything as prompts forever.** Rejected because bookkeeping (round caps, output validation, assembling exact diffs, checking protected paths) is cheap to make deterministic and costly when an LLM gets it wrong.

## Consequences
- Fast early iteration on the pipeline and role definitions.
- Real run logs (starting with issue #209 / PR [#219](https://github.com/alenesteibar/askdoc/pull/219)) directly drove which deterministic components were built first.
- Until v2 replaces the skill loop with a Ruby orchestrator, loop limits and step sequencing remain instructions rather than code.
