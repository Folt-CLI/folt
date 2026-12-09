# Folt repository instructions

This file is read by every agent; find your role below.

## Find your role

| Role | File | How to know it |
| --- | --- | --- |
| analysis agent | [analyst.md](docs/dev/agents/analyst.md) | The prompt says analyse. |
| implementation agent | [implementer.md](docs/dev/agents/implementer.md) | The prompt says implement. |
| review agent | [reviewer.md](docs/dev/agents/reviewer.md) | The prompt says review. |
| orchestrator | [orchestrator.md](docs/dev/agents/orchestrator.md) | The prompt strictly says you are the Orchestrator. |

Read the agent role files only when the prompt strictly matches your role.

Any other prompt, including an ordinary chat, does not read it.

## Agents started by Fugue

A Fugue agent follows its Fugue prompt. It skips the "Find your role" table and the role files, and where `docs/dev/` says the orchestrator runs the gate, commits or opens the pull request, the Fugue prompt decides instead. It follows every rule in "Rules for every role" except "Do only what your role file allows".

A Fugue agent that commits runs every command in [Checks](#checks) before each commit and reports each result. A failing command is fixed before the commit, never skipped.

## Checks

These are the gate commands from [testing.md](docs/dev/delivery/testing.md#gate-before-push) without `cargo test-full`, which stays in the gate before a push; run them from the repository root:

```sh
cargo fmt --all --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo clippy --locked --workspace --test '*' -- -D warnings
cargo build --locked --workspace
cargo test --locked --workspace
cargo test-pr --locked
bash scripts/check-layers-test.sh
scripts/check-layers.sh --enforce
bash scripts/check-file-size-test.sh
bash scripts/check-file-size.sh
```

## Rules for every role

- Read [GLOSSARY.md](GLOSSARY.md) and use its terms exactly as defined, never use a defined word in another sense.
- Add a new term in the same change that introduces it.
- Record technical decisions in [the stack](docs/dev/stack.md) only after the developer selects them; do not infer one decision from another.
- Cross-repository references use `owner/repo#N` or a full URL. Do not assume issue numbers identify issues in another repository.
- Follow .editorconfig.
- Keep build outputs, local configuration and credentials out of Git.
- Use no emojis.
- Keep each paragraph and list item on one line in Markdown; do not hard-wrap prose at a column.
- Never name an agent tool, model or provider in an issue, comment, pull request or Git commit message.
- Code must not add new line-level YAML parsing of front matter; new front matter behaviour must extend the front matter tree (`Block` and `Node` in `crates/folt-core/src/front_matter/tree.rs`) instead.
- Code must not call a mutating `std::fs` function outside `fsx`; `fsx` owns file-system writes.
- Non-test code must not use `unwrap`, `expect` or `unreachable`; return an error instead.
- Code must not read the process environment, the OS home directory or the current directory outside `config::env::Environment`.
- Code must not repeat a name, limit or format literal that `config` owns; import the constant.
- Code must not give a rule listed in [modules.md](docs/dev/library/modules.md) a second owner; extend the owner.
- Code must not add an import that violates the layer table in [layers.md](docs/dev/library/layers.md).
- Code must not keep a `pub use` shim or alias for an old path; move the callers.
- Do only what your role file allows.

## Where things are

- Code: `crates/folt-core` (library), `crates/folt-cli` (the `folt` binary).
- Tests: `tests/`.
- Module map and where each rule lives: [docs/dev/library/modules.md](docs/dev/library/modules.md).
- Process: [docs/dev/README.md](docs/dev/README.md) and the rest of `docs/dev/`.
- Agent roles: `docs/dev/agents/`; agents started by Fugue use their Fugue prompt instead.
- Terms: [GLOSSARY.md](GLOSSARY.md).
- Issue forms: `.github/ISSUE_TEMPLATE/`. CI: `.github/workflows/`.
- Scripts: `scripts/`.
- Build settings: `Cargo.toml`, `rust-toolchain.toml`, `clippy.toml`, `.cargo/`.
