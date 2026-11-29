# Review

## Metadata

- **Round:** 4
- **Prior round:** Both required changes for zaru item 147 were applied and verified.
- **Reviewer:** Codex
- **Reviewed:** The `catchable-break` proposal, design, existing review, spec delta, main filter-execution spec, architecture link, ADR 0004, and installed Dart unit-test skill. Verification was limited to the documentation correction.

## Findings

### Critical (blocking)

None.

### Moderate

None. C1 points to "Distinguish runtime errors from control flow," which explicitly keeps halt signals outside `try` and postfix `?` and agrees with ADR 0004. The requirement and its scenarios match the reviewed delta verbatim, and the architecture link now leads to that contract. The correction preserves the agreed native jq 1.8.2 scope and owner decisions. [C1](design.md#carried-constraints), `openspec/specs/filter-execution/spec.md:46`, `openspec/architecture.md:7`, `docs/adr/0004-pure-core-host-edges.md:44`.

### Suggestions

None.

## Verdict

VERDICT: APPROVE_WITH_CHANGES

## Required Changes

1. Applied. Both equality scenarios catch and rethrow an actual `break`. Native jq 1.8.2 yielded `[9]` when the rethrown ID was numerically equal to `0.0` and `[{"__jq":0,"extra":1},9]` when an extra field prevented a match. Both scenarios are preserved in the main spec. [Rethrow scenarios](specs/filter-execution/spec.md#a-rethrow-must-equal-the-break-value)
2. Applied. The downstream rethrow uses `. == 1`. Native jq 1.8.2 emitted `1` and reported the uncaught `{"__jq":0}` error. The synced Dart scenario preserves the three pulls verified in the prior review: the first exposes `1`, the second throws `ZaruRuntimeError` carrying `{"__jq":0}`, and the third returns `false`. [Terminal iterator scenario](specs/filter-execution/spec.md#a-downstream-rethrow-is-a-terminal-runtime-error), `test/unit/errors_test.dart:28`.

CHANGES_APPLIED: yes

## Rebuttals

None.

## Pre-ship disposition

The owner waived Codex pre-ship finding F1 for `0ce18048cfb3`. Bare `break`
under destructuring `?//` is outside item 147, and the changed `try` catch
and rethrow already matches jq. [Issue #7](https://github.com/sh1ny/zaru/issues/7)
tracks the bare-break case and records the reviewer's reproducer.