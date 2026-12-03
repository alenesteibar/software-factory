# 0007. Issue as spec and approval; plan-reviewer replaces human plan approval

Status: Accepted

## Context
The initial factory design paused after planning to ask a human to approve the plan before implementation. That human checkpoint made unattended runs impossible and duplicated effort: the user had already written acceptance criteria in the GitHub issue and would still review and merge the final pull request.

## Decision
Treat the GitHub issue as both the specification and the user's approval to proceed. Replace manual plan approval with an independent `plan-reviewer` subagent on Opus with high effort (AskDoc [#213](https://github.com/alenesteibar/askdoc/pull/213)) that checks the plan against eight explicit criteria (problem confirmed at `file:line`, acceptance criteria coverage, all entry points, scope, negative tests, simplicity, risks, and QA mode). Allow at most one plan revision; if the second plan review still has blocking issues, stop and report to the user. The human remains the sole merger of the PR.

## Alternatives considered
- **Keep manual plan approval.** Rejected because it turns the factory into an interactive wizard and prevents unattended or CI-triggered runs.
- **Skip plan review altogether and go straight from planner to implementer.** Rejected because catching a missing entry point or missing negative test during planning is far cheaper than discovering it after implementation and CI.

## Consequences
- A run can go from issue to PR with zero human intervention.
- Quality depends heavily on writing clear, testable acceptance criteria in the GitHub issue.
- Only the human merges the PR, keeping final accountability outside the factory.
