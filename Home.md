# GoForge 🚀

**GoForge** is a lightweight, zero-config build tool that removes boilerplate from Go development. It scaffolds projects, manages modules, optimizes binaries, and cross-compiles—all from one simple CLI.

|   |   |
|---|---|
| **Latest release** | Pre-Release v0.7.2-Beta |
| **License** | MIT |
| **Author** | Piyush Dugawa |
| **Requires** | Go 1.20 or newer |

---

## Why GoForge?

* **Rapid start-up** – `goforge new myapp` and you’re coding in seconds.  
* **Always tidy** – automatic `go mod tidy` after every build.  
* **Tiny, fast binaries** – built-in ldflags and `-trimpath` helpers.  
* **Cross-platform** – compile for Linux, macOS, Windows, ARM, etc.  
* **One-liner workflow** – `goforge build run` to iterate instantly.

> **Tip**: Skip to **[Usage](Usage)** for the full CLI reference.

---

### Quick start

```bash
# Install
go install github.com/your-org/goforge@latest

# Create a new project
goforge new hello-world
cd hello-world
goforge build run
