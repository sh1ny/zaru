# Design

## Triage

| Trigger | Applies? | Evidence |
|---|---|---|
| T1 Components | No | Both handlers already live in `lib/src/engine/machine.dart:1255-1281,1407-1422`. No new component. |
| T2 State | Yes | The change affects the raise transition of the four-mode machine in `lib/src/engine/machine.dart:56-59,153-191`. |
| T3 Concurrency | No | `Machine.advance` is a synchronous pull in `lib/src/engine/machine.dart:149-162`. |
| T4 Boundaries | Yes | A caught break can become ordinary JSON output through the existing handler input path in `lib/src/engine/machine.dart:1273-1278`. |
| T5 Volume | Yes | A generator can activate labels repeatedly. Backtracking stores live work in `lib/src/engine/machine.dart:127-129,166-171`. |
| T6 Risk | No | The change stays in the private evaluator and introduces no host access or persistence. `docs/adr/0004-pure-core-host-edges.md:20-24,44-50` keeps host behavior separate. |

TIER: FULL

## Context

The compiler resolves labels lexically and lowers `try` to `TryOp` (`lib/src/engine/compiler.dart:390-398,410-413,502-506`). The machine gives a label activation an opaque identity (`lib/src/engine/machine.dart:1395-1400`) and records a separate unwind signal (`lib/src/engine/machine.dart:182-191`). The try marker skips that signal (`lib/src/engine/machine.dart:1265-1278`). Its exit frame marks errors raised by downstream code so that a completed handler cannot catch them (`lib/src/engine/machine.dart:1218-1252`). Label bodies do not yet use that exit barrier (`lib/src/engine/machine.dart:1395-1400`).

Native jq 1.8.2 outputs `{"__jq":0}` when a handler catches a break to the first label activation. Later activations get consecutive IDs whether or not an earlier break was caught. The target label ends if the catch handler rethrows its break object with `error(.)`. A downstream rethrow after the label body yields is outside that label. These are CLI observations, not a port of jq's implementation. `proposal.md` records the evidence and scope decisions.

## Decisions

### D1: Match the observed break contract

- **Choice:** A `try` reached inside its body may catch the break object. A handlerless `try` or `?` discards the failed body, and an active target label still consumes an uncaught or rethrown break. A label uses a zero-based activation number local to each iterator. The number advances when the label runs, even when the body never breaks.
- **Rejected:** Keep opaque breaks uncatchable or map them to a string. Both disagree with native jq output, and a string would break `catch .__jq` and `catch error(.)`.
- **Reversal cost:** medium. The observed JSON value and ordering become covered compatibility behavior.
- **Important:** yes, this changes what consumers see.
- **Chosen by:** user, through the jq 1.8.2 requirement and approval of captured-output regressions.

### D2: Reuse the current unwind and exit barrier

- **Choice:** Store the activation number in the existing lexical environment and unwind register. A lexical `break` sets that register directly, without throwing a Dart exception. Only an explicit handler materializes the immutable single-field jq object. An active label recognizes its own lexical break or an equal one-field error object, using the computed-number comparison for its ID. Reuse the try exit frame for labels and count completed exits before either marker handles an error. Keep the destructuring retry marker's handling of bare lexical breaks unchanged. Keep the Dart exception boundary restricted to `JqError`.
- **Rejected:** Pass label objects through every activation and raise each break as a `JqError`. That allocates an object for labels that never break and changes which failures the separate `?//` retry marker handles. A second unwind stack would duplicate the ordering of live choice points.
- **Reversal cost:** low. This only changes the representation inside `Machine`.
- **Important:** no. The representation preserves D1's contract and adds no shared interface.
- **Chosen by:** agent.

### Decision summary

| # | Decision | Choice | Rejected | Reversal cost | Important | Chosen by |
|---|---|---|---|---|---|---|
| S1 | Direct proof | Captured jq 1.8.2 outputs plus unchanged corpus gate | Corpus-only proof or fixture edits | Low | Yes | User |
| S2 | Local review route | Codex with a worktree-only override | Default subagent or committed override | Low | Yes | User |
| S3 | Scope | Catchable break; no halt builtins | Deliver a later host feature here | Medium | Yes | User |
| D1 | Break behavior | Match jq 1.8.2 handler boundaries and value | Keep an opaque or differently shaped break | Medium | Yes | User |
| D2 | Machine representation | Per-iterator activation number and shared exit barrier | Eager label objects or a second unwind stack | Low | No | Agent |

## Assumptions

