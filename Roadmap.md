# Torvik Roadmap


> [!IMPORTANT]
> **[07/26]** The **Torvik Wiki** is currently in the process of being updated to reflect the latest changes that came with v1.1.0 of Torvik. As we're working to get it updated, please feel free to check out the **[docs](https://github.com/torvik-lang/torvik#documentation)** or the **[readme](https://github.com/torvik-lang/torvik#torvik)**, which are both always up to date in the meantime. If you don't see this notice on a wiki page, then it means it has been updated and is current. Thank you for you patience.   



This page outlines the current development direction for Torvik.

## v1.0 (Current — Stable)

Torvik v1.0 is a solid, self-hosting foundation with:
- Clean Norse-inspired syntax
- Automatic reference counting (no GC)
- Native LLVM compilation
- Core collections (`list`, `table`, `bag`)
- Project tool (`rune`) and compiler (`torvc`)

---

## v1.1.0 (Coming Soon)

This release will focus on smoothing out v1.0 limitations and adding several highly requested features.

### Major Improvements Planned

**Language & Compiler**
- Better expression chaining (less need to bind function results to variables)
- Improved type inference for collections
- Short-circuiting ternary operator
- Block comments
- Inclusive ranges (`..=`) and better collection iteration

**New Language Features**
- `shape` (structs / records)
- `when` pattern matching
- Basic `enum` support
- `pub` visibility control

**Standard Library & Tooling**
- External package support via the Rune Library (`rune add ...`)
- More math and string helpers
- Warnings system (unused variables, etc.)

**Platform**
- Full Windows support (installer + native experience)
- Further runtime improvements

---

## Longer-Term Vision

- Full async / tasks
- Result types (`Result<T>`)
- Methods syntax (`s.method()`)
- Fixed-size arrays and more numeric types (`f32`, dedicated `char`)
- Cycle detection for reference counting
- Richer standard library and ecosystem tools

---

## How to Follow Progress

- Check the [Releases](https://github.com/torvik-lang/torvik/releases) page for updates
- Watch the repository for new activity
- Join [Discussions](https://github.com/torvik-lang/torvik/discussions) to share feedback

The roadmap is living and will evolve based on community input and development priorities.

## What's Next? 

- Find out how to [Contribute](Contributing) to Torvik.
- Have any questions? See our [FAQ's](FAQ).  

**Last updated:** July 2026 (v1.0 era)