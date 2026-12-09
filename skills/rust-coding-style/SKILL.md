---
name: rust-coding-style
description: Rust style for a workspace with an Axum API crate and a SQLx database crate (`crates/api`, `crates/db`) - blank lines, order, comments, errors, secrets, SQL and how tests are laid out and named. Use when writing, editing or reviewing a `.rs` file or a `Cargo.toml` in such a workspace.
---

# Rust Coding Style

`rustfmt` and Clippy settle indentation and most idioms. This is what they leave open. The layout assumed: a Cargo workspace with `crates/api` (Axum) and `crates/db` (SQLx, the only crate that reaches Postgres).

Four rules of [[coding-style]] hold here as written: comments, guard clauses, names that use the product's own vocabulary ([[project-context]]), and functions, constants and types declared above what uses them. Methods in an `impl` may call ones below them.

## Blank lines

`rustfmt` never adds a blank line, so these are by hand. One goes:

- after a statement that spans several lines, such as a query, a chain or a struct;
- before `if`, `match`, `for`, `while`, `loop` and `return`, unless it's the first line of its block;
- before a block's final expression, unless it's the only line.

```rust
sqlx::query("INSERT INTO accounts (id, updated_at) VALUES ($1, now())")
    .bind(account_id)
    .execute(&mut connection)
    .await
    .unwrap();

sqlx::query(
```

This checks most of the first two and should print nothing, except a line of SQL inside a string after one that ends in `;`. It misses a block that starts straight after another's closing `}`, so look for those by eye:

```bash
git ls-files --cached --others --exclude-standard 'crates/*.rs' | xargs perl -ne '($in) = /^( *)/; $code = /^\s*[^\s})\]]/; print "$ARGV:$.: $_" if $code && ($ended || $wrapped > length $in) || $one && /^\s+(if|match|for|while|loop|return)\b/; $ended = /^\s+[.)}\]].*;$/; $one = /;$/; $wrapped = $one ? length $in : 0; if (eof) { close ARGV; $ended = $one = $wrapped = 0 }'
```

## Imports and modules

- Three groups, a blank line between them: `std`, then other crates (the workspace's own among them), then `crate::` and `super::`.
- In `crates/api/tests`, a helper module (`use owner::with_owner;`) sits with the other crates.
- One `use` per module path: `use axum::http::header::SET_COOKIE;` beside `use axum::http::{HeaderValue, StatusCode};`.
- A module is private, and `lib.rs` re-exports what other crates and the tests need. `pub(crate)` for a method only its own crate calls.

## Types and names

- Two ids that travel together are one struct with named fields, so they can't be swapped: `ProjectScope { account_id, project_id }`, not two `Uuid` arguments.
- A choice with its own data is an `enum` (`enum Lookup { Found(Account), Expired { at: i64 }, Missing }`), not a `bool` and an `Option`.
- A number's unit is in its name (`RECHECK_AFTER_MS`), or its type has one (`Duration`).
- `&str` becomes a `String` with `.to_string()`.
- A type read from a row (`StoredNote`, in `crates/db`) and the JSON one sent to the client (`Note`, in `crates/api`) are separate, joined by a `From`. It takes the row by value and moves its text, so nothing is cloned.

## Errors

- `let … else` for a guard that needs the value inside an `Option`, `?` for the rest.
- `crates/db` returns its own `DbError` (`thiserror`). Start-up code returns `anyhow::Result`, with a `.context()` that names the setting at fault and never its value.
- A handler returns `Result<_, ApiError>`. An answer the user should read is a variant of `ApiError` with its status and message. Anything else goes through `?` to a generic 500, its cause logged.
- A library's error can quote what it was reading, such as a password in a connection URL or an email. Where it can, drop it and write our own variant, such as `DbError::MalformedUrl`, which names the problem and not the text.
- A lint is fixed, not silenced. The one `allow` is `#![allow(clippy::unwrap_used)]` at the top of a file in `tests/`, whose helpers Clippy doesn't count as tests.

## Secrets

- A secret is a `SecretString` (`secrecy`), and `expose_secret()` is called where it's used, not before.
- A struct that holds a secret or a session has no `Debug`, so it can't be logged by accident.

## SQL

- Only in `crates/db`, and in tests. Keywords in capitals, and columns named with their table once there's a join.
- Values go in with `.bind()`. `AssertSqlSafe` with `format!` is for tests, with ids they made themselves.
- `sqlx::query_as` into a struct, not the `query!` macros, which need a database to build.

## Dependencies

The version and features of a crate are in the root `Cargo.toml`, under `[workspace.dependencies]`, and a crate takes it with `name.workspace = true`. A large one has `default-features = false` and only the features used.

## Tests

| What | Where |
|---|---|
| One module's own logic, private functions included | `mod tests { … }` under `#[cfg(test)]`, at the end of the file |
| The same, once the file is over 200 lines | `mod tests;` there, and the tests in `<module>/tests.rs`. A `lib.rs`, `main.rs` or `mod.rs` has them in `tests.rs` beside it |
| A request and its answer | `crates/api/tests/<subject>.rs`, through the app's router and the real test database |
| Part of one of those, once it's over 400 lines | `crates/api/tests/<subject>/<part>.rs`, named in the first with `#[path = "<subject>/<part>.rs"] mod <part>;` |
| A helper that several of those files use | `crates/api/tests/<name>/mod.rs` |

- **A name is a sentence with `should`:** `a_paused_account_should_still_read_its_notes`.
- **Each file in `tests/` is a program of its own**, so a helper module is compiled into every file that says `mod <name>;`. A helper one of them doesn't use is dead code there and fails the lint: put it in a module that only its users name.
- **A test removes the accounts it makes, even when an assertion fails.** In `crates/api/tests`, a helper such as `with_owner(|owner| async { … })` makes one, runs the test and deletes it whatever happened. In `crates/db`, delete them before the first assertion, with no `unwrap()` on what's tested until then.
- **Cases in a loop name themselves** in the assertion, so a failure says which one: `assert_eq!(response.status(), StatusCode::NOT_FOUND, "{id}")`.
- **Both sides of a limit are tested**, such as 4, 5 and 6 failures where 5 is the limit.
- **An order is tested with rows added out of order**, ties included, or Postgres can give the right answer by luck.

## Checklist

- [ ] The blank-line check prints nothing, and a blank line comes before each final expression
- [ ] No comment the code could say itself, and no doc comments
- [ ] No `allow` outside the one at the top of a `tests/` file
- [ ] No two ids of the same type side by side in a function's arguments
- [ ] Nothing that holds a secret derives `Debug`, and no error can quote one
- [ ] No file over 200 lines with its tests still in it, and no file of tests over 400
- [ ] A test for each behaviour, its name a sentence with `should`
- [ ] `cargo clippy --workspace --all-targets -- -D warnings` and `cargo test --workspace` pass
