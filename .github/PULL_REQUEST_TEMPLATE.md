## Summary

<!-- Concisely describe what changed and why. Link related issues: Closes #123 -->

## Scope

- [ ] Rust backend (`src/src-tauri/src/`)
- [ ] Desktop UI (`src/web/`)
- [ ] Website (`website/`)
- [ ] Build / release scripts (`build.ps1`, `tools/`)
- [ ] Documentation (`README.md`, `README.en.md`, `docs/`)

## Verification

- [ ] `pwsh -NoProfile -ExecutionPolicy Bypass -File .\build.ps1 -TestsOnly` passed locally
- [ ] `node .\src\web\js\api.selftest.mjs` passed (24/24)
- [ ] `node .\src\web\js\website.selftest.mjs` passed
- [ ] Release Rust build produces `0` warnings (if Rust code was modified)
- [ ] Security invariants preserved (no plaintext tokens, secret guard / SHA-256 / path checks intact)

## Notes for Reviewers

<!-- Optional: screenshots for UI changes, migration notes, or edge cases tested -->