None.

## Carried constraints

- **C1:** Halt signals are not catchable when the host builtins are implemented. Kind: invariant. Destination: spec: specs/filter-execution/spec.md → Requirement: Distinguish runtime errors from control flow.
- **C2:** Label catch values and handler boundaries match jq 1.8.2. Kind: invariant. Destination: spec: specs/filter-execution/spec.md → Requirement: Distinguish runtime errors from control flow.
- **C3:** A completed handler must be skipped when an error originates in the continuation of a yielded result. Kind: invariant. Destination: doc comment: `lib/src/engine/machine.dart` `_PassThrough`.

## Diagrams

```mermaid
stateDiagram-v2
    Evaluate --> Return: result
    Return --> Backtrack: next pull
    Backtrack --> Evaluate: next choice
    Evaluate --> Unwind: data error or break
    Return --> Unwind: continuation error
    Unwind --> Evaluate: active explicit catch
    Unwind --> Backtrack: active suppressor or matching label
    Unwind --> Terminal: no handler
    Backtrack --> Terminal: no choice
```

```mermaid
sequenceDiagram
    participant Consumer as Dart consumer
    participant Machine as Evaluation machine
    participant Handler as jq catch filter
    Consumer->>Machine: pull result
    Machine->>Handler: intercepted break as jq object
    Handler-->>Machine: zero or more values
    Machine-->>Consumer: next value, if any
```

## State and ownership

| State | Owner | Lifetime | Invalidation or rebuild | Authoritative copy |
|---|---|---|---|---|
| Next label number | One `Machine` for each iterator | One run | Starts at zero in a new machine; backtracking never rewinds it | Machine counter |
| Label activation number | Machine creates it; the environment and marker only read it | Live lexical activation and its saved choices | Drop the exited pieces when backtracking or unwinding | Number stored at activation |
| In-flight error or break and completed exits | Machine unwind path | Until a handler consumes it or the iterator terminates | A new raise sets its own error state and resets the exit counter | Machine registers |

## Failure and visibility

| Component | Failure | Recovery | Retry safe? | Who finds out |
|---|---|---|---|---|
| Machine | A break or data error interrupts a body after it emitted results | Discard pending choices within that body; run the active handler or unwind to the label | A fresh iterator starts over; a terminal iterator does not retry | jq catch filter or Dart consumer |
| Machine | A non-jq host error escapes | Do not reinterpret it as a jq value | No automatic retry | Dart consumer |

## Resource bounds

| State or work | Bound | At the bound | Timeout | At 10x / 100x |
|---|---|---|---|---|
| Label registers | One counter per iterator and one number per live activation | No retained history of completed labels | None | Total activations do not increase retained history |
| Choice exits | One reference to the existing pass-through marker per pending handler exit | The current pull and unwind rules discard completed choices | None | Work is proportional to choices actually crossed |
| Caught value | One fixed-size object per break caught by an explicit handler | The ordinary value lifetime applies; the machine keeps no cache | None | Only output or other live jq code can retain a caught value |

## Flow and state gaps

- Results emitted before the break stay visible. The body does not resume after catch.
- A catch handler is not protected by its own `try`. If it rethrows, the next active handler sees the error. A completed label does not consume an error from downstream code.
- Separate iterators share the compiled program but not activation numbers or unwind registers. There are no asynchronous events, stale records or restart recovery.

## Mechanism ledger

| Mechanism | Built? | Why | Evidence that would change the call |
|---|---|---|---|
| Shared exit barrier for `try` and label | Yes | Native jq passes a downstream rethrow by the completed label | A different pinned jq contract would require revisiting both markers |
| Lazy break value | Yes | Ordinary breaks and `?` suppression do not need an object | An operation that observes the value before explicit catch would require earlier materialization |
| New halt signal or general exception interception | No | The current compiler does not implement halt (`lib/src/engine/builtin_names.dart:95-97`); ADR 0004 requires a separate signal | The roadmap's host-builtins change owns that implementation |

## Risks and trade-offs

Miscounting completed exits can swallow a downstream error or bypass an active outer handler. The test map covers both exits and a rethrow through nested labels. Reusing the guard preserves lazy backtracking without adding a second stack.

## ADRs

- **In force, constraining this change:** ADR 0002 and ADR 0004. This change reverses the M1 design's specific no-catch decision, as scheduled by `openspec/architecture.md:5-8`.
- **To record during apply:** none. The public behavior belongs in `filter-execution`; the other ADRs stay unchanged.
