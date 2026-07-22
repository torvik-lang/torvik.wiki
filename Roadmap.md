# Torvik Roadmap

This page outlines the current development direction for Torvik.

## v1.4.0 (Current — Stable)

- **Optional (`^`) and variadic (`*`) parameters** — mark a trailing parameter `^` to let
  callers omit it (it takes a type-appropriate zero), or `*` to gather the remaining
  arguments into a `list<T>`. They combine in the order required → optional → variadic, and
  arity errors are clean located ranges.
- **Comprehensive argument type-checking** — a definite mismatch between an argument and its
  parameter (string vs number, container vs scalar, `f64` vs integer, str-list vs raw-list)
  is a clean located error instead of silent garbage.
- **Boolean chaining is limit-free** — `&&` / `||` work as values bound to a variable, chain
  any number of operands, and a boolean-returning builtin or user function can be compared to
  `true` / `false` directly.
- **`std::net`** — an opt-in HTTP layer (`apply std::net;`) with request parsing, MIME types,
  and binary-safe file serving over transport primitives that dead-strip out when unused.
  Powers Vefna's `vefna serve`.
- **`chr(code)` and `fs_size(path)` builtins**; **standard library v1.3.0**.
- **`rune` decoupled** into its own repository, versioned independently.
- Fixes: exhaustive `when` flow-checker false positive; boolean-literal argument IR; `bool`
  user-function return storage; single-character function-name resolution under `apply std`.

## v1.3.0 (Stable)

The concurrency release.

- **Ravens: concurrent tasks** — `raven` spawns any `df` function on its own OS thread,
  fire-and-forget or with a `task<T>` handle collected by `join`. Arguments deep-copy at
  the spawn, spawned functions must be self-contained (no globals — enforced at compile
  time), and the reference-counting runtime stays lock-free across threads.
- **Bridges: typed channels** — `bridge<T>` is a buffered, thread-safe queue between
  tasks (`bridge_new` / `send` / `recv` / `try_recv` / `bridge_close`). Values deep-copy
  on send; `try_recv` returns a `result<T>` that goes err exactly once the bridge is
  closed **and** drained — the clean end for a worker loop. Multiple producers and
  consumers are fully supported.
- **Interpolation scoped to `echo`, `echo!`, and `fmt`** — a string literal written
  directly as an argument of those three interpolates as before (`{name}`, expressions,
  `{{` escapes). A string literal anywhere else is plain data: braces are ordinary
  characters, so CSS, JSON, and template text need no escapes.
- **Variadic `str_concat`** — folds any number of arguments left to right; a one-argument
  call is a clean compile error instead of a silent drop.
- **Table iteration** — `table_keys(t)` returns every key as a **sorted** `list<str>`,
  so loops over a table are reproducible. Also fixed: functions returning a `table` or
  `bag` no longer hand back freed memory.
- **File-system surface for real tools** — `dir_list`, `fs_is_dir`, binary-safe
  `fs_copy`, and recoverable I/O via `try_writefile` / `try_appendline` / `try_fs_copy`,
  plus an `unused_result` warning category.
- **Standard library v1.2.0** — a new `std::convert` module (base conversions, safe
  parsing) plus additions across `std::strings`, `std::list`, and `std::math`.

v1.3.0 also powers [Vefna](https://github.com/torvik-lang/vefna), a parallel static
site generator written entirely in Torvik — it renders pages on eight raven worker
threads and wove the [Torvik website](https://torvik-lang.github.io).

## Previously shipped

- **v1.2.1** — patch: warnings reach `rune run` users, unannotated declarations no
  longer silently compile broken, clearer bare-builtin errors, correct line numbers
  under `apply`.
- **v1.2.0** — `aett` enumerations with exhaustiveness-checked `when` pattern matching,
  the compile warnings system, completed `result<T>` error handling, `find()`,
  independent standard-library versioning, and Windows `.tv` file-type icons.
- **v1.1.x** — expression chaining everywhere, full 128-bit integers, weave argument
  insertion, block comments, direct collection iteration, expression interpolation,
  `rune update` / full `rune uninstall`, symlink-safe `fs_remove`, reproducible Windows
  builds — and **full Windows (x86-64) support**.
- **v1.0.0** — the self-hosting milestone: `torvc` and `rune`, written in Torvik,
  compiling themselves to a byte-identical fixpoint.

## Planned

### Near-term quality

- **Flow analysis: exhaustive `when`** — a `when` over an aett that covers every
  variant, with every arm returning, will satisfy the must-return check directly
  (today the idiom is assign-then-return). Planned as a post-v1.3.0 patch.

### Platforms

- **Official macOS support** — needs real Apple hardware for credible testing
  (Apple Silicon ABI, Mach-O linking, codesigning); scheduled once hardware access
  is sorted.

### Language & types

- **`shape`** — structs / record types.
- **`pub`** — visibility / export control.
- **`f32`**, a dedicated **`char`** type, and **fixed-size arrays** (`[T; N]`).
- **`\u{...}` Unicode escapes**.

### Standard library & tooling

- **Method syntax** — method-style calls on standard-library types (e.g.
  `s.str_cmp(t)`); the library keeps growing as plain functions in the meantime.
- **Rune Library** — the package registry (`rune add` / `remove` / `update` against a
  `[runes]` section). A substantial project with real hosting costs; timeline depends
  on planning and sponsorship.

### Memory & runtime

- **Cycle detector** — detect and reclaim reference cycles, ahead of constructs
  (nested mutable containers) that could create them.
- **C → Torvik runtime port** — migrate the C runtime to Torvik over time.

## How to Follow Progress

- Check the [Releases](https://github.com/torvik-lang/torvik/releases) page for updates
- Watch the repository for new activity
- Join [Discussions](https://github.com/torvik-lang/torvik/discussions) to share feedback

The roadmap is living and will evolve based on community input and development priorities.

## What's Next?

- Find out how to [Contribute](Contributing) to Torvik.
- Have any questions? See our [FAQ](FAQ).

**Last updated:** July 2026 (v1.4.0)