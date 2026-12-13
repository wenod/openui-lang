# Changelog

All notable changes to this crate are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the crate follows [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- README: badges, a "Why it matters" section, an "In use" section, links to the roadmap issues.
- CONTRIBUTING.md, SECURITY.md, issue templates and a pull request template.

## [0.1.1] - 2026-12-03

### Added

- OpenUI Lang 1.1 query ordering at runtime: queries that depend on each other run in order, and cycles report `query-cycle`.
- lang-core 1.2 named prop types.
- Hostile-input tests at the 256 KB program cap, run in a release build in CI with a 5 s budget.
- `cargo doc` with warnings denied in CI.

### Changed

- README names the reference version, `@openuidev/lang-core` 1.2.0.
- CI runs to completion on every OS instead of stopping at the first failure.

## [0.1.0] - 2026-12-03

### Added

- First release: OpenUI Lang in Rust, a port of `@openuidev/lang-core`.
- Parser and streaming parser. Every chunk gives a valid page, and the end result equals a whole parse.
- Evaluator into plain components with props, bindings and action plans.
- Runtime for state, forms and their validation rules, queries, mutations and actions, returned to the host as effects.
- Edit merge for programs where a model sends only the statements it changed.
- Checker that lists every problem with a hint a model can act on.
- Upstream conformance: 59 of 59 program fixtures and 12 of 12 interaction fixtures.
- Tests for the 1.1 additions, and a `stream` example.

[Unreleased]: https://github.com/wenod/openui-lang/compare/v0.1.1...HEAD
[0.1.1]: https://github.com/wenod/openui-lang/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/wenod/openui-lang/releases/tag/v0.1.0
