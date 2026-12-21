# Rust Naming Conventions Cheat Sheet

## Casing Rules

| Identifier | Convention | Example |
| --- | --- | --- |
| Library crate in Rust code | `snake_case` | `account_tools` |
| Module | `snake_case` | `wire_transfer` |
| Module file | `snake_case.rs` | `wire_transfer.rs` |
| Struct | `UpperCamelCase` | `BankAccount` |
| Struct field | `snake_case` | `account_number` |
| Trait | `UpperCamelCase` | `AccountStore` |
| Type alias | `UpperCamelCase` | `AccountId` |
| Enum | `UpperCamelCase` | `TransferStatus` |
| Enum variant | `UpperCamelCase` | `InProgress` |
| Named field in an enum variant | `snake_case` | `retry_count` |
| Error type | `UpperCamelCase` | `TransferError` |
| Function or method | `snake_case` | `transfer_funds` |
| Parameter or local variable | `snake_case` | `amount_due` |
| Function-like macro | `snake_case!` | `format_amount!` |
| Constant or associated constant | `SCREAMING_SNAKE_CASE` | `MAX_RETRIES` |
| Static variable | `SCREAMING_SNAKE_CASE` | `REQUEST_COUNT` |
| Generic type parameter | Short `UpperCamelCase` | `T`, `K`, `V` |
| Const generic parameter | `SCREAMING_SNAKE_CASE` | `N`, `BUFFER_SIZE` |
| Lifetime | Short lowercase name after an apostrophe | `'a`, `'src` |

`UpperCamelCase` is also called PascalCase. Public and private items follow
the same casing rules.

## Packages, Crates, and Modules

Choose names that describe what a package or module provides. Cargo accepts
both hyphens and underscores in package names. By default, Cargo replaces
hyphens with underscores in the library crate name and retains them in the
executable name.

| Location | Example |
| --- | --- |
| Package name in `Cargo.toml` | `account-tools` |
| Library crate in an import | `account_tools` |
| Module declaration | `pub mod wire_transfer;` |
| Module file | `src/wire_transfer.rs` |
| Import from another crate | `use account_tools::wire_transfer::TransferStatus;` |

- Avoid redundant crate name prefixes and suffixes such as `rust-` and `-rs`.
- Name Cargo features directly. Prefer `serde` over `use-serde` or `with-serde`.

## General Naming Conventions

| Prefer | Avoid | Reason |
| --- | --- | --- |
| `account_number` | `str_account_number` | Describe the value without encoding its type. |
| `HttpClient` | `HTTPClient` | Treat an acronym as one word in a type name. |
| `parse_url` | `parseURL` | Lowercase acronyms in function names. |
| `customer_id` | `cust_id` | Spell out words when shortening them adds ambiguity. |
| `balance` | `_balance` | A private field needs no special prefix. |
| `is_enabled` | `is_not_disabled` | Make Boolean conditions easy to read. |

- Use a leading underscore for an intentionally unused binding, such as
  `_request`. Use `_` to ignore a value without creating a binding.
- If a keyword conflicts with a name, choose a more specific term such as
  `account_type`. To preserve the spelling `type` in an API, use the raw
  identifier `r#type`.

## Structs, Traits, and Enums

- Name structs with nouns or noun phrases such as `Customer` and `BankAccount`.
- Name traits for a capability or role, such as `Read`, `Display`, or
  `AccountStore`. Omit the interface prefix `I`.
- Use a singular enum name when a value represents one choice. Read each
  variant together with its type to spot repetition.
- Use a descriptive error type such as `TransferError`. Name variants for
  the specific failure, such as `InsufficientFunds`.

```rust
pub enum TransferStatus {
    Pending,
    InProgress,
    Completed,
    Failed { retry_count: u32 },
}
```

At the call site, `TransferStatus::Pending` reads more clearly than
`TransferStatus::TransferPending`.

## Functions, Methods, and Parameters

Use verbs for actions and nouns for simple accessors. Choose parameter names
that reveal each argument's role. In a `transfer_funds` function, `source`
and `destination` distinguish two accounts more clearly than `account1`
and `account2`.

### Constructors and Accessors

| Purpose | Example | Convention |
| --- | --- | --- |
| General constructor | `Account::new()` | Use `new` for the usual way to create a value. |
| Constructor with an option | `Vec::with_capacity(32)` | Name the setting supplied by the caller. |
| Conversion constructor | `String::from_utf8(bytes)` | Use `from_` followed by the source representation. |
| Read a field | `account.owner()` | Usually omit the `get_` prefix. |
| Borrow a field mutably | `account.owner_mut()` | Append `_mut` to the accessor name. |
| Replace a field | `account.set_owner(owner)` | Use `set_` for a direct setter. |
| Test a condition | `account.is_active()`, `account.has_owner()` | Choose a name that reads as a question. |
| Look up a value by key | `accounts.get(&id)` | Use `get` or `get_mut` for a collection lookup. |

### Conversions

Choose the prefix according to the work involved and whether the caller
keeps the original value. These examples assume `text` is a `String`.

| Prefix | Meaning | Example |
| --- | --- | --- |
| `as_` | Provide a cheap borrowed view. | `text.as_bytes()` |
| `to_` | Produce a converted value or perform nontrivial work while leaving the original usable. | `text.to_lowercase()` |
| `into_` | Consume an owned value to produce another value. | `text.into_bytes()` |

For a mutable slice conversion, use `as_mut_slice()`. For a mutable field
accessor, use a suffix, as in `owner_mut()`.

### Iterators

For an owned vector of type `Vec<T>`, the method name tells the caller
how the iterator accesses the elements.

| Method | Yields | Conventional iterator type name |
| --- | --- | --- |
| `iter()` | Shared references (`&T`) | `Iter` |
| `iter_mut()` | Mutable references (`&mut T`) | `IterMut` |
| `into_iter()` | Owned values (`T`) when called on the owned vector | `IntoIter` |

## References

- [Rust Style Guide — Names](https://doc.rust-lang.org/style-guide/advice.html#names)
- [Rust API Guidelines — Naming](https://rust-lang.github.io/api-guidelines/naming.html)
- [The Cargo Book — Cargo Targets](https://doc.rust-lang.org/cargo/reference/cargo-targets.html#library)
