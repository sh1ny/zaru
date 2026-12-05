# Review

The SDK values quoted in this design review describe the base branch before the change was implemented.

## Metadata

- **Round:** 1 (re-check of the round 1 required changes; not a new full review)
- **Prior round:** none
- **Reviewer:** cross-model CLI (Claude Code, claude-opus-5-5)
- **Reviewed (round 1):** `openspec/changes/pin-dart-sdk/.openspec.yaml`, `proposal.md`, `design.md`; `openspec/schemas/specwright/templates/review.md`; `docs/adr/0004-pure-core-host-edges.md`; `.agents/skills/dart-run-static-analysis/SKILL.md`; `mise.toml`, `pubspec.yaml`, `pubspec.lock`, `.github/workflows/ci.yml`. Specs skipped (`skip_specs: true`).
- **Re-checked:** the updated `design.md` and `proposal.md`, plus the tracked config files `mise.toml`, `pubspec.yaml`, `pubspec.lock` and `.github/workflows/ci.yml`, limited to the three required changes. Those config files still show the pre-apply state: `mise.toml:2` `latest`, `pubspec.yaml:12` `^3.9.0` and `pubspec.lock:405` `">=3.13.0 <4.0.0"`. That is expected while the design is under review.

## Findings

### Critical (blocking)

None.

### Moderate

1. **The design says the lockfile changes only "if needed", but it will need to change.** Locations: `design.md` D2, the State & Ownership row for `pubspec.lock`, and the Decision summary row D2. `pubspec.lock:404-405` records `dart: ">=3.13.0 <4.0.0"`. Pub writes the intersection of the root and dependency SDK constraints. Once the root becomes `^3.13.7`, that line will read `">=3.13.7 <4.0.0"`. The design also does not say which command produces the update. The only lockfile task, `mise run pub` (`mise.toml:60-61`), runs `dart pub get --enforce-lockfile`. That command checks the lockfile rather than rewriting it, and it may not reject a stale `sdks` range. Consequence: whoever applies the change could skip the lockfile edit or use the wrong command, and the stale range could reach `main` without CI noticing.
   - **Re-check: resolved.** D2 (`design.md:32`) now gives the exact change to `sdks.dart`, from `">=3.13.0 <4.0.0"` to `">=3.13.7 <4.0.0"`. It cites `pubspec.lock:405` and treats the change as a single edit to a generated value. It also requires two separate checks: one confirms the range itself, and the other runs `mise run pub` under the pinned SDK to confirm that package versions and hashes stay the same. Project rules send all dependency installation through `mise run pub`, so editing the value by hand is a valid substitute for the `dart pub get` step the round 1 wording asked for. The separate range check also covers the concern that `--enforce-lockfile` may not catch a stale `sdks` range. The State & Ownership row (`design.md:71`) and the Decision summary row D2 (`design.md:44`) name the same value.

2. **The verification plan leaves out checks that the new language version can break.** Location: `design.md` Risks / Trade-offs. Raising `environment.sdk` from `^3.9.0` (`pubspec.yaml:12`) to `^3.13.7` moves the package language version from 3.9 to 3.13. That can change `dart format` output and add analyzer diagnostics, and `analyze` runs with `--fatal-infos` (`mise.toml:9`). The design only lists `mise run pub`, `analyze` and `test`. CI also runs `format --check`, `compile` on three OSes, `web-test`, `web-test-wasm` and `conformance-gate`, all on the new pin (`ci.yml:25-26,46-47,61-62,76-77,93-94`). Consequence: new formatting or lint failures would first show up as red CI after apply, not as a planned verification step.
   - **Re-check: resolved.** Risks / Trade-offs (`design.md:97`) now notes that the language version moves from 3.9 to 3.13. It runs `mise run pub`, `analyze`, `format --check` and `test` locally on the pinned SDK. It leaves `compile` on all three platforms, `web-test`, `web-test-wasm` and `conformance-gate` to the existing PR CI. The cited ranges `ci.yml:30-47,49-77,79-94` match those jobs. Every check from the required change is now a planned verification step. Minor note, not blocking: the design does not say outright that formatter or analyzer fallout from the language bump is fixed in this change. Its escalation clause covers only failures that need changes outside issue #3, so mechanical format and lint fixes caused by the bump still fall within this change.

3. **"Carried constraints: None" misses the security floor.** Location: `design.md` Carried constraints. The pin and floor exist because of GHSA-frr6-h895-5pxp. Future changes must keep the SDK floor at or above 3.13.7 (or a later fixed release). Replacing `latest` with an exact pin (`mise.toml:2`) also means future SDK security patches are no longer picked up automatically. The Mechanism Ledger mentions a future advisory, but nothing binds later changes. Consequence: a later toolchain or dependency change could lower the floor, or leave the pin unpatched, without breaking any stated constraint.
   - **Re-check: resolved.** C1 (`design.md:52`) says the SDK pin and floor must not drop below Dart 3.13.7, the first stable fix for GHSA-frr6-h895-5pxp. It also says that because the pin is exact, adopting a later SDK security fix requires an explicit pin update. The constraint has one destination, a doc comment on `mise.toml` `[tools].dart` beside the pin. The comment does not exist yet, which is expected before apply.

