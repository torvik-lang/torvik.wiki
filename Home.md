# Welcome to the Torvik Wiki

**Torvik** is a self-hosting, compiled, general-purpose programming language focused on performance, simplicity, and systems development.

## Quick Links

- **[Getting Started](Getting-Started)** — Installation and first steps
- **[Language Guide](Language-Guide)** — Syntax, types, and core features
- **[Toolchain](Toolchain)** — `torvc` compiler and `rune` project tool
- **[Standard Library](Standard-Library)** — Built-in functions and modules (now its own [repository](https://github.com/torvik-lang/std))
- **[Roadmap](Roadmap)** — Current plans and future direction
- **[Contributing](Contributing)** — How to help improve Torvik
- **[FAQ](FAQ)** — Frequently asked questions

## What is Torvik?

Torvik is a statically-typed, compiled language that produces native binaries with no virtual machine or garbage collector. It features:

- Automatic reference counting for deterministic memory management
- **Systems and OS development** — raw pointers, `shape` value structs, volatile MMIO, inline assembly, and freestanding builds that boot on bare hardware ([Forge your first kernel](https://github.com/torvik-lang/torvik/tree/main/examples/kernel))
- Concurrency without data races — `raven` tasks and typed `bridge` channels
- Optional (`^`) and variadic (`*`) function parameters, with call-site type checking
- Networking, opt-in — `apply std::net;` for a small HTTP layer with binary-safe file serving
- Self-hosting compiler and tools (written in Torvik itself)
- Clean, Norse-inspired syntax (`df`, `check`, `whilst`, `guard`, `rune`, etc.)
- Strong focus on usability and performance

## Quick Example

```tv
df main() -> void {
    echo!("Hello from Torvik!");
}
```
## Useful Resources

- [Repository](https://github.com/torvik-lang/torvik)
- [Install Torvik](https://github.com/torvik-lang/torvik#install)
- [Releases](https://github.com/torvik-lang/torvik/releases)
- [Discussions](https://github.com/torvik-lang/torvik/discussions)