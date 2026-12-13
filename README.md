# Involvex Rust CI

GitHub Action that installs a Rust toolchain and runs **clippy**, **test**, and
**build --release** in one step.

## Usage

```yaml
name: CI

on:
  push:
    branches: [master, main]
  pull_request:

permissions:
  contents: read

jobs:
  rust:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: involvex/rust-ci@v1
```

## Inputs

| Name | Default | Description |
|------|---------|-------------|
| `toolchain` | `stable` | Rustup toolchain (`stable`, `nightly`, `1.85.0`, …) |
| `components` | `clippy` | Comma-separated rustup components |
| `targets` | _(empty)_ | Comma-separated target triples |
| `cache` | `true` | Enable `Swatinem/rust-cache` |
| `clippy` | `true` | Run `cargo clippy` |
| `test` | `true` | Run `cargo test` |
| `build` | `true` | Run `cargo build` |
| `clippy-args` | `--all-targets` | Extra args for clippy (add `-- -D warnings` to fail on lints) |
| `test-args` | _(empty)_ | Extra args for test |
| `build-args` | `--release` | Extra args for build |
| `working-directory` | `.` | Directory of the Cargo project |

### Example: skip release build

```yaml
- uses: involvex/rust-ci@v1
  with:
    build: "false"
```

### Example: workspace package tests

```yaml
- uses: involvex/rust-ci@v1
  with:
    test-args: "-p app -p telemetry"
    clippy-args: "--workspace --all-targets -- -D warnings"
```

## License

MIT
