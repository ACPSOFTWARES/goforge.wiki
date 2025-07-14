# Usage

Run `goforge <command> [args]`.

| Command | What it does |
|---------|--------------|
| `goforge new <pkg>` | Scaffold a new Go module in the current folder. |
| `goforge build` | Compile the project with optimized defaults. |
| `goforge run` | Execute the binary built in the previous step. |
| `goforge build run` | Build **and** run in a single command. |
| `goforge install` | Install the binary to `$GOBIN` (experimental). |

### Common flags

| Flag | Purpose |
|------|---------|
| `-o <file>` | Output file name for the build. |
| `--os <GOOS>` / `--arch <GOARCH>` | Target a specific platform. |
| `--debug` | Disable optimizations and include symbols. |

> See **[Cross-Compilation](Cross-Compilation.md)** for multi-platform recipes.