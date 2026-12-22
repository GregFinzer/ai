# Rust Development

## Purpose

Use this workflow for every Rust development task. Before completing a change, format the Rust code, run Clippy, audit dependencies, build the project, and execute tests. Run all commands from the trusted Cargo project or workspace root.

## Prerequisites

Use the project's configured Rust toolchain (for example, `rust-toolchain.toml`). Install the required tools if missing:

```bash
rustup component add clippy rustfmt
cargo install cargo-audit --locked
```

Verify the installation:

```bash
rustc --version
cargo --version
cargo fmt --version
cargo clippy --version
cargo audit --version
```

## 1. Run Rustfmt

Format all packages in the Cargo workspace using Rust's official formatter:

```bash
cargo fmt --all
```

Then verify that the code is correctly formatted without modifying files:

```bash
cargo fmt --all -- --check
```

- Use Rustfmt's standard formatting unless the project defines a `rustfmt.toml` or `.rustfmt.toml` configuration.
- Preserve existing formatter configuration. Do not change formatting rules simply to make a check pass.
- Review the formatting changes and resolve any formatting check failures.
- Use the check-only command in continuous integration to fail the job if formatting is incorrect.
- Repeat the formatting check after any subsequent code changes.

## 2. Run Clippy

### Configuration

Create or update `clippy.toml` at the project or workspace root. Preserve unrelated existing settings.

```toml
cognitive-complexity-threshold = 21
too-many-arguments-threshold = 5
too-many-lines-threshold = 50
excessive-nesting-threshold = 4
type-complexity-threshold = 250
```

Enable the corresponding lints explicitly in the existing `Cargo.toml`. Setting a threshold alone does not necessarily enable its lint.

For a single package:

```toml
[lints.clippy]
cognitive_complexity = "deny"
too_many_arguments = "deny"
too_many_lines = "deny"
excessive_nesting = "deny"
type_complexity = "deny"
```

For a multi-package workspace, define the same rules at the workspace root under `[workspace.lints.clippy]`, then enable inheritance in each member's `Cargo.toml`:

```toml
[lints]
workspace = true
```

Merge existing package lint settings into the workspace configuration where necessary; do not overwrite unrelated policies or mix inherited and package-specific lint tables.

### Required checks

| Metric | Threshold |
| --- | ---: |
| Cognitive complexity | 21 |
| Function or method arguments | 5 |
| Function or method lines | 50 |
| Block nesting | 4 |
| Type complexity | 250 |

These are Clippy's own metrics. Its cognitive complexity check is an approximation, not traditional cyclomatic complexity; the nesting count may include enclosing modules or implementation blocks.

If the workspace has no `Cargo.lock`, generate it first:

```bash
cargo generate-lockfile
```

Analyze all workspace packages and targets, treating every warning as an error:

```bash
cargo clippy --workspace --all-targets --locked -- -D warnings
```

- Resolve Clippy errors and warnings before marking the check as passed.
- Refactor excessive complexity, long functions, deeply nested blocks, and large argument lists where appropriate.
- Do not raise the thresholds or suppress a lint merely to pass the check. Document and obtain approval for necessary exceptions.

## 3. Run Cargo Audit

Scan the resolved dependencies in `Cargo.lock` against the RustSec Advisory Database.

```bash
cargo audit
```

- Review all vulnerabilities and advisory warnings.
- Upgrade or replace vulnerable dependencies where possible.
- Do not ignore a vulnerability without documenting the finding, mitigation, and an approved exception.
- An unavailable advisory database, missing tool, or failed audit is not a successful security check.
- If dependency versions change, repeat Clippy, the audit, the build, and the tests using the updated lockfile.

Cargo Audit checks published dependency advisories; it is not a source-code security scan or a malware scanner.

## 4. Build

Build all workspace members with the audited dependency versions:

```bash
cargo build --workspace --locked
```

- Resolve all build errors and investigate compiler warnings.
- For release validation, also build the release profile:

```bash
cargo build --workspace --release --locked
```

## 5. Execute Tests

Run the workspace's standard unit, integration, and documentation tests:

```bash
cargo test --workspace --locked
```

- Add or update tests for new functionality and defect fixes.
- Resolve failing tests; do not remove or disable tests merely to pass the check.
- Review skipped or ignored tests and report them.
- Run any additional project-specific integration, UI, or end-to-end tests where applicable.

## Feature and Platform Coverage

The commands above use the project's default features and the current host platform. For projects with optional features, repeat Clippy, build, and test with each supported feature configuration. If all features are compatible, use `--all-features`:

```bash
cargo clippy --workspace --all-targets --all-features --locked -- -D warnings
cargo build --workspace --all-features --locked
cargo test --workspace --all-features --locked
```

For mutually exclusive features, run separate supported configurations instead. Run platform-specific checks on each supported operating system when required (for example, Linux, Windows, or macOS).

## Definition of Done

- [ ] Rustfmt formatting check passes.
- [ ] Clippy passes with the prescribed thresholds and no warnings.
- [ ] Cargo Audit completes, with vulnerabilities resolved or explicitly approved and advisory warnings reviewed.
- [ ] All required build configurations succeed.
- [ ] All required tests execute and pass.
- [ ] Any skipped checks, ignored tests, or approved exceptions are reported.
- [ ] Changes to configuration and dependency lockfiles are reviewed.

If any required check fails, investigate the cause, correct it, and repeat the affected checks. Do not claim that a check passed unless it was actually executed successfully.

## References

- [Rustfmt documentation](https://github.com/rust-lang/rustfmt)
- [Clippy documentation](https://doc.rust-lang.org/clippy/)
- [Clippy lint configuration](https://doc.rust-lang.org/clippy/lint_configuration.html)
- [Cargo workspace configuration](https://doc.rust-lang.org/cargo/reference/workspaces.html)
- [Cargo Audit](https://github.com/RustSec/rustsec/tree/main/cargo-audit)
- [Cargo Build](https://doc.rust-lang.org/cargo/commands/cargo-build.html)
- [Cargo Test](https://doc.rust-lang.org/cargo/commands/cargo-test.html)
