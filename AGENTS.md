## Cursor Cloud specific instructions

This is a Go CLI project ("Make It Offline" — 离线安装包生成器). It requires **Go 1.25.1** (see `go.mod`).

### Key commands

| Task | Command |
|---|---|
| Install deps | `go mod download` |
| Build | `make build` (output in `dist/`) |
| Test | `go test ./...` |
| Lint | `go vet ./...` |
| Run | `./dist/make-it-offline <app@version> <os@version> <arch> <formats>` |

### Notes

- The only external Go dependency is `gopkg.in/yaml.v3`. No Node.js, Python, or other runtimes needed.
- RPM format generation requires Docker (to run `yumdownloader` in CentOS/RedHat containers). Docker is **not** needed for `docker-compose` format generation or tests.
- Generated packages are placed in `output/` by default. Clean up with `rm -rf output/`.
- Cross-compilation: `make cross` builds for linux/darwin/windows × amd64/arm64 into `dist/`.
- `CGO_ENABLED=0` is set by the Makefile for portable cross-compilation.
