<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg" />
  <img src="docs/assets/banner-light.svg" alt="ShipForge — Windows Local Multi-Framework Build, Split Packaging and Multi-Host Release Studio" width="100%" />
</picture>

[简体中文](README.md) · **English**

[![Live Site](https://img.shields.io/badge/Live_Site-bireo.github.io%2FShipForge-2563eb?style=flat-square)](https://bireo.github.io/ShipForge/?lang=en)
[![Latest Release](https://img.shields.io/github/v/release/Bireo/ShipForge?style=flat-square&color=0ea5e9&label=Release)](https://github.com/Bireo/ShipForge/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Bireo/ShipForge/total?style=flat-square&color=0f766e&label=Downloads)](https://github.com/Bireo/ShipForge/releases)
[![Pages](https://img.shields.io/github/actions/workflow/status/Bireo/ShipForge/pages.yml?style=flat-square&label=Pages)](https://github.com/Bireo/ShipForge/actions/workflows/pages.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=flat-square)](LICENSE)
[![Windows 10/11 x64](https://img.shields.io/badge/Windows-10%2F11_x64-0284c7?style=flat-square)](#download--install)

[Preview](#preview) · [Download & Install](#download--install) · [Why ShipForge](#why-shipforge) · [Core Features](#core-features) · [Release Pipeline Architecture](#release-pipeline-architecture) · [Metrics & Local Build](#metrics--local-build)

<br />

<a href="https://bireo.github.io/ShipForge/?lang=en">
  <img src="docs/assets/social-preview.png" alt="ShipForge Desktop Workspace Overview" width="100%" />
</a>

</div>

---

**ShipForge** is a local Windows desktop studio for multi-framework builds, split packaging, atomic version sync, and multi-host release publishing. Built with Tauri v2 and native Rust with zero frontend bundler and zero external upload CLI dependencies, the NSIS installer ships at `3.40 MB` and covers project detection, scoped preflight checks, secret leak guards, and direct streaming releases.

## Preview

Interactive tabs and zoomable screenshots are available on the [live site](https://bireo.github.io/ShipForge/?lang=en). Core workspace views:

| Release Overview & No-Rebuild Deployment | Multi-Framework Presets & Scoped Preflight Check |
|---|---|
| ![Release Overview and No-Rebuild Deploy](docs/assets/screenshots/01-overview-pipeline.png) | ![Multi-Framework Presets and Prerequisite Check](docs/assets/screenshots/02-compile-prereq.png) |

<details>
<summary>More workspace screenshots (Size Audit & Secret Guard / Multi-Host Publishing / Split Changelog / Built-In Auto-Updater)</summary>

<br />

| Directory Size Analysis, Secret Guard & Split Packaging | Multi-Platform Release Manager (GitHub / Gitee / GitLab / Gitea) |
|---|---|
| ![Directory Analysis and Sensitive File Guard](docs/assets/screenshots/03-package-split.png) | ![Multi-Platform Release Manager](docs/assets/screenshots/04-release-repos.png) |

| Split-Pane Changelog & Atomic Version Sync | Preferences & 3-Channel Auto-Updater |
|---|---|
| ![Split-Pane Changelog and Version Sync](docs/assets/screenshots/05-version-changelog.png) | ![Preferences and Official Auto-Updater](docs/assets/screenshots/06-updater-prefs.png) |

</details>

## Download & Install

Requires **Windows 10 / 11 (x64)**. See [CHANGELOG.md](CHANGELOG.md) and [GitHub Releases](https://github.com/Bireo/ShipForge/releases/latest) for release history.

| Package | File Pattern | Measured Size | Notes |
|---|---|---|---|
| Installer (NSIS) | `ShipForge_*_x64-setup.exe` | ~3.4 MB | Standard install with Start Menu shortcuts; future updates upgrade silently in place (`/S /UPDATE`) |
| Portable (ZIP) | `ShipForge_*_x64-portable.zip` | ~4.7 MB | Extract and run `shipforge.exe`; native Rust atomic backup swap rolls back automatically on failure |
| Verification & Feed | `SHA256SUMS.txt` · `latest.json` | < 4 KB | Published with every release for offline checksum verification and built-in update resolution |

- **Three-channel built-in auto-updater**: Open `Preferences -> 版本与更新` to check updates through `latest.json` -> 302 tag redirect -> GitHub API / rate-limit-free Atom prerelease feed. A standalone updater host (`shipforge-updater.exe`) verifies SHA-256 and PE/ZIP headers before applying updates.
- **Verified data directory migration**: Project configs, managed toolchains, and update caches default to `%APPDATA%\ShipForge` and can be migrated to another drive with SHA-256 verification under `Preferences -> 存储与扫描`.

## Why ShipForge

| Dimension | Ad-Hoc Scripts & Manual Releases | ShipForge |
|---|---|---|
| Framework & environment detection | Custom build glue per repository; missing toolchains surface halfway through a build | Auto-detects `8` languages × `8` packaging shells and runs 3-layer project-scoped preflight checks with an explicit install plan |
| Secret hygiene & upload size limits | Easy to pack `.env`, private keys, certs, or `.git` into public archives; manual splitting for host caps | Blocks sensitive files and `.git` by default, ranks largest files before packing, and splits archives (e.g. 95 MB) with `SHA256SUMS.txt` |
| Version alignment & failure recovery | Multi-file version edits drift easily; failed runs leave dirty local commits and mismatched tags | Atomically syncs versions across manifests and changelog; rolls back unverified edits on cancel/failure while preserving verified artifacts |
| Multi-host uploads & token security | Plaintext PATs scattered across env vars or shell scripts; dropped uploads restart from zero | Windows DPAPI per-user encrypted vault (zero plaintext on disk); WinHTTP 64 KB streaming to 4 hosts with draft-first atomic publish and post-upload verification |

## Core Features

- **Release overview & no-rebuild deploy**: Consolidates version sync status, build presets, bound repositories, and workspace changes. Detects externally built artifacts for the active version and surfaces a dedicated deploy card; unified channel resolution forces prerelease suffixes to prerelease channels and prompts on mismatched channel selections.
- **8 × 8 multi-framework detection & 3-layer preflight**: Detects Rust, Node/TS, Python, Go, C#/.NET, Dart/Flutter, C/C++ (CMake), and Java (Maven/Gradle), alongside Tauri, Electron, Wails, PyInstaller, NSIS, Inno Setup, and hybrid shells. Preflight checks only the compilers, dependencies, and repository bindings required by the active project.
- **Directory size audit, secret guard & split packaging**: Inspects directory footprints and top large files while skipping `target/` and `node_modules/`. Blocks `.env`, private keys, certificates, and `.git` by default; supports reusable packaging presets, multi-volume 95 MB splitting, and SHA-256 manifest generation.
- **WinHTTP streaming multi-host release & DPAPI vault**: Publishes directly to GitHub, Gitee, GitLab, and Gitea with tokens encrypted via Windows DPAPI (`CryptProtectData`). New public GitHub releases stage as Draft first, verify all uploaded assets and sizes, then publish atomically while supporting online release note editing, `latest.json` sync, recall, and asset deletion.
- **Atomic multi-file version sync & split-pane changelog**: Keeps `tauri.conf.json`, `Cargo.toml`, `package.json`, `pyproject.toml`, `*.csproj`, `pubspec.yaml`, and custom regex targets aligned. Isolates drafts per version and aggregates real changes since the last stable release instead of writing boilerplate placeholders.
- **3-channel auto-updater & runtime guardrails**: Pins updates to `Bireo/ShipForge`, blocks HTTPS downgrades, off-host redirects, Zip Slip, ZIP bombs, and UNC paths, and refuses to interrupt active build or release jobs.

## Release Pipeline Architecture

```mermaid
flowchart LR
    A["Project Import & 8×8 Detect"] --> B["3-Layer Project Preflight"]
    B --> C["Size Audit & Secret Guard"]
    C --> D["Atomic Version Sync & Build"]
    D --> E["WinHTTP + DPAPI Multi-Host Publish"]
    E --> F["Draft Stage -> Asset Verify -> Atomic Publish"]
    D -. "Failure / Cancel" .-> R["Transaction Rollback of Unverified Edits\n(Verified Artifacts Kept)"]
    E -. "Network Fault" .-> R2["Resume Check Without Re-Upload / Hard Stop"]
```

## Metrics & Local Build

<details>
<summary>Measured Metrics & Support Matrix</summary>

| Metric | Measured Result | Notes |
|---|---|---|
| Current source version | `v1.5.2` | Full history in [CHANGELOG.md](CHANGELOG.md) |
| Artifact footprint (v1.4.0 measured baseline) | App exe `11.32 MB` · Installer `3.40 MB` · Portable `4.71 MB` | Tauri v2 + native Rust; uses system WebView2 and WinHTTP |
| Automated test gate | `112+` Rust tests + `24/24` frontend contract tests + website contract test, `0` Release warnings | Parallel test gate ~`21.4 s` (v1.4.0 baseline) |
| Release build time (v1.4.0 measured baseline) | Incremental `~10–40 s` · Full build + NSIS + ZIP `~1m12s` | `rust-lld` + parallel codegen-units + parallel SHA-256 |
| Multi-project isolation | Tasks, logs, progress, version buckets, workspaces & RAII project lock isolated by `projectId` | Includes non-Git file fingerprint watcher & external build lock monitor |
| Language & packager matrix | `8` languages × `8` packaging shells | Rust, Node, Python, Go, .NET, Flutter, C++, Java |

</details>

<details>
<summary>Stack, Local Build & Publish Commands</summary>

#### Stack

- **Desktop shell & native modules**: Tauri v2 + Rust (`src/src-tauri/src/`: `detector.rs`, `preflight.rs`, `analyzer.rs`, `packager.rs`, `version.rs`, `transaction.rs`, `credentials.rs`, `repo_client.rs`, `updater.rs`, `updater_host.rs`)
- **Frontend**: Plain HTML / CSS / ES Modules (`src/web/`) with zero bundler and zero `node_modules`
- **Third-party crates & fonts**: See [THIRD_PARTY.md](THIRD_PARTY.md)

#### Local Development, Tests & Release Commands

Requirements: Windows x64, Rust 1.80+, Node.js 20+, PowerShell 7 (`pwsh`), NSIS 3.x.

```powershell
git clone https://github.com/Bireo/ShipForge.git
cd ShipForge

# 1. Run full test gate (JS syntax + 24/24 frontend selftest + website selftest + Rust tests)
pwsh -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -TestsOnly

# 2. Bump version and build NSIS installer, portable ZIP, SHA256SUMS.txt & latest.json
pwsh -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -Bump patch

# 3. Publish atomically to GitHub Releases (requires gh auth login)
pwsh -NoProfile -ExecutionPolicy Bypass -File .\tools\publish-release.ps1 -UploadGitHub

# 4. Run a local 127.0.0.1 loopback update feed
pwsh -NoProfile -ExecutionPolicy Bypass -File .\tools\publish-release.ps1 -ServeLocal -Port 18765
```

Detailed release and update verification instructions are documented in [docs/发包与在线更新指南.md](docs/发包与在线更新指南.md).

</details>

<details>
<summary>Sponsor & Support</summary>

<br />

ShipForge is free, open-source, and ad-free. If it saves you time when building and releasing software, feel free to buy the author a coffee or star the repository.

<div align="center">
  <table>
    <tr>
      <td align="center" width="240">
        <img src="website/assets/sponsor/wechat.jpg" width="190" alt="WeChat Pay QR" /><br />
        <sub>WeChat Pay</sub>
      </td>
      <td align="center" width="240">
        <img src="website/assets/sponsor/alipay.jpg" width="190" alt="Alipay QR" /><br />
        <sub>Alipay</sub>
      </td>
    </tr>
  </table>
</div>

</details>

---

Licensed under [MIT](LICENSE) · [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [Code of Conduct](CODE_OF_CONDUCT.md)

More from Bireo: [Biro](https://github.com/Bireo/Biro) · [Qlink](https://github.com/Bireo/Qlink) · [QDisk](https://github.com/Bireo/QDisk) · [ShipForge](https://github.com/Bireo/ShipForge) · [solidworks-modeling-skill](https://github.com/Bireo/solidworks-modeling-skill)

<div align="center">

<a href="https://www.star-history.com/#Bireo/ShipForge&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Bireo/ShipForge&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=Bireo/ShipForge&type=Date" />
    <img alt="ShipForge Star History Chart" src="https://api.star-history.com/svg?repos=Bireo/ShipForge&type=Date" width="100%" />
  </picture>
</a>

</div>