### Suggestions

1. **D1 hard-codes the exact version while S1 asks for the newest patch.** `design.md` D1 and the proposal's What Changes fix the pin at `3.13.7`, but S1 and issue #3 ask for the newest stable 3.13.x at or above 3.13.7. I could not check the Dart archive in this review. If a later 3.13.x patch exists when the change is applied, D1 as written would pin an older patch than the issue asks for. Suggest that D1 say: "pin the newest stable 3.13.x (3.13.7 as of 2026-12-05); the floor stays `^3.13.7`."
   - **Re-check: addressed.** D1 (`design.md:24`) and What Changes (`proposal.md:9`) now record 3.13.7 as the newest stable 3.13.x on December 5, 2026, and cite the Dart SDK archive. I did not check the archive independently.
2. **The BREAKING note and Compatibility section overstate who is affected and leave out the current SDK.** In the proposal's BREAKING bullet: the effective floor is already 3.13.0 through dependencies (`pubspec.lock:405`), so only contributors on 3.13.0–3.13.6 are newly excluded. The design also never says which version `latest` installs today. The proposal mentions Dart 3.14 as a rejected upgrade, so the exact pin may move CI and contributors down from 3.14.x. That is harmless for resolution, because no dependency needs more than 3.13.0, but it should be stated.
   - **Re-check: addressed.** The BREAKING bullet (`proposal.md:10`) now applies only to contributors on Dart 3.13.0 through 3.13.6, and notes that the lockfile already requires 3.13.0. What Changes (`proposal.md:9`) records that the stable `latest` currently resolves to 3.14.2. I did not check that independently.
3. **Citations checked.** The triage, Context and ADR citations are accurate: `mise.toml:1-2,60-61`, `ci.yml` install steps, `pubspec.yaml:11-12`, `pubspec.lock:404-405`, and ADR 0004 lines 18-22. The change adds no runtime dependency, so ADR 0004 is satisfied. The workflow has no separate Dart selector, so rejecting a CI pin (D1) is correct. Not adding a startup check is also justified.
4. **Out of scope (not a required edit):** `.github/workflows/ci.yml` refers to third-party actions by moving tags (`actions/checkout@v4`, `jdx/mise-action@v3`, `actions/upload-artifact@v4`) rather than commit SHAs. This is an existing supply-chain gap that is unrelated to issue #3. Track it separately if you want to fix it. Still unchanged and still out of scope for this re-check.

## Verdict

VERDICT: APPROVE_WITH_CHANGES

## Required Changes

1. In `design.md`:
   - **D2:** replace "bring the lockfile SDK range into agreement if needed" with "update `pubspec.lock`'s `sdks.dart` to `">=3.13.7 <4.0.0"` (currently `">=3.13.0 <4.0.0"`, `pubspec.lock:405`). Do this by running `dart pub get` under the pinned SDK, then confirm that only the `sdks` lines changed and that `mise run pub` passes."
   - **State & Ownership, `pubspec.lock` row:** make the same change.
   - **Decision summary, row D2:** replace "an aligned lockfile range" with "the lockfile `sdks` range updated to `>=3.13.7`".
   - **Status: verified** (`design.md:32,44,71`). The design edits the single generated value by hand instead of running `dart pub get`, which follows the project rule that dependency installation goes only through `mise run pub`. It checks the range separately and confirms the enforced resolution with `mise run pub`.
2. In `design.md` Risks / Trade-offs, extend the verification list. Add `mise run format --check`, `mise run compile`, `mise run web-test`, `mise run web-test-wasm` and `mise run conformance-gate`. Note that the language version moves from 3.9 to 3.13, which may change formatter output or add analyzer infos that must be fixed in this change.
   - **Status: verified** (`design.md:97`). Format, analyze, pub and the normal tests run locally. Compile on three platforms, the dart2js and dart2wasm browser tests and the conformance gate run in the existing PR CI. The design notes the move from language version 3.9 to 3.13.
3. In `design.md` Carried constraints, replace "None…" with: "The package SDK floor and the mise pin must not drop below 3.13.7 (GHSA-frr6-h895-5pxp) unless a later fixed release replaces it. The mise pin is exact, so later SDK security fixes need an explicit pin update."
   - **Status: verified** (`design.md:52`). C1 is an invariant with one destination: a doc comment on `mise.toml` `[tools].dart`.

CHANGES_APPLIED: yes

## Rebuttals

**Note:** One small point under change 2 doesn't block approval. The design doesn't say outright that format or lint fixes caused by the language bump belong in this change. Its escalation clause only covers failures that need changes outside issue #3, so those fixes still fall within this change. I didn't check the dated 3.13.7 and 3.14.2 versions against the Dart archive myself. The review says so.

I checked all three required changes against the updated `design.md`, and all three are now in place. The tracked config files still show the current state: `mise.toml:2` is `latest`, `pubspec.yaml:12` is `^3.9.0`, and `pubspec.lock:405` is `">=3.13.0 <4.0.0"`. That's expected, because this round reviews the design before it is applied. I didn't write any files.
