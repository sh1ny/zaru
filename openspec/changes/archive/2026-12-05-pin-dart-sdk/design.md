# Design

## Triage

| Trigger | Applies? | Evidence |
|---|---|---|
| T1 Components | No | The change updates the existing mise and package settings, not the jobs that invoke them (`mise.toml:1-2,60-61`, `.github/workflows/ci.yml:16-28`). |
| T2 State | No | The existing lockfile can record the new SDK floor without a new cache, format, or state machine (`pubspec.lock:404-405`). |
| T3 Concurrency | No | The change does not add jobs or steps to the existing CI workflow (`.github/workflows/ci.yml:10-28,30-47,49-77,79-119`). |
| T4 Boundaries | Yes | The package SDK constraint changes which toolchains can resolve zaru (`pubspec.yaml:11-12`). |
| T5 Volume | No | The toolchain entry names one SDK and the change adds no work per input (`mise.toml:1-2`). |
| T6 Risk | Yes | The proposal selects an SDK with an upstream TLS fix. The current toolchain entry does not name a fixed version (`mise.toml:1-2`). |

TIER: FULL

## Context

`mise.toml:1-2` selects `latest`, while `pubspec.yaml:11-12` and `pubspec.lock:404-405` record different minimum Dart versions. Each Dart CI job installs its SDK through mise (`.github/workflows/ci.yml:16-20,39-43,54-58,69-73,86-90,104-108`). The `checks` job installs dependencies and runs analysis and the normal tests (`.github/workflows/ci.yml:21-28`), using the package install task that enforces the lockfile (`mise.toml:60-61`).

## Decisions

### D1: Keep SDK selection in mise

- **Choice:** Pin the newest stable Dart 3.13.x, which was 3.13.7 on December 5, 2026. CI continues reading the same file through `mise install`.
- **Rejected:** Add a second pin to the workflow. It could disagree with the one contributors use.
- **Reversal cost:** low
- **Important:** yes, because the SDK setting changes locally and in CI.
- **Chosen by:** user

### D2: Declare the supported SDK range separately from the exact toolchain pin

- **Choice:** Set `environment.sdk` to `^3.13.7` and update `pubspec.lock`'s `sdks.dart` from `">=3.13.0 <4.0.0"` (`pubspec.lock:405`) to `">=3.13.7 <4.0.0"`. Edit that one generated value to match the intersection of the root SDK range and the locked dependencies' SDK range. Verify the range explicitly and run `mise run pub` under the pinned SDK to check the lockfile without changing package versions or hashes.
- **Rejected:** Let the mise pin stand alone. That leaves a lower minimum for package resolution outside mise.
- **Reversal cost:** low
- **Important:** yes, because the SDK floor changes which toolchains can resolve the package.
- **Chosen by:** user

### Decision summary

| # | Decision | Choice | Rejected | Reversal cost | Important | Chosen by |
|---|---|---|---|---|---|---|
| S1 | Limit the change to issue #3 | Pin a fixed 3.13.x and raise the minimum | Upgrade to 3.14 or bump zaru | low | yes | user |
| D1 | SDK selection | One exact mise pin shared by CI and contributors | Separate CI pin | low | yes | user |
| D2 | SDK compatibility | Dart `^3.13.7` and lockfile floor `>=3.13.7` | Leave the package floor unchanged | low | yes | user |

## Assumptions

None.

## Carried constraints

- **C1:** Do not lower the SDK pin or floor below Dart 3.13.7, the first stable fix for GHSA-frr6-h895-5pxp. Because the pin is exact, adopting a later SDK security fix requires updating it explicitly. Kind: invariant. Destination: doc comment: `mise.toml` `[tools].dart`.

## Diagrams (FULL)

```mermaid
flowchart LR
    M[mise.toml exact SDK pin] --> I[mise install in CI or locally]
    I --> D[Dart 3.13.7]
    D --> P[Pub dependency resolution]
    S[pubspec.yaml SDK floor] --> P
    L[pubspec.lock resolved packages and SDK range] --> P
```

## State & Ownership (FULL)

| State | Owner (sole writer) | Lifetime | Invalidation / rebuild | Authoritative copy |
|---|---|---|---|---|
| Exact SDK selection | `mise.toml` | Until the next SDK pin change | `mise install` resolves the updated pin | `mise.toml` |
| Minimum compatible SDK | `pubspec.yaml` | Until the next floor change | Pub checks the running SDK during resolution | `pubspec.yaml` |
| Locked solution | `pubspec.lock` | Until the manifest or resolved packages change | Update only `sdks.dart` to `">=3.13.7 <4.0.0"` and verify with `mise run pub` | `pubspec.lock` |

## Failure & Visibility (FULL)

| Component | Failure | Recovery | Retry safe? | Who finds out |
|---|---|---|---|---|
| mise | The pinned SDK cannot install | Fix the install error and use the same pin | Yes | Contributor or CI job |
| Pub | The SDK does not meet the floor or the locked solution is invalid | Select the pinned SDK or correct the lockfile to match the manifest | Yes | Contributor or dependency install step in CI |

## Resource Bounds (FULL)

The change adds no queues, transfers, or caches. Each invocation selects one SDK, even at 10 or 100 times the number of invocations. Download sizes, timing, and cache policy remain the toolchain's responsibility.

## Flow & State Gaps (FULL)

Commit the manifest and any lockfile update together. If SDK installation or dependency resolution fails, stop before analyzing or running tests. A cached SDK of another version does not change the exact version in `mise.toml`.

## Mechanism Ledger (FULL)

| Mechanism | Built? | Why | Evidence that would change the call |
|---|---|---|---|
| Exact mise pin and compatible package floor | Yes | Local builds and CI select a patched release; Pub rejects unsupported SDKs outside mise. | A newer advisory can require another pin and floor update. |
| Separate CI selector or custom startup check | No | CI uses mise, and Pub already checks the SDK constraint. | An SDK consumer that bypasses both mise and Pub. |

## Risks / Trade-offs

The package language version moves from Dart 3.9 to 3.13. Use `mise run pub`, `mise run analyze`, `mise run format --check`, and `mise run test` on the pinned SDK to check resolution, lints, formatter output, and normal tests. PR CI checks `mise run compile` on all three supported desktop platforms, `mise run web-test`, `mise run web-test-wasm`, and `mise run conformance-gate` (`.github/workflows/ci.yml:30-47,49-77,79-94`). If adoption exposes a failure that requires changes outside issue #3, report it and obtain owner approval before expanding the patch.

## ADRs

- **In force, constraining this change:** ADR 0004 keeps the library platform-neutral and free of runtime dependencies (`docs/adr/0004-pure-core-host-edges.md:18-22`).
- **To record during apply:** none.
