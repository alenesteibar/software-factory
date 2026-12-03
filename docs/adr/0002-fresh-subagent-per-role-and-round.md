# 0002. Fresh subagent per role and round

Status: Accepted

## Context
A single long-running agent conversation accumulates tool outputs, failed attempts, and earlier assumptions. As the context window fills with noise, quality drops, and an agent that wrote a plan or a piece of code tends to defend its own choices when asked to review or fix it.

## Decision
Run every role (planner, plan-reviewer, implementer, reviewer, QA, pr-writer) as a separate subagent with an empty context window, and start a fresh subagent on every retry round instead of resuming the previous one. Each role also uses a model and effort level matched to its job (Opus with high effort for plan-reviewer and reviewer; Sonnet for planner, implementer, QA, and pr-writer, set in AskDoc [#214](https://github.com/alenesteibar/askdoc/pull/214)).

## Alternatives considered
- **One conversation doing everything.** Rejected because context pollution degrades output quality and eliminates independence between planning, coding, and reviewing.
- **Reusing the same subagent across fix rounds.** Rejected because carrying failed attempts forward anchors the model on its first approach and bloats its context.

## Consequences
- Every review and fix round starts clean, seeing only the explicit inputs prepared for that step.
- Intermediate tool calls (such as 60 turns of implementer edits and spec runs) never pollute the orchestrator's context.
- Token usage is higher because each fresh subagent re-reads relevant files from the repository.
