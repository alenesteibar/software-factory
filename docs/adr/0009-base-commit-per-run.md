# 0009. Base commit per run

Status: Accepted

## Context
Early runs diffed against `main` (`git diff main...HEAD`). That broke down as soon as we tested factory changes from a feature branch (`/factory-test-run`, AskDoc [#230](https://github.com/alenesteibar/askdoc/pull/230)): diffing against `main` mixed the factory branch's own changes into the reviewer's diff, QA's diff, the PR body's changed-files list, and protected-path checks. In addition, uncommitted changes in the working tree before a run could leak into the implementer's commits.

## Decision
Require a clean working tree (`git status --porcelain` must be empty, AskDoc [#235](https://github.com/alenesteibar/askdoc/pull/235)) before starting a run. Immediately after creating the run branch, record `git rev-parse HEAD` in `<run dir>/base-sha`. Every diff in the run — for `reviewer`, `qa`, `pr-writer`, `bin/pr-body`, and `bin/check-paths` — is computed as `git diff <base-sha>...HEAD`.

## Alternatives considered
- **Always diff against `main`.** Rejected because it makes testing factory changes on a branch impossible without polluting every diff and triggering false positives on protected paths.
- **Exclude factory paths from `git diff main...HEAD`.** Rejected because path exclusions hide real edits if an implementer actually touches factory files.

## Consequences
- Every diff in a run contains strictly the commits created during that run, whether started from `main` or from a test branch.
- Starting with uncommitted local edits fails fast instead of silently mixing unrelated work into the PR.
- `bin/pr-body` and `bin/check-paths` share the same `base-sha` source of truth.
