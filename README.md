<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg" />
  <img src="docs/assets/banner-light.svg" alt="ShipForge 轻筑 — Windows 本地多框架构建、分包与多平台发布工作台" width="100%" />
</picture>

**简体中文** · [English](README.en.md)

[![Live Site](https://img.shields.io/badge/Live_Site-bireo.github.io%2FShipForge-2563eb?style=flat-square)](https://bireo.github.io/ShipForge/)
[![Latest Release](https://img.shields.io/github/v/release/Bireo/ShipForge?style=flat-square&color=0ea5e9&label=Release)](https://github.com/Bireo/ShipForge/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Bireo/ShipForge/total?style=flat-square&color=0f766e&label=Downloads)](https://github.com/Bireo/ShipForge/releases)
[![Pages](https://img.shields.io/github/actions/workflow/status/Bireo/ShipForge/pages.yml?style=flat-square&label=Pages)](https://github.com/Bireo/ShipForge/actions/workflows/pages.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-334155?style=flat-square)](LICENSE)
[![Windows 10/11 x64](https://img.shields.io/badge/Windows-10%2F11_x64-0284c7?style=flat-square)](#下载与安装)

[界面预览](#界面预览) · [下载与安装](#下载与安装) · [为什么是轻筑](#为什么是轻筑) · [核心功能](#核心功能) · [发布流水线架构](#发布流水线架构) · [实测数据与本地构建](#实测数据与本地构建)

<br />

<a href="https://bireo.github.io/ShipForge/">
  <img src="docs/assets/social-preview.png" alt="ShipForge 工作台主界面与核心流程总览" width="100%" />
</a>

</div>

---

**ShipForge（轻筑）** 是基于 Tauri v2 与原生 Rust 构建的 Windows 本地构建、分包与多平台发布桌面工作台。零前端打包器、零外部上传 CLI 依赖，安装包实测 `3.40 MB`，覆盖从项目识别、环境自检、敏感文件拦截、多文件版本同步到多仓直连发布的完整本地发版链路。

## 界面预览

交互式演示与高清大图浏览见 [官网](https://bireo.github.io/ShipForge/)。以下为工作台实际运行截图：

| 发版总览与免重编独立部署 | 多框架模板与三层项目级前置自检 |
|---|---|
| ![发版总览与免重编独立部署](docs/assets/screenshots/01-overview-pipeline.png) | ![多框架模板与前置环境自检](docs/assets/screenshots/02-compile-prereq.png) |

<details>
<summary>展开更多界面截图（体积分析与敏感拦截 / 多仓发布 / 双栏日志同步 / 内置自动更新）</summary>

<br />

| 目录体积分析、敏感拦截与分卷工坊 | 多平台直连发布（GitHub / Gitee / GitLab / Gitea） |
|---|---|
| ![体积分析与敏感文件拦截](docs/assets/screenshots/03-package-split.png) | ![多平台仓库直连管理](docs/assets/screenshots/04-release-repos.png) |

| 双栏变更日志与多文件版本原子同步 | 偏好设置与三通道官方在线自动更新 |
|---|---|
| ![双栏变更日志与版本同步](docs/assets/screenshots/05-version-changelog.png) | ![偏好设置与官方在线更新](docs/assets/screenshots/06-updater-prefs.png) |

</details>

## 下载与安装

支持 **Windows 10 / 11 (x64)**，当前版本见 [CHANGELOG.md](CHANGELOG.md) 与 [GitHub Releases](https://github.com/Bireo/ShipForge/releases/latest)。

| 形态 | 文件名 | 实测大小 | 说明 |
|---|---|---|---|
| 安装版 (NSIS) | `ShipForge_*_x64-setup.exe` | ~3.4 MB | 自动创建桌面与开始菜单入口，后续更新支持静默就地升级（`/S /UPDATE`） |
| 便携版 (ZIP) | `ShipForge_*_x64-portable.zip` | ~4.7 MB | 解压即运行 `shipforge.exe`，纯 Rust 原子备份替换，更新异常自动回滚 |
| 校验与清单 | `SHA256SUMS.txt` · `latest.json` | < 4 KB | 每次发布随附 SHA-256 校验表与更新清单，用于离线核验与在线更新 |

- **内置三通道自动更新**：打开「偏好设置 → 版本与更新」可按 `latest.json` 主源 → 302 标签直链 → GitHub API / 零限流 Atom 预发布源三级回退检测新版，通过独立宿主 `shipforge-updater.exe` 完成 SHA-256 与 PE/ZIP 文件头双校验后自动升级。
- **数据目录迁移**：项目配置、托管工具链与更新缓存默认位于本机数据目录（`%APPDATA%\ShipForge`），可在「偏好设置 → 存储与扫描」中带 SHA-256 校验一键迁移至其他盘符。

## 为什么是轻筑

| 痛点维度 | 临时脚本 + 手工发版 | ShipForge（轻筑） |
|---|---|---|
| 框架与环境适配 | 每个仓库重复维护构建脚本，缺工具链编到一半才报错 | 自动识别 `8` 语言 × `8` 打包外壳，按当前项目执行三层前置自检并展示补全清单 |
| 产物安全与平台限制 | 易误把 `.env`、私钥、证书或 `.git` 打进公开包；超平台单文件上限需手动切卷 | 打包前默认拦截敏感文件与 `.git`，提供目录体积排行与 95 MB 自动分卷及 `SHA256SUMS.txt` |
| 版本对齐与失败恢复 | 手动改多个配置易漏改或错版；流水线中途失败留下脏提交与错乱版本号 | 原子同步多文件版本号与变更日志；流水线取消或失败自动回滚未验证改动，同时保留已验收成品 |
| 多平台发布与凭据安全 | 明文 Token 散落在环境变量或脚本中；跨平台上传大文件断连需全部重传 | Windows DPAPI 系统加密令牌库（零明文落盘）；WinHTTP 64 KB 流式直连 4 平台，Draft 暂存原子公开，支持断连免重传与发布后回读核验 |

## 核心功能

- **发版总览与免重编部署**：单页汇总版本对齐状态、框架预设、绑定仓库与工作区变动。若外部 CLI 已产出当前版本成品，自动识别并弹出「免重编部署与推送」卡片直接补传；统一渠道裁决确保预发布后缀强制走测试通道，正式版本误选测试通道触发显式确认。
- **8 × 8 多框架识别与三层前置自检**：识别 Rust、Node/TS、Python、Go、C#/.NET、Dart/Flutter、C/C++ (CMake)、Java (Maven/Gradle) 与 Tauri、Electron、Wails、PyInstaller、NSIS、Inno Setup 等打包外壳。前置自检仅核对当前项目所需编译器、依赖与仓库状态，确认后执行补全。
- **目录体积分析、敏感拦截与分卷工坊**：扫描产物目录体积分布与大文件排行，跳过 `target/` 与 `node_modules/`；默认拦截 `.env`、私钥、证书与 `.git`；支持复用多套打包预设、按 95 MB 等平台上限自动分卷并生成校验清单。
- **多平台 WinHTTP 流式直连与 DPAPI 凭据库**：直连 GitHub、Gitee、GitLab、Gitea，令牌经 Windows DPAPI（`CryptProtectData`）加密保存。新建公开 GitHub Release 时先以 Draft 暂存，待二进制、`SHA256SUMS.txt` 与 `latest.json` 全部校验落盘后再原子公开，并支持在线编辑说明、联动更新 `latest.json`、撤回与删除单个资产。
- **多文件原子版本同步与双栏变更日志**：原子同步 `tauri.conf.json`、`Cargo.toml`、`package.json`、`pyproject.toml`、`*.csproj`、`pubspec.yaml` 及自定义正则目标；按版本号隔离草稿，自动聚合自上次正式发布以来的真实改动，避免空壳占位污染变更记录。
- **三通道在线自动更新与安全护栏**：锁定 `Bireo/ShipForge` 官方源，拦截 HTTPS 降级、非官方重定向、Zip Slip、ZIP 炸弹与 UNC 路径；存在运行中构建/发布任务时拒绝中断安装。

## 发布流水线架构

```mermaid
flowchart LR
    A["项目导入 & 8×8 框架识别"] --> B["三层项目级前置自检"]
    B --> C["体积分析 & 敏感文件拦截"]
    C --> D["多文件原子版本同步 & 构建分包"]
    D --> E["WinHTTP + DPAPI 多平台发布"]
    E --> F["Draft 暂存 -> 回读核验 -> 原子公开"]
    D -. "失败 / 取消" .-> R["事务自动回滚未验证改动\n(保留已验收成品)"]
    E -. "网络异常" .-> R2["断连免重传恢复 / 失败拦截"]
```

## 实测数据与本地构建

<details>
<summary>实测指标与支持矩阵</summary>

| 指标项 | 实测结果 | 说明 |
|---|---|---|
| 当前源码版本 | `v1.5.2` | 完整变更记录见 [CHANGELOG.md](CHANGELOG.md) |
| 产物大小（v1.4.0 实测基线） | 主程序 `11.32 MB` · 安装包 `3.40 MB` · 便携包 `4.71 MB` | Tauri v2 + 原生 Rust，复用系统 WebView2 与 WinHTTP |
| 自动化测试门禁 | `112+` 项 Rust 单测 + `24/24` 前端契约自测 + 官网契约自测，Release `0` 警告 | 并发测试门禁约 `21.4 s`（v1.4.0 实测基线） |
| 发布构建耗时（v1.4.0 实测基线） | 增量编译 `~10–40 s` · 全量含 NSIS + ZIP 打包 `~1m12s` | `rust-lld` + 并行 codegen-units + 多核 SHA-256 |
| 多项目隔离 | 按 `projectId` 隔离任务、日志、进度、版本桶、工作区与项目级 RAII 独占锁 | 内置非 Git 文件指纹扫描与外部构建锁监控 |
| 语言与外壳矩阵 | `8` 主流语言 × `8` 打包外壳 | Rust / Node / Python / Go / .NET / Flutter / C++ / Java |

</details>

<details>
<summary>技术栈、本地构建与发包测试命令</summary>

#### 技术构成

- **主程序与原生模块**：Tauri v2 + Rust（`src/src-tauri/src/`：`detector.rs` 框架探测、`preflight.rs` 前置自检、`analyzer.rs` 体积分析、`packager.rs` 分包与敏感拦截、`version.rs` 版本同步、`transaction.rs` 事务回滚、`credentials.rs` DPAPI 令牌库、`repo_client.rs` WinHTTP 多仓流式发布、`updater.rs` / `updater_host.rs` 自动更新引擎）
- **前端界面**：原生 HTML / CSS / ES Modules（`src/web/`），零前端构建器与 `node_modules`
- **第三方组件**：详见 [THIRD_PARTY.md](THIRD_PARTY.md)

#### 本地开发、测试与发包命令

环境要求：Windows x64、Rust 1.80+、Node.js 20+、PowerShell 7 (`pwsh`)、NSIS 3.x。

```powershell
git clone https://github.com/Bireo/ShipForge.git
cd ShipForge

# 1. 运行全量测试门禁（JS 语法检查 + 24/24 前端自测 + 官网契约自测 + Rust 单测）
pwsh -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -TestsOnly

# 2. 递增版本并构建 NSIS 安装包、便携 ZIP、SHA256SUMS.txt 与 latest.json
pwsh -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -Bump patch

# 3. 原子推送到 GitHub Releases（需先 gh auth login）
pwsh -NoProfile -ExecutionPolicy Bypass -File .\tools\publish-release.ps1 -UploadGitHub

# 4. 启动本地 127.0.0.1 回环测试更新源
pwsh -NoProfile -ExecutionPolicy Bypass -File .\tools\publish-release.ps1 -ServeLocal -Port 18765
```

完整发包与更新验收步骤见 [发包与在线更新指南](docs/发包与在线更新指南.md)。

</details>

<details>
<summary>赞赏支持</summary>

<br />

ShipForge 免费开源且无广告。如果它帮你省下了打包和发版时间，可以请作者喝杯咖啡或在右上角点个 Star。

<div align="center">
  <table>
    <tr>
      <td align="center" width="240">
        <img src="website/assets/sponsor/wechat.jpg" width="190" alt="微信赞赏码" /><br />
        <sub>微信支付</sub>
      </td>
      <td align="center" width="240">
        <img src="website/assets/sponsor/alipay.jpg" width="190" alt="支付宝赞赏码" /><br />
        <sub>支付宝</sub>
      </td>
    </tr>
  </table>
</div>

</details>

---

基于 [MIT License](LICENSE) 开源 · [变更日志](CHANGELOG.md) · [贡献指南](CONTRIBUTING.md) · [安全策略](SECURITY.md) · [行为准则](CODE_OF_CONDUCT.md)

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
