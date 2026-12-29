# Contributing to ShipForge

Thank you for contributing to **ShipForge**. This repository is a Windows desktop build, packaging, and release workbench written in Tauri v2 + native Rust (`src/src-tauri/`) with a plain HTML / CSS / ES Module frontend (`src/web/`, zero bundler and zero `node_modules`).

## Prerequisites

- **OS**: Windows 10 / 11 (x64)
- **Rust**: 1.80+ (`cargo`, `rustc`)
- **Node.js**: 20+ (used for JS syntax checks and contract selftests only)
- **PowerShell**: PowerShell 7 (`pwsh`)
- **NSIS**: 3.x (required only when building installers via `build.ps1`)

## Repository Layout

| Path | Responsibility |
|---|---|
| `src/src-tauri/src/` | Native Rust modules: `detector.rs` (8×8 framework detection), `preflight.rs` (3-layer scoped checks), `analyzer.rs` (directory size audit), `packager.rs` (secret guard, split ZIP, SHA-256 manifests), `version.rs` (SemVer & multi-file version sync), `transaction.rs` (rollback), `credentials.rs` (Windows DPAPI vault), `repo_client.rs` (WinHTTP multi-host streaming), `updater.rs` / `updater_host.rs` (3-channel auto-updater), `main.rs` (Tauri IPC & RAII project locks) |
| `src/web/` | Plain HTML / CSS / ES Module desktop UI (`index.html`, `updater.html`, `styles.css`, `js/`) |
| `src/web/js/api.selftest.mjs` | Frontend contract & typography/color/IPC selftest suite (24 checks) |
| `src/web/js/website.selftest.mjs` | Website & repository contract selftest |
| `website/` | Static GitHub Pages site (`https://bireo.github.io/ShipForge/`) |
| `build.ps1` | Parallel test gate, version bump, NSIS installer & portable ZIP builder |
| `tools/publish-release.ps1` | Atomic GitHub Releases uploader & local `127.0.0.1` loopback update feed server |

## Local Development & Verification

Before opening a pull request, run the full test gate from the repository root:

```powershell
# Run full test gate: JS syntax checks + frontend selftest + website selftest + Rust unit tests
pwsh -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -TestsOnly
```

If you only touched frontend or website files, you can run the Node contract tests directly for fast iteration:

```powershell
node .\src\web\js\api.selftest.mjs
node .\src\web\js\website.selftest.mjs
```

To verify a full release build (requires NSIS 3.x):

```powershell
# Build NSIS installer, portable ZIP, SHA256SUMS.txt, and latest.json without bumping version
pwsh -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -SkipTests
```

## Engineering Conventions

1. **Zero frontend bundler**: Keep `src/web/` in standard ES Modules, plain CSS, and plain HTML. Do not introduce `package.json`, `node_modules`, or heavy frontend frameworks into the desktop UI.
2. **Zero Release compiler warnings**: Rust changes must compile cleanly in Release mode with `0` warnings and pass all `cargo test` cases.
3. **Preserve safety invariants**:
   - Never log or persist plaintext access tokens (all credentials go through `credentials.rs` DPAPI encryption).
   - Never weaken `.env`/private-key/cert/`.git` packaging guards, UNC/path-traversal checks, or updater SHA-256 / host allowlist verification.
   - Mutating IPC commands must respect per-project RAII locks and transaction rollback boundaries.
4. **Keep documentation and tests in sync**:
   - Add unit tests in the relevant Rust module or contract assertions in `api.selftest.mjs` / `website.selftest.mjs` for bug fixes and new behaviors.
   - Update `README.md` and `README.en.md` together when changing user-facing features or CLI/build workflows.

## Pull Request Process

1. Fork the repository and create a focused branch from `main`.
2. Keep commits scoped and descriptive (e.g., `fix(repo_client): ...`, `feat(packager): ...`, `docs: ...`).
3. Ensure `.\build.ps1 -TestsOnly` passes locally.
4. Open a pull request filling out `.github/PULL_REQUEST_TEMPLATE.md` with clear reproduction or verification notes.
