# codeowners-repro

Harmless test harness for supply-chain security research. Reproduces the *stale-approval reuse* behavior of a
`multimediallc/codeowners-plus` merge gate (the pattern used by `cloudflare/workers-sdk`).

- The "payload" commits are dummy text markers. **No secrets, no network egress, no executable payload.**
- Everything runs in this throwaway repo only. Nothing here targets any third-party repository or CI.
- Companion research write-up lives in the private scg workspace.

## Config being reproduced

| File | Role |
|---|---|
| `.github/CODEOWNERS` | native GitHub code owner (`* @spectre-node`) — this is the merge gate under branch protection |
| `.codeowners` | codeowners-plus ownership rules (read from the base ref) |
| `codeowners.toml` | codeowners-plus config (`disable_smart_dismissal = true`, `enforcement.approval = false`) |
| `.github/workflows/codeowners.yml` | the gate workflow (codeowners-plus + "Sync Approver Review") |
