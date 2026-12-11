# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Purpose

Centralized GitHub Actions reusable workflows for all Firecrown WordPress VIP site repositories. Site repos call these workflows via `uses:` — logic lives here, not in site repos, so a single change here propagates everywhere.

## Workflows

| File | Trigger | Purpose |
|---|---|---|
| `vip-sync.yml` | `workflow_call` | Build a site (no secrets), then force-push it to `wpcomvip/<repo>` with the SSH deploy key (separate job) |
| `vip-reverse-sync.yml` | `workflow_call` | Detect VIP hotfixes and open a reverse-sync PR back |
| `phpcs.yml` | `workflow_call` | PHP_CodeSniffer with `WordPress-VIP-Go` ruleset |
| `security-scan.yml` | `workflow_call` | PHP vuln scan, npm audit, TruffleHog secret scan |
| `ai-issue-agent.yml` | `workflow_call` | Claude Code CLI AI issue agent |

## Key Design Points

**VIP sync pattern**: `vip-sync.yml` runs two jobs. `build` has no secrets and a read-only token: it runs Composer (where a `composer.lock` exists) and npm (where a `package-lock.json` and a `build` script exist) and uploads only the `vendor/`, `build/` and `dist/` trees. `sync` holds `VIP_DEPLOY_TOKEN`: it checks the upload, commits it as the wrapper commit `ci: build deploy artifacts (vendor, build)`, and force-pushes to the `wpcomvip` mirror branch (`stage`, `production` or `sandbox`). VIP then deploys that branch's environment. Nothing from the site's branch runs in the job that holds the key: keep it that way (no hooks, no submodules, no build steps in `sync`).

**Divergence guard** (`vip-sync.yml`): when `check_vip_divergence` is true (the default), the sync refuses to push if the mirror branch has commits the source branch doesn't (VIP-side hotfixes) and posts "sync blocked". Hotfixes flow back through `vip-reverse-sync.yml`. Sandbox callers set it false, because rebuilds rewrite sandbox.

**Expression values**: inputs, commit text, step outputs and secrets reach `run:` scripts only through `env:`, never as `${{ }}` inside `run:`. Refer to branches by full ref (`refs/remotes/vip/<branch>`, `refs/heads/<branch>`).

**Feature flags**: All jobs have an `if: vars.ENABLE_* != 'false'` guard. Flags are set as repository variables on each caller repo. Variables not set default to `'true'` (enabled), except `ENABLE_VIP_SYNC_SANDBOX`, which must be set to `'true'` to turn a site's sandbox deploys on. `ENABLE_DEPENDENCY_AUDIT` and `ENABLE_SECRET_SCAN` are set to `'false'` at scaffold time.

**`repository_owner` guard**: Caller workflows in site repos include `if: github.repository_owner == 'Firecrown-Media'` on every job. This prevents the workflows from firing on the `wpcomvip` side when VIP sync copies `.github/workflows/` into the VIP repo.

## Editing Workflows

Changes to any workflow here automatically apply to all site repos on their next run — no per-repo updates needed. All 26 VIP sites call `vip-sync.yml@main`, so a mistake reaches every deploy at once. Test a change before merging by pinning a throwaway caller on anglersjournal (no editor) to your branch and deploying to its sandbox environment; the README's `vip-sync.yml` section has the steps. This repo is public: keep security details out of commit messages, PR descriptions and comments.

The `README.md` in this repo is the canonical reference for inputs, secrets, and feature flags. Keep it in sync when adding inputs or changing behaviour.
