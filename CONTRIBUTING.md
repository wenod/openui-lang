# Contributing

Thanks for helping. This crate tracks the behaviour of OpenUI's `@openuidev/lang-core`, so the main question for any change is: does it match upstream?

## Before you start

- For a bug, open an issue with the smallest OpenUI Lang program that shows it, what you expected and what you got.
- For a conformance gap (this crate and lang-core disagree), say which lang-core version you compared against.
- For a new feature, open an issue first so we can agree on the shape before code is written.

## Running the checks

CI runs exactly these, on Linux, macOS and Windows. Run them before opening a pull request:

```sh
cargo test --all-targets
cargo test --release --test hostile
cargo clippy --all-targets -- -D warnings
cargo fmt --check
cargo run --example stream
RUSTDOCFLAGS="-D warnings" cargo doc --no-deps
```

## Where the tests live

| File | What it covers |
| --- | --- |
| `tests/conformance.rs` | The upstream fixtures in `tests/fixtures/openui-1.0`, streamed chunk by chunk and parsed whole |
| `tests/interactions.rs` | Clicks and typing replayed on a running page |
| `tests/spec_1_1.rs` | OpenUI Lang 1.1 additions and lang-core 1.2 named prop types |
| `tests/runtime.rs` | Runtime effects, state and queries |
| `tests/hostile.rs` | Hostile programs at the size cap, with a time budget |

## Rules for changes

- **Never edit the vendored fixtures.** `tests/fixtures/openui-1.0` is copied unchanged from upstream. If a fixture looks wrong, report it upstream.
- **Match lang-core, then document.** If behaviour differs from the spec text but matches lang-core, follow lang-core and leave a comment pointing at both.
- **Keep the crate light.** No UI toolkit, no async runtime, no JavaScript engine and no C code. New dependencies need a reason in the pull request.
- **Treat model output as untrusted.** Anything that grows with input needs a limit, and a case in `tests/hostile.rs`.
- **Record user-facing changes** under `[Unreleased]` in `CHANGELOG.md`.

## Licence

By contributing you agree that your work is released under the MIT licence in [LICENSE](LICENSE).
