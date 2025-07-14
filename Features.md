# Feature Highlights

| | |
|-|-|
| 🔧 **Project Initialization** | `goforge new` sets up `go.mod`, .gitignore, and a Hello-world main. |
| 📦 **Module Management** | Auto-runs `go mod tidy`; your `go.sum` is always current. |
| 🚀 **Optimized Builds** | Uses `-ldflags="-s -w"` and `-trimpath` for size & speed. |
| 🌍 **Cross Compilation** | Convenience flags map to Go’s `GOOS`/`GOARCH`. |
| ⚡ **One-liner Iteration** | `goforge build run` shaves off keystrokes during dev. |

Under the hood GoForge is just Go tooling—no lock-in.
