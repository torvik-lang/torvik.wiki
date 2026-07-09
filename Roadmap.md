# Torvik Roadmap

This page outlines the current development direction for Torvik.

## v1.1.3 (Current — Stable)

A stability release: a full compiler-wide audit for silent wrong answers, silent no-ops, and compile-then-crash holes, backed by a new 78-case end-to-end test suite (shipping in the repo under `dev/tests` with Linux and Windows runners) and verified on both platforms. No breaking changes.

**Correctness**
- Leading unary minus now binds to exactly one value everywhere (`-m + 2` is `(-m) + 2`), with type-aware negation for `f64` and `i128`
- `fixed` immutability is enforced at compile time — locals and globals, plain and compound reassignment
- Return types are checked (`df f() -> str { return 5; }` is now a clean error instead of a crash)
- Weave stages are arity- **and** type-checked; integer-returning weaves inside `echo!()` no longer crash
- `bag<T>` reference counting repaired (a use-after-free that access-violated on Windows)
- Booleans print `true`/`false` consistently (literals, `tostr`, `fs_exists`)
- `list<bool>` element reads and `list<u64>` element division fixed

**Windows**
- Large-integer printing fixed (`long` is 32-bit on Win64, so `int_to_str` truncated big values)
- `readkey()` now honors redirected stdin instead of blocking on the console
- `apply std;` fixed on every Windows install (the installer never shipped `std.tv`)

**Implemented as documented**
- `~` (bitwise NOT), `upper()`/`lower()` as ordinary calls, zero-arg console builtins (`read()`, `readint()`, `readfloat()`, `readbool()`), full-range `i128`/`u128` global literals, `torvc file.tv` deriving its output name from the source file
- New additive `readkey_str()` — the pressed key as a 1-char string (`readkey()` keeps its i64 byte return unchanged)

## v1.1.2

A patch release focused on `rune update` robustness. No language or compiler changes:

- **Version-pinning fix** — installing a pinned version (e.g. `rune update v1.1.0`) now reports the correct version afterward; version-specific content (the `VERSION` marker, runtime, stdlib) is pulled from the matching release tag instead of `main`.
- **Clean rate-limit handling** — `rune update` now prints a short, clear message when GitHub rate-limits a download (HTTP 429) instead of a raw exception dump, on both Windows and Linux.
- **Windows self-update tidy-up** — the leftover `rune.exe.old` from an in-place update is cleaned up automatically on the next run.

## v1.1.1

A patch release on top of v1.1.0 focused on security hardening and Windows build reproducibility:

- **`fs_remove` is now symlink-safe** — the recursive delete behind `rune clean` uses the `openat`/`unlinkat` family on POSIX (and skips reparse points on Windows), closing a time-of-check/time-of-use race so deletions can't be tricked into escaping the target tree.
- **Reproducible Windows builds** — identical source now links to byte-identical `.exe` files (the PE header timestamp is no longer embedded).
- **`rune update` self-update fix on Windows** — updating no longer trips over Windows' lock on a running executable.

## v1.1.0

A major feature release that smoothed out v1.0 limitations and added Windows support.

**Language & compiler**
- Expression chaining (stage 2) — comparisons accept any operand shape on either side; the "bind to a variable first" rule is gone
- Strings compare by content everywhere
- `u64` signedness is per-operand
- Full 128-bit integers (`i128`/`u128`), including in lists
- Weave argument insertion: `x ~> f(a, b)`
- Short-circuiting ternary (`cond ?> a !> b`)
- Block comments (`#- ... -#`), inclusive ranges (`START..+END`)
- Direct collection iteration (`each x in xs`)
- Expression interpolation (`echo!("sum={a + b}")`)
- `list<f64>`, `list_pop`, and collection element-type inference

**Standard library & tooling**
- System introspection builtins (`sys_os_name()`, `sys_cpu_count()`, …)
- `typeof(x)` and `appendline(path, line)`
- `rune update` (with version pinning) and full `rune uninstall` cleanup
- Project minimum-version requirement in `torvik.rune`

**Platform**
- **Full Windows support (x86-64)** — native `torvc.exe` and `rune.exe`, PowerShell installer

---

## v1.2.0 (Planned)

- **`task`** — async / concurrent tasks
- **Warnings system** — compile-time warnings (unused variables/imports, unreachable code, deprecations)
- **Official macOS support** — tested builds, installer, and CI coverage (macOS is not supported today)
- Continued standard-library and tooling growth

## Longer-Term Vision

- `shape` (structs / records), `when` pattern matching, basic `enum` support
- `pub` visibility control
- Result types (`Result<T>`) and methods syntax (`s.method()`)
- Fixed-size arrays and more numeric types (`f32`, a dedicated `char`)
- Cycle detection for reference counting
- External package support and a richer ecosystem

---

## How to Follow Progress

- Check the [Releases](https://github.com/torvik-lang/torvik/releases) page for updates
- Watch the repository for new activity
- Join [Discussions](https://github.com/torvik-lang/torvik/discussions) to share feedback

The roadmap is living and will evolve based on community input and development priorities.

## What's Next?

- Find out how to [Contribute](Contributing) to Torvik.
- Have any questions? See our [FAQ](FAQ).

**Last updated:** July 2026 (v1.1.3)