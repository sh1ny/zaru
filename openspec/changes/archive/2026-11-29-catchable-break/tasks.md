# Tasks

## Test map

| Requirement | Scenario | Test file | Test name | State |
|---|---|---|---|---|
| Distinguish runtime errors from control flow | Catch after an earlier result | `test/unit/errors_test.dart` | Catch after an earlier result | green |
| Distinguish runtime errors from control flow | Error without catch | `test/unit/errors_test.dart` | Error without catch | green |
| Distinguish runtime errors from control flow | Failed iterator is terminal | `test/unit/errors_test.dart` | Failed iterator is terminal | green |
| Distinguish runtime errors from control flow | Catch receives the break value | `test/unit/errors_test.dart` | Catch receives the break value | green |
| Distinguish runtime errors from control flow | Suppression leaves alternatives outside the protected body | `test/unit/errors_test.dart` | Suppression leaves alternatives outside the protected body | green |
| Distinguish runtime errors from control flow | Label numbers follow activation order | `test/unit/errors_test.dart` | Label numbers follow activation order | green |
| Distinguish runtime errors from control flow | A rethrown break reaches the active target label | `test/unit/errors_test.dart` | A rethrown break reaches the active target label | green |
| Distinguish runtime errors from control flow | A rethrow must equal the break value | `test/unit/errors_test.dart` | A rethrow must equal the break value | green |
| Distinguish runtime errors from control flow | Completed handlers do not catch errors from their continuation | `test/unit/errors_test.dart` | Completed handlers do not catch errors from their continuation | green |
| Distinguish runtime errors from control flow | A downstream rethrow is a terminal runtime error | `test/unit/errors_test.dart` | A downstream rethrow is a terminal runtime error | green |

## 1. Match jq catch and label unwinding

- [x] 1.1 Add the mapped browser-safe regressions using captured native jq 1.8.2 outputs. Run the errors test file before changing the evaluator. Confirm it fails on catchability, not setup or compilation.
- [x] 1.2 Implement the handler and label behavior in the existing unwind path. Rerun the errors and control test files, including the unchanged error and lexical label cases. Flip the mapped scenarios to green.
- [x] 1.3 Remove the old `break` divergence, document the current boundary in `docs/api.md` and `openspec/architecture.md`, and keep the corpus and its floor unchanged. Verify with format and strict OpenSpec validation and check that the diff does not touch pinned conformance files.

## Workflow follow-up

- Verify the pinned corpus with `mise run conformance-gate`. If the gaming check forbids the local run, verify that the `conformance-gate` CI job runs the same command and passes on the PR head. Check the VM and both browser jobs too.
- Complete the pre-ship review, ship and watch the PR, then sync and archive on the PR branch. Leave the merge to the owner.
