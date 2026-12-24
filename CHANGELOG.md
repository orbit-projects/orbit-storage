# Changelog

All notable changes to Orbit Storage are recorded here.

## [Unreleased]

### Changed

- Rename the distribution to `orbit-projects-storage` because the public `orbit-storage` name is
  owned by an unrelated package. Keep the `orbit_storage` Python import namespace unchanged.

### Added

- Install the built wheel and source distribution into isolated targets and import the installed
  package in CI.

### Fixed

- Install `pytest-asyncio` so asynchronous contract tests run in CI.
- Audit development dependencies and set the asyncio fixture scope explicitly.
