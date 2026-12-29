# Security Policy

## Supported Versions

Security fixes are applied to the latest minor release on `main`:

| Version | Supported |
|---|---|
| `1.5.x` | Yes |
| `< 1.5.0` | No (please upgrade via built-in updater or latest release) |

## Security Architecture

ShipForge handles release credentials, local build pipelines, archive creation, and self-updates. The following guardrails are enforced in code and covered by automated tests:

- **Windows DPAPI Credential Vault (`src/src-tauri/src/credentials.rs`)**: Access tokens for GitHub, Gitee, GitLab, and Gitea are encrypted per Windows user logon session via `CryptProtectData` (`CRYPTPROTECT_UI_FORBIDDEN`) and stored with a versioned binary header (`SFVLT001`). Plaintext tokens are never written to disk, config JSON, or terminal logs.
- **Packaging Secret Leak Guard (`src/src-tauri/src/packager.rs`)**: Packaging blocks `.env` files, private keys, certificates, and `.git` directories by default before writing public archives.
- **Built-In Auto-Updater Verification (`src/src-tauri/src/updater.rs`, `updater_host.rs`)**:
  - Pins official update feeds strictly to `Bireo/ShipForge` on GitHub and rejects HTTPS downgrades and off-host redirects.
  - Enforces hard payload size caps (`2 MiB` manifest, `512 MiB` package, `256 MiB` extracted portable limit, `2000` max archive entries) to mitigate ZIP bombs and memory exhaustion.
  - Verifies SHA-256 digests and PE/ZIP file headers prior to installation, guards against Zip Slip path traversal, and rolls back automatically if a portable swap fails.
  - Refuses to start an update installation while a build or release job is actively running.
- **Workspace & Path Validation (`src/src-tauri/src/main.rs`, `guardrails.rs`)**: Project configs reject UNC paths (preventing accidental SMB/NTLM credential leakage), path traversal outside project roots, and invalid repository slugs.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for suspected security vulnerabilities.

Instead, report vulnerabilities privately through **GitHub Security Advisories**:

1. Navigate to `https://github.com/Bireo/ShipForge/security/advisories/new`.
2. Provide:
   - Affected ShipForge version and Windows build (`winver`).
   - Affected component (e.g., DPAPI vault, packager secret guard, WinHTTP release client, auto-updater, IPC command).
   - Minimal reproduction steps or proof-of-concept.
   - Impact assessment and any suggested remediation.

### Response Timeline

- **Initial acknowledgement**: within 3 business days.
- **Triage & fix plan**: within 7 business days after reproduction is confirmed.
- **Coordinated disclosure**: once a patched release and updated `SHA256SUMS.txt` / `latest.json` are published, credit will be given in the advisory and `CHANGELOG.md` if desired.
