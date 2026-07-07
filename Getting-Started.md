# Getting Started with Torvik

> [!IMPORTANT]
> **[07/26]** The **Torvik Wiki** is currently in the process of being updated to reflect the latest changes that came with v1.1.0 of Torvik. As we're working to get it updated, please feel free to check out the **[docs](https://github.com/torvik-lang/torvik#documentation)** or the **[readme](https://github.com/torvik-lang/torvik#torvik)**, which are both always up to date in the meantime. If you don't see this notice on a wiki page, then it means it has been updated and is current. Thank you for you patience.   

Welcome! This guide will help you install Torvik and run your first program.

## Prerequisites

- A supported operating system (Linux x86_64 is fully supported, macOS experimental)
> [!NOTE]
> Window's support is coming in v1.1. 
- `clang` installed (Torvik uses it as the linker and LLVM backend)

**Install clang:**
- **Ubuntu/Debian**: `sudo apt install clang`
- **macOS**: `xcode-select --install`
- **Solus**: `sudo eopkg install clang`

## Installation

The easiest way to install Torvik is using the one-line installer:

```bash
curl -fsSL https://raw.githubusercontent.com/torvik-lang/torvik/main/install.sh | sh
```

**This will:**

- **Download the latest version**
- **Place torvc (compiler) and rune (project tool) in ~/.torvik**
- **Add Torvik to your PATH**
- **Install the runtime and standard library**

After installation, restart your shell or run:

```bash
source ~/.bashrc
```
Verify the installation:

```bash
rune version
```

## Creating your first project ##

Use the `rune` tool to create and manage projects:

```
# Create a new project
rune new hello_torvik
cd hello_torvik

# Build and run it
rune run
```
## Compiling a Single File ##

You can also compile individual `.tv` files directly:

```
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
## Updating Torvik ##

To update to the latest version, simply re-run the installer:
> [!NOTE]
> Rune will be able to install updates in v1.1.

```
curl -fsSL https://raw.githubusercontent.com/torvik-lang/torvik/main/install.sh | sh
```

## Next Steps ##

- **Read the [Language Guide](Language-Guide) to learn Torvik syntax and features**
- **Explore the [Toolchain](Toolchain) page for more on `torvc` and `rune`**
- **Check out the [Standard Library](Standard-Library) reference**
- **Join the discussion on [GitHub Discussions](https://github.com/torvik-lang/torvik/discussions)**

