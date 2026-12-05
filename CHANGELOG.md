# Changelog

## [Unreleased] — from 3eaf188 to bb5e6cc (2026-12-05)

### Changed
- Part of the upgrade to Silverstripe 5: the development-only webpack build helper now tracks the `5.x-dev` branch instead of `dev-master`, so it stays aligned with Silverstripe 5.
- The example class now declares strict types, so PHP will no longer silently convert mismatched argument or return types in that file.

### Dependencies
- Updated (dev only): `sunnysideup/sswebpack_engine_only` `dev-master` -> `5.x-dev`. This is not a major version bump, but both constraints are development branches, so the installed code can change between installs.

### ⚠️ Review carefully
- The dev dependency now points at an unstable `5.x-dev` branch. This only affects development installs, but check that builds are still reproducible.
- Strict types are now enabled in `ExampleClass`. This is low risk, but any caller that relied on loose type coercion could now hit a `TypeError`.
