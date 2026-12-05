# Proposal

## Why

zaru selects Dart with `latest`, which does not guarantee a patched SDK on every machine. Dart 3.13.7 fixes the certificate validation issue documented in [GHSA-frr6-h895-5pxp](https://github.com/dart-lang/sdk/security/advisories/GHSA-frr6-h895-5pxp). This is an off-milestone toolchain change for [issue #3](https://github.com/sh1ny/zaru/issues/3).

## What Changes

- Pin mise to Dart 3.13.7, the newest stable patch in the 3.13 series as of December 5, 2026, according to the [Dart SDK archive](https://storage.googleapis.com/storage/v1/b/dart-archive/o?prefix=channels%2Fstable%2Frelease%2F3.13.&delimiter=%2F). The stable `latest` selector currently resolves to [3.14.2](https://storage.googleapis.com/dart-archive/channels/stable/release/latest/VERSION).
- **BREAKING** for contributors using Dart 3.13.0 through 3.13.6: require `^3.13.7` in `pubspec.yaml` and update the lockfile's SDK range. The existing lockfile already requires at least 3.13.0.
- Keep GitHub Actions on the same pin. The workflows already use `mise install` and have no separate Dart version selector.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

None. This change does not alter jq behavior.

## Impact

The pin applies to local development and CI. The change does not add a package dependency or bump zaru's version.

The Specwright branch gate requires Jujutsu metadata and a checkout on `main`. Orca had already created `bugfix/pin-dart-sdk`, so the manual gate initialized Jujutsu in this worktree only and verified that the clean branch and GitHub's `main` both pointed to `77da6683ab8da488be0ebf7efc139eb52da4e678` before creating this change. Neither `main` nor another checkout was moved. The archive had no change named `pin-dart-sdk`.

## Decision Making

DECISION_MAKING: autonomous
- **Source:** setting

### S1: Limit the change to issue #3

- **Choice:** Pin the newest stable Dart 3.13.x at or above 3.13.7 and raise the minimum SDK to 3.13.7.
- **Rejected:** Upgrade to Dart 3.14 or change zaru's version. Neither is needed to fix issue #3.
- **Reversal cost:** low
- **Important:** yes, because the minimum SDK changes which contributors can resolve the package.
- **Chosen by:** user

## Release Notes

zaru builds now use Dart 3.13.7, which fixes the SDK certificate validation issue reported in GHSA-frr6-h895-5pxp. Developing zaru requires Dart 3.13.7 or a newer Dart 3 release.

### Fixed

- Pin the Dart SDK used by mise for local development and CI to 3.13.7 (#3).

### Changed

- Raise the package's minimum Dart SDK to 3.13.7 (#3).
- Apply Dart 3.13 formatter output to 12 existing test files after raising the package language version. The tests keep the same behavior (#3).
