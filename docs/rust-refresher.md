# Rust refresher for reviewing teaser

A guide to current Rust conventions, using examples from the 2022 `tease` code.
It is meant for reviewing code, not learning Rust from scratch.

## Let the tools review the style

Most conventions are enforced by tools, so a review can focus on design and behaviour.

| Command | What it does |
|---|---|
| `cargo fmt` | Formats code. Never argue about formatting; CI rejects unformatted code. |
| `cargo clippy --all-targets -- -D warnings` | The linter. Catches most of the patterns below. CI treats its warnings as errors. |
| `cargo test` | Runs unit tests (inside each file, in `mod tests`) and integration tests (in `tests/`). |
| `cargo audit` | Checks `Cargo.lock` against the RustSec vulnerability database. |
| `cargo outdated` | Lists dependencies with newer versions. |
| `cargo doc --open` | Builds documentation for the project and every dependency, offline. |

If clippy and CI pass, spend review time on the checklist at the end.

## Conventions, then and now

### 1. Propagate errors with `?`, don't check and unwrap

2022, in `tease_cli/src/commands/add.rs`:

```rust
let res = add_file(path.to_string());
if res.is_err() {
    println!("Couldn't add file {:?}", path);
}
res.unwrap()   // prints the message, then crashes anyway
```

Now: functions return `Result`, and `?` returns the error to the caller.
Only `main` (or a request handler) decides how to show it.

```rust
fn add_from_path(&self, path: &Path) -> Result<AddSummary, AddError> {
    let metadata = fs::metadata(path)?;
    if metadata.is_dir() {
        return self.add_dir(path);
    }
    self.add_file(path)
}
```

When reviewing, treat every `.unwrap()` and `.expect()` outside tests as a question.
They are acceptable only where failure really is impossible, and `expect` should then say why.
The 2022 code has 197 of them.

### 2. Typed errors in libraries, `anyhow` in binaries

2022 used `std::io::Error::new(ErrorKind::NotFound, "Something went wrong...")` and `Box<dyn Error>`.

Now:
- **Library crates** (`teaser-core`) define an error enum with [`thiserror`](https://docs.rs/thiserror), so callers can match on what went wrong.
- **Binaries** (the CLI, services) use [`anyhow`](https://docs.rs/anyhow) and add context as errors travel up.

```rust
#[derive(Debug, thiserror::Error)]
pub enum ObjectError {
    #[error("object {0} not found")]
    NotFound(ObjectId),
    #[error("object {id} is corrupt")]
    Corrupt { id: ObjectId, #[source] source: std::io::Error },
}
```

```rust
let commit = store.read_commit(&id).with_context(|| format!("reading commit {id}"))?;
```

### 3. Borrow in parameters, own in structs

2022: `fn set_user(email: String)`, `fn is_already_merged(history: &Vec<String>, branch_head: String)`, and `.to_string()` on almost every call.

Now: take the most general borrowed type, and only own data you keep.

| Instead of | Take |
|---|---|
| `String` | `&str` |
| `&Vec<T>` | `&[T]` |
| a `String` holding a path | `&Path`, and build paths with `PathBuf::join` |

```rust
fn is_already_merged(history: &[CommitId], branch_head: &CommitId) -> bool {
    history.contains(branch_head)
}
```

Clippy flags `&Vec<T>` and many needless clones. Lots of `.clone()` or `.to_string()` usually means ownership wasn't thought through.

### 4. Enums and newtypes, not strings

2022 stored diff states as `"add"`, `"del"` and compared strings. A typo compiles and silently does the wrong thing.

```rust
pub enum LineChange { Added, Deleted, Unchanged }

pub struct ObjectId([u8; 20]);   // not a String that happens to hold a SHA-1
```

The compiler then checks every `match` covers every case, and an `ObjectId` can't be mixed up with a branch name.

### 5. Structs with methods, not free functions passing context around

2022 passed `root_folder: String` into nearly every function.
Now: group state and behaviour into a type, and pass collaborators in (composition).

```rust
pub struct Repository {
    root: PathBuf,
    objects: ObjectStore,
}

impl Repository {
    pub fn open(root: impl Into<PathBuf>) -> Result<Self, RepoError> { /* ... */ }
    pub fn diff(&self, from: &CommitId, to: &CommitId) -> Result<Diff, RepoError> { /* ... */ }
}
```

Traits play the role of interfaces: code depends on `impl ObjectStore` or `&dyn ObjectStore`, so tests can pass an in-memory store and production a filesystem or S3 one.

### 6. One workspace, not separate crates with their own lockfiles

2022 had three `Cargo.lock` files and repeated dependency versions.
Now: a root `Cargo.toml` with `[workspace]`, one lockfile, shared versions and shared lint settings.

```toml
[workspace]
members = ["crates/*"]
resolver = "3"

[workspace.package]
edition = "2024"

[workspace.dependencies]
tokio = { version = "1", features = ["full"] }

[workspace.lints.clippy]
unwrap_used = "warn"
```

Each crate then writes `tokio.workspace = true`.

### 7. Imports and modules

2022 had one `use` line per item and `mod.rs` files.
Now: `cargo fmt` groups imports, and a module `foo` lives in `foo.rs` with submodules in `foo/`; `mod.rs` still works but is out of fashion.

### 8. Formatting strings

Variables go directly inside the braces:

```rust
println!("Couldn't find file {path:?}");   // instead of println!("...{:?}", path)
```

### 9. Logging and output

2022 used `println!` everywhere, including for errors.
Now:
- Services log with [`tracing`](https://docs.rs/tracing): `tracing::info!(repo = %name, "push accepted")`.
- The CLI prints results to stdout and errors to stderr (`eprintln!`), and exits with a non-zero code on failure.

### 10. Async

`tokio` is still the standard runtime, and web services now usually use [`axum`](https://docs.rs/axum) instead of Rocket.
Things to look for in review:
- No blocking calls (`std::fs`, heavy CPU work) directly inside `async fn`. Use `tokio::fs` or `tokio::task::spawn_blocking`.
- No lock from `std::sync::Mutex` held across an `.await`.

### 11. Tests

2022 had none. Now every module with logic has tests next to it:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn identical_files_have_no_changes() {
        let diff = diff_lines(&["a", "b"], &["a", "b"]);
        assert!(diff.iter().all(|line| line.change == LineChange::Unchanged));
    }
}
```

Snapshot tests with [`insta`](https://insta.rs) suit diff and merge output well: the expected output is stored in a file and reviewed when it changes.

## Review checklist

Clippy and CI cover style. When reviewing a change, look at:

1. **Errors:** any new `unwrap`/`expect`? Are errors returned with enough context to understand them?
2. **Types:** are domain concepts types (enums, newtypes), or strings and integers?
3. **Ownership:** borrowed parameters, no needless `.clone()`?
4. **Structure:** does each function stay at one level of abstraction, and each type have one job?
5. **Async:** anything blocking inside `async`, or a lock held across `.await`?
6. **Tests:** does the change come with tests for its behaviour, including failure cases?
7. **Public API:** is anything `pub` that doesn't need to be?

## Getting back into it

- [The Rust Book](https://doc.rust-lang.org/book/): skim chapters 9 (errors), 10 (generics and traits) and 16–17 (concurrency and async).
- [Rustlings](https://github.com/rust-lang/rustlings): small exercises, good for getting the syntax back into your fingers.
- [Clippy's lint list](https://rust-lang.github.io/rust-clippy/master/): when clippy flags something, its page explains why.
- Rewriting a small piece of tease yourself, like `travelling_salesman` in Rust, is a quick way to practise.
