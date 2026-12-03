# 0003. Reviewer never sees the plan

Status: Accepted

## Context
If the planner misses an entry point, misreads a requirement, or makes a flawed assumption, the implementer will faithfully implement that mistake. A code reviewer who reads the plan or the implementer's explanation is primed to check whether the code matches the plan rather than whether it solves the issue.

## Decision
Pass only the GitHub issue (`issue.md`), the run diff (`diff.patch`), and (on later rounds) the reviewer's own previous issue list to the `reviewer` subagent. Never pass the plan or the implementer's reasoning.

## Alternatives considered
- **Pass the plan and implementer summary to the reviewer.** Rejected because it creates confirmation bias: the reviewer validates the planner's intent instead of independently verifying the code against the issue.
- **Skip code review and rely only on CI.** Rejected because CI only catches what linters and tests already cover, not missing acceptance criteria, security gaps, or out-of-scope edits.

## Consequences
- The reviewer judges the actual diff against the issue and codebase on its own merits, catching mistakes that survived both planning and plan review.
- The reviewer must spend a few extra turns reading surrounding code to understand context instead of taking the plan's word for it.
- In v1, this isolation is enforced by orchestrator instructions (the reviewer still has `Read` access to the repo); in v2, the Ruby orchestrator controls the exact inputs structurally.
