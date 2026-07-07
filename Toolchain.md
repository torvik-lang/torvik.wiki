# Torvik Toolchain

> [!IMPORTANT]
> **[07/26]** The **Torvik Wiki** is currently in the process of being updated to reflect the latest changes that came with v1.1.0 of Torvik. As we're working to get it updated, please feel free to check out the **[docs](https://github.com/torvik-lang/torvik#documentation)** or the **[readme](https://github.com/torvik-lang/torvik#torvik)**, which are both always up to date in the meantime. If you don't see this notice on a wiki page, then it means it has been updated and is current. Thank you for you patience.   


Torvik comes with two main command-line tools:

- **`torvc`** — The compiler (turns `.tv` files into native executables)
- **`rune`** — The project and build tool (recommended for most development)

Both tools are themselves written in Torvik (self-hosting).

---

## `torvc` — The Compiler

Use `torvc` to compile individual files:

```bash
torvc hello.tv -o hello     # Compile to executable "hello"
./hello
```
---

## Useful flags

**Flag**      **/**       **Purpose**
          
- `-o <name>`:       Set output executable name
- `--final`:         Production build (optimized + stripped)
- `-q / --quiet`:    Suppress success message
- `-v / --verbose`:  More detailed output
- `--version`:       Show Torvik version

>[!IMPORTANT]
> You need `clang` installed and available in your `PATH`.

---

## Project Tool (Recommended)

**rune** is the best way to work on real projects. It handles project creation, building, and running.

### Creating a Project

```bash
rune new myapp      # Creates a new project directory
cd myapp
rune run            # Build + run or use rune build just to build.
```

A new project has this structure:

`torvik.rune` — project manifest
`src/main.tv` — entry point (`df main()`)

### Main Commands

**Commands** / **Description** 

- `rune new <name>`:     Create new project
- `rune init`:           Initialize in current directory
- `rune run`:            Incrementally build and run
- `rune build`:          Build the project
- `rune build --final`:  Production build
- `rune clean`:          Remove build artifacts
- `rune list`:           Show project information
- `rune version`:        Show versions
- `rune help`:           Display's all commands/help section

>[!Note]
> rune run is incremental — subsequent runs are very fast if nothing changed.

### Production Builds

Use `--final` for release binaries:

```bash
rune build --final
# or 
torvc main.tv -o myapp --final
```
This enables maximum optimization and strips debug symbols.

---

## Next Steps

- Explore built-in functions in the [Standard Library](Standard-Library)
- See the full tooling details in the repo: [docs/TOOLING.md](https://github.com/torvik-lang/torvik/blob/main/docs/TOOLING.md)

