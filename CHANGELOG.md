# Changelog

All notable changes to Orbit Storage are recorded here.

## [Unreleased]

### Changed

- Remove source-tree inventories from the architecture guide.

- Use the `orbit-framework-storage` distribution prefix. Keep the `orbit_storage` Python import
  namespace unchanged.

### Added

- Install the built wheel and source distribution into isolated targets and import the installed
  package in CI.

### Fixed

- Clarify that metadata values may be empty while metadata keys must be non-empty.
- Install `pytest-asyncio` so asynchronous contract tests run in CI.
- Audit development dependencies and set the asyncio fixture scope explicitly.
