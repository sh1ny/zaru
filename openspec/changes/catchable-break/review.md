# Review

## Metadata

- **Round:** 3
- **Prior round:** Both required changes for item 147 were applied.
- **Reviewer:** Codex
- **Reviewed:** Proposal, FULL design, prior review, `filter-execution` spec delta, Dart unit test skill, and existing iterator tests. Ran the break scenarios against native jq 1.8.2. Checked Dart iterator termination against the spec and existing test pattern. No files were written.

## Findings

### Critical (blocking)

None.

### Moderate

None. The clarified Context paragraph correctly ties `{"__jq":0}` to a caught break targeting the first label activation. The activation-order example confirms that an earlier label that never breaks still takes ID `0`, so the first caught break carries ID `1`. This matches D1. The design remains scoped to `try` and postfix `?` catching `break`. [Design](F:/Dev/Orca/Workspace/zaru/catchable-break/openspec/changes/catchable-break/design.md:20) · [Activation-order scenario](F:/Dev/Orca/Workspace/zaru/catchable-break/openspec/changes/catchable-break/specs/filter-execution/spec.md:28)

### Suggestions

None.

## Verdict

VERDICT: APPROVE_WITH_CHANGES

## Required Changes

1. Applied. Both equality scenarios catch and rethrow an actual `break`. Native jq yielded `[9]` for the numerically equal ID `0.0` and `[{"__jq":0,"extra":1},9]` when the extra field prevented a match. [Rethrow scenarios](F:/Dev/Orca/Workspace/zaru/catchable-break/openspec/changes/catchable-break/specs/filter-execution/spec.md:36)
2. Applied. The downstream rethrow uses `. == 1`. Native jq emitted `1` and reported the uncaught `{"__jq":0}` error. The Dart scenario specifies that the first `moveNext()` exposes `1`, the second throws `ZaruRuntimeError` carrying `{"__jq":0}`, and the third returns `false`. The existing iterator tests support that assertion pattern. [Terminal iterator scenario](F:/Dev/Orca/Workspace/zaru/catchable-break/openspec/changes/catchable-break/specs/filter-execution/spec.md:46) · [Iterator tests](F:/Dev/Orca/Workspace/zaru/catchable-break/test/unit/errors_test.dart:28)

CHANGES_APPLIED: yes

## Rebuttals

None.