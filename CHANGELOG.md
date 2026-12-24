# Changelog

All notable changes to Orbit Storage are recorded here.

## [Unreleased]

### Added

- Install the built wheel and source distribution into isolated targets and import the installed
  package in CI.

### Fixed

- Install `pytest-asyncio` so asynchronous contract tests run in CI.
- Audit development dependencies and set the asyncio fixture scope explicitly.
