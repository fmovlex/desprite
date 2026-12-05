## 1.1.0

Maintenance release: modernized build, no functional changes to splitting.

- Builds with Go modules (Go 1.26+); dep and the vendor directory were removed.
- Install with `go install github.com/fmovlex/desprite@latest`.
- Dependencies updated to their latest versions; unused viper and pkg/errors dropped.
- CSS parsing now uses upstream `github.com/aymerick/douceur` (library users: `pkg` functions take/return its `css` types).
- Fixed a missing error detail when the output directory can't be created.
- Release binaries are built by GitHub Actions and now include arm64 for Windows, macOS and Linux.

## 1.0.0

Desprite was rewritten from scratch in Go.

- External GraphicsMagick dependency removed.
- Multiple CSS files support added.
- Logging/verbosity flags tweaked a bit.