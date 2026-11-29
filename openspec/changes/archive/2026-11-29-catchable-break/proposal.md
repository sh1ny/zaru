# Proposal

## Why

Zaru lets `break` bypass `try` and `?`, unlike jq 1.8.2. This first change in M2 (Library completeness) removes the documented `break` divergence while preserving the pinned conformance floor.

## What Changes

- **BREAKING:** `try` can catch a lexical `break` that reaches it, and `?` can suppress that break. Without an intervening handler, the target label still ends only its own body.
- Remove the `break` divergence from `docs/compat.md` and update the execution contract in `docs/api.md`. Leave the syntax and diagnostics resource bounds unchanged.
- Keep halt signals outside `try` and `?`, as required by ADR 0004. Implementing `halt` and `halt_error` remains out of scope, along with new builtins, corpus changes, and M2 reclassification.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `filter-execution`: Match jq 1.8.2's break handling, including the catch value and when the target label still handles the break.

## Impact

The evaluator, execution tests, and compatibility and API docs change. Public Dart signatures and dependencies stay the same. No pinned case catches a break, so browser-safe tests assert outputs recorded from native jq 1.8.2. The unchanged conformance gate checks for regressions, including its existing lexical-break fixtures.

## Decision Making

DECISION_MAKING: important
- **Source:** user, "decisions the workflow marks important"

### S1: Keep the pinned corpus unchanged

- **Choice:** Use focused browser-safe tests with outputs captured from native jq 1.8.2 for catchability. Run the unchanged pinned corpus through the gate for regression coverage.
- **Rejected:** Altering the pinned fixtures breaks corpus provenance. Relying on them alone does not exercise an intercepted break.
- **Reversal cost:** low
- **Important:** yes, this sets the acceptance evidence for the behavior change.
- **Chosen by:** user

### S2: Use Codex for local review gates

- **Choice:** Use a worktree-only settings override to run the local design and pre-ship reviews through Codex.
- **Rejected:** The default subagent route conflicts with this dispatch's no-helper rule. The project settings need no change.
- **Reversal cost:** low
- **Important:** yes, this changes the reviewer for both required gates.
- **Chosen by:** user

### S3: Limit the change to the M2 brief

- **Choice:** Match jq 1.8.2 for caught break and leave host halt builtins to their roadmap change.
- **Rejected:** Implementing halt here would change another change's scope and introduce a host contract outside this brief.
- **Reversal cost:** medium
- **Important:** yes, this defines the behavior and the public boundary.
- **Chosen by:** user

## Branch gate

Orca created `feat/catchable-break` before planning. Specwright's normal gate first rejected the worktree because it lacked local jj metadata. The approved manual gate initialized colocated jj here, fetched and verified `origin/main` at `60283de9fab5108167e8eaec9edc5de4b9ac21b7`, and put the existing feature bookmark at that commit. Neither main archive contained `catchable-break`. Specwright 0.39.1 was verified against its release SHA-256 and bootstrapped in this worktree only. The unrelated `.omp/config.yml` is excluded from the change.
