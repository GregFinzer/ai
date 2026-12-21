# Rust Coding Standards Cheat Sheet

Adapted from Greg Finzer's C# coding standards.

## Comments

- Write comments and documentation in English.
- Remove commented-out code before committing. Use source control to recover it.
- Use `///` for item documentation and `//!` for module or crate documentation.

## Control Flow

- Prefer a `for` loop over an iterator or range when traversing a sequence.
  Use `.enumerate()` when you also need the index.
- In a `while` loop, keep updates to the loop state easy to find. Make sure
  a `continue` cannot accidentally skip a required update.
- Match enum variants explicitly when each variant needs a decision. Use
  `_` only when all remaining cases should receive the same treatment.
- Avoid double negatives. Use early returns to reduce nesting.

## Data Types

- Replace unexplained numbers and strings with named constants or enum variants.
- Let Rust infer local types when the meaning is clear. Add a type annotation
  when it clarifies intent, especially for numeric conversions and collections.
- Use distinct types for values that must never be confused, such as
  `OrderId` and `CustomerId`.
- For approximate floating-point results, compare using a tolerance appropriate
  to the scale and precision of the calculation. Reserve exact comparisons for
  cases where exact equality is part of the specification.
- Represent money using integer minor units with a known currency and scale,
  or a decimal type with explicit rounding rules. Avoid `f32` and `f64` for money.

## Ownership and Resource Management

- Declare variables close to their first use. Initialize them at declaration
  when practical. Use `mut` only when mutation is needed.
- Avoid shadowing an unrelated binding. Reusing a name for a clear conversion,
  such as trimming an input string, is acceptable.
- Borrow data for temporary access. Take ownership when the function needs
  to retain or consume the value. Avoid cloning solely to satisfy the compiler.
- Let owned values release their resources when dropped. Implement `Drop` only
  when a type needs cleanup beyond what its fields already provide.
- If cleanup can fail and the caller needs to know, provide an explicit
  operation that returns `Result`, such as `flush()` or `finish()`.

## Modules, Types, and Traits

- Separate UI, business, and data access logic into modules. Use separate
  crates when you need to enforce dependency boundaries or reuse code.
- Give each function or method one responsibility.
- Compose behavior with fields and traits. Introduce an abstraction only
  when its purpose is clear.
- Use trait implementations for behavior shared across types. Use an enum
  and `match` for a closed set of alternatives.
- Keep fields and items private by default. Use `pub(crate)` for crate-wide
  access and `pub` for the intended public API.
- Group related free functions in a module. Use associated functions when
  the operation belongs to a type.
- Prefer `use` imports to repeated fully qualified paths. Keep qualification
  when it distinguishes similar names.
- Return fully initialized values from constructors. Validate inputs before
  construction and return `Result<Self, E>` when construction can fail.
- Give related constructors descriptive names such as `new`, `with_capacity`,
  and `from_reader`. Keep their behavior consistent.
- Prefer deriving `PartialEq`, `Eq`, and `Hash` together when all fields define
  identity and support those traits. For custom implementations, ensure
  equal values always produce the same hash with the same hasher.
- Keep `PartialOrd` consistent with `PartialEq`. Implement `Ord` only for a
  total order. For types implementing `Ord`, return `Some(self.cmp(other))`
  from a manual `partial_cmp` implementation.

## Error Handling

- Use `Result<T, E>` for recoverable failures and `Option<T>` for an expected
  absence. Propagate errors with `?` when the caller should handle them.
- Prefer a standard error type when it describes the failure accurately.
  Define a specific error enum when callers need to distinguish failure modes.
- Handle errors explicitly. Document why any deliberately ignored error
  is harmless.
- Avoid `unwrap()` and `expect()` for failures caused by input, configuration,
  or external services. If an invariant justifies `expect()`, explain it in
  the message.
- Include the failed operation and relevant context in error messages.
  Preserve the underlying error and keep sensitive data out of diagnostics.
- Log failures where the application handles or reports them. Avoid logging
  the same failure at every level as it propagates.
- Document failure conditions in a rustdoc `# Errors` section. Use a
  `# Panics` section for conditions that can cause a public function to panic.

## General Guidelines

- Choose the simplest solution that meets the requirements. Use descriptive
  names for variables, functions, and types.
- Use `snake_case` for modules, functions, variables, and fields,
  `UpperCamelCase` for types, traits, and enum variants, and
  `SCREAMING_SNAKE_CASE` for constants and statics.
- Use a pattern name such as `Adapter` or `Builder` when it clarifies a
  type's role.
- Extract repeated logic into focused functions. Define shared constants
  once and keep deployment-specific values in configuration.
- Avoid speculative functions, traits, and configuration options.

### Size and Complexity

Count lines of code excluding blank lines and comments. Apply these limits
to handwritten code.

| Measure | Target | Refactor when |
| --- | --- | --- |
| Function or method | Under 25 lines | Over 50 lines |
| Module, including its implementation blocks | Under 500 lines | Over 700 lines |
| Source line | Under 80 characters | Over 160 characters |
| Nested calls on one line | At most 2 | More than 2 |
| Control-flow nesting in a function | At most 3 levels | More than 3 levels |
| Parameters, excluding the method receiver | Usually 2, preferably at most 3 | More than 5 |

- Split large modules by responsibility. Count each submodule separately.
- Prefer returning a value, tuple, or named struct to using output parameters.
  Use `&mut T` when modifying the caller's value is the purpose of the operation.
- Group related parameters into a meaningful type when they form one concept.

### Application Behavior

- Put shared actions in functions that UI handlers and other callers can
  invoke directly. Avoid simulating button clicks to reuse behavior.
- Use `Path`, `PathBuf`, and `.join()` to build paths. Resolve paths from the
  appropriate application, user, or configuration directory. Avoid assumptions
  about drive letters, path separators, or the working directory.
- At startup, validate required configuration, files, and dependencies.
  Check database connectivity if the application needs it to start.
- Report startup failures in plain language. For invalid settings, identify
  the setting and explain the allowed values or range.
- Return an empty collection when a successful operation finds no items.
  Use `Option` only when absence has a distinct meaning from an empty result.

### Before Committing

- Remove dead code, unused imports, and obsolete files.
- Check formatting with `cargo fmt --all -- --check`.
- Review warnings from `cargo clippy --workspace --all-targets`.
- Run `cargo test --workspace` and resolve failures.
