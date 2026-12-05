# Tasks

## Test map

No delta spec or new behavior scenarios. This change uses the existing package and CI checks.

## 1. Pin the Dart SDK

- [ ] 1.1 Pin the exact Dart SDK in `mise.toml`, document the security floor there, and confirm the mise-managed `dart --version` reports 3.13.7. Confirm every Dart CI job uses this pin through `mise install`.
- [ ] 1.2 Raise `pubspec.yaml` to `^3.13.7` and set `pubspec.lock`'s `sdks.dart` to `>=3.13.7 <4.0.0` without changing resolved packages. Verify the SDK constraints and run `mise run pub`.
- [ ] 1.3 Run `mise run analyze`, `mise run format --check`, and `mise run test` on the pinned SDK. If the owner is gaming, use the same commands in PR CI instead of running them locally.

## Workflow follow-up

- Review the finished branch with Specwright's Claude route before opening the PR.
- Check the existing CLI compile, dart2js, dart2wasm, and conformance-gate jobs in PR CI. Report the full-conformance result separately.
- Archive the change on the PR branch after checks and reviews settle. Do not merge the PR.
