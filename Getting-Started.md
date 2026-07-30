# Getting Started with Torvik

Welcome! This guide will help you install Torvik and run your first program.

## Prerequisites

- A supported operating system: **Linux (x86_64)** and **Windows (x86_64)** are both fully supported. macOS is not yet supported (planned for a future version once real Apple hardware is available for testing).
- `clang` installed — Torvik uses it as the linker and LLVM backend.

**Install clang:**
- **Ubuntu/Debian**: `sudo apt install clang`
- **Solus**: `sudo eopkg install clang`
- **Windows**: you need a clang that bundles the MinGW-w64 headers/libraries (plain LLVM alone lacks the C headers). Any one of these on your `PATH` works:
  - [LLVM-MinGW](https://github.com/mstorsjo/llvm-mingw/releases) (simplest, self-contained)
  - MSYS2: `pacman -S mingw-w64-clang-x86_64-toolchain`
  - [WinLibs](https://winlibs.com)

## Installation

### Linux

The easiest way to install Torvik is the one-line installer:

```bash
curl -fsSL https://raw.githubusercontent.com/torvik-lang/torvik/main/linux/install.sh | sh
```

### Windows (PowerShell)

```powershell
iwr -useb https://raw.githubusercontent.com/torvik-lang/torvik/main/windows/install.ps1 | iex
```

**The installer will:**

- Download the latest release
- Place `torvc` (the compiler) and `rune` (the project tool) in your Torvik home (`~/.torvik` on Linux, `%USERPROFILE%\.torvik` on Windows)
- Add Torvik to your `PATH`
- Install the runtime and standard library

After installation, open a **new terminal** (so the `PATH` change takes effect), or on Linux run:

```bash
source ~/.bashrc
```

Verify the installation:

```bash
rune version
```

## Creating your first project

Use the `rune` tool to create and manage projects:

```bash
# Create a new project
rune new hello_torvik
cd hello_torvik

# Build and run it
rune run
```

## Running a single file

The quickest way to try something is to let `torvc` run it — compile, execute, and
clean up, with no binary left behind:

```bash
torvc hello.tv
```

Anything after the filename is passed to the program, where `args()` and `args_get(i)`
read it:

```bash
torvc scan.tv report.csv
```

## Compiling a single file

You can also compile individual `.tv` files directly with the compiler:

```bash
# Create a simple program
cat > hello.tv << EOF
df main() -> void {
    echo!("Hello from Torvik!");
}
EOF

# Compile and run
torvc hello.tv -o hello
./hello
```

On Windows, the compiler emits a `.exe`:

```powershell
torvc hello.tv -o hello.exe
.\hello.exe
```

## Updating Torvik

`rune` can update the toolchain in place:

```bash
# Update to the latest release
rune update
```

You can also pin a version:

```bash
rune update v1.1.1   # an exact release
rune update v1.1     # the newest 1.1.x
rune update v1       # the newest 1.x
```

A bare `rune update` first checks whether you're already on the latest release and tells you if so. If the latest is a new **major** version, it warns you about possible breaking changes and asks you to confirm before updating. Use `--yes` to skip the prompt and `--force` to reinstall even if you're already current.

## Next Steps ##

- **Read the [Language Guide](Language-Guide) to learn Torvik syntax and features**
- **Explore the [Toolchain](Toolchain) page for more on `torvc` and `rune`**
- **Check out the [Standard Library](Standard-Library) reference**
- **Join the discussion on [GitHub Discussions](https://github.com/torvik-lang/torvik/discussions)**