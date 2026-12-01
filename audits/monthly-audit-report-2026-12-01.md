# GitHub Monthly Audit Report
**Date:** December 1, 2026
**User:** hcindus
**Repositories Analyzed:** 35

---

## Executive Summary

This audit reviewed all 35 repositories under the hcindus GitHub account for uncommitted changes, large files that should be gitignored, stale branches, security vulnerabilities in dependencies, and README quality.

**Overall Health:** Needs attention. Two repositories (`AOS-Brain` and `AGI-Company`) contain committed database, build-artifact, virtualenv, and `node_modules` files totalling ~400 MB that should be removed from history and gitignored. Dependabot is disabled on 30 of 35 repositories, leaving dependency vulnerabilities undetected.

---

## 1. Security Vulnerabilities (Dependencies)

### Critical Finding: Dependabot Disabled Org-Wide

Dependabot alerts are **disabled** on 30 of 35 repositories. Code scanning is either not enabled or has "no analysis found" on nearly every repo. This means dependency vulnerabilities are going completely undetected.

**Repositories WITH Dependabot enabled (4):**
- Warzone-2100-Maps — 0 open alerts
- myl0n.r1s — 0 open alerts
- Myl0n.R0s — 0 open alerts
- hcindus — 0 open alerts

**Repositories with Dependabot DISABLED (30):** all remaining repos, including the most active production codebases (`AOS-Brain`, `AGI-Company`, `aocros`, `cream-mobile`, `depotchaos`, `Dusty`, `Cream`, `hfi`, etc.).

**Recommendation:** Enable Dependabot (and optionally code scanning) on all active repositories, prioritizing `AOS-Brain`, `AGI-Company`, `aocros`, `cream-mobile`, `depotchaos`, and `hfi`.

---

## 2. Large Files That Should Be Gitignored

### 🚨 AOS-Brain (~275 MB of committed junk)
| File | Size |
|------|------|
| `data/depot_chaos/unified.db` | 93.4 MB (SQLite database) |
| `datadepot/backups/unified_pre_tier.db` | 52.3 MB (SQLite backup) |
| `data/depot_chaos/unified_backup_20260509_053801.db` | 52.3 MB (SQLite backup) |
| `reggiestarr-rs80/app/build/intermediates/dex/debug/mergeExtDexDebug/classes.dex` | 42.0 MB (Android build artifact) |
| `temporal/darkfactory/.venv/.../temporal_sdk_bridge.abi3.so` | 35.3 MB (virtualenv) |

**Action:** Add `*.db`, `*.sqlite*`, `build/`, `.venv/`, `node_modules/` to `.gitignore`. Purge from git history (BFG / `git filter-repo`) since a plain `git rm` won't shrink the repo.

### 🚨 AGI-Company (~70 MB)
| File | Size |
|------|------|
| `operations/collections/temporal-workflow/collections-worker` | 29.4 MB (compiled binary) |
| `data/leads_generated/CA_ABC_CONSOLIDATED_2026-05-07.csv` | 12.6 MB (lead data — possible PII) |
| `shared/skills/aos-brain-interface/node_modules/typescript/lib/typescript.js` | 9.1 MB (`node_modules`) |
| `shared/skills/evm-wallet/banner4.png` | 6.9 MB (large image) |
| `subsidiaries/MILKMAN_GAMES/hardware/milkman_hero.stl` | 6.4 MB (3D model) |

**Action:** Gitignore build binaries and `node_modules`. Review whether the 12.6 MB lead CSV (and `cream-mobile`'s realtor prospect JSONs) should be in a public/private repo at all — they may contain customer PII.

### ⚠️ aocros
Multiple banner PNGs 5–7 MB (`skills/evm-wallet/banner*.png`). Minor — consider compressing or moving to CDN.

### ⚠️ cream-mobile (possible PII)
Repeated ~700 KB `sales/prospects/realtor_prospects_*.json` files (Apr–Jul 2026 snapshots). Potential PII; verify it belongs in version control.

### ⚠️ depotchaos
`enrichment_queue/queue.db` (94 KB) and dated CSVs/JSON backups committed. Gitignore `*.db`.

---

## 3. Stale Branches

Many repositories carry stale feature/backup branches that should be reviewed for deletion or merge.

**aocros (7 stale branches):**
- `AOS` (2026-03-15), `archive_20260309` (2026-03-09), `chipp-pages` (2026-08-10), `communication-update` (2026-02-21), `fresh-start` (2026-02-26), `pocket-v1.1-clean` (2026-03-02), `pocket-v1.1` (2026-03-05)

**AOS-Brain:**
- `backup-push-20260628-0004` (2026-06-28), `master` (2026-10-06 — diverged from `main`)

**tappylewis.cloud:**
- `master` (2026-03-07 — `main` is the live branch)

**performance-supply-depot:**
- `clean-push`, `communication-update`, `main-clean` (all Feb 2026); `main` itself stale since 2026-02-23

**milkman-game:**
- `master` (2026-03-30 — identical date to `main`, redundant)

### Pattern: `wfx-docs` branch
Every repository carries a `wfx-docs` branch last updated 2026-11-11. This is clearly auto-generated (likely a docs tool). Verify whether these should be retained or pruned.

**Recommendation:** Delete or merge the clearly-dead branches above; standardize on a single default branch (`main`).

---

## 4. Uncommitted Changes

Cannot be verified via API — requires a local `git status` per repository. Recommend a local clone sweep of the active repos (`AOS-Brain`, `AGI-Company`, `aocros`, `brain-constellation`, `cream-mobile`, `depotchaos`) to surface any uncommitted/unpushed work.

---

## 5. README & .gitignore Coverage

### Repositories missing a README (10)
`depotchaos`, `website-template`, `Ronstrapp`, `ReggeStar`, `psdepot-landing`, `psdepot`, `performance-supply-depot`, `Memory`, `ivory-auto`, `antoniohudnall-e-ivory-auto`

### Repositories missing a .gitignore (21)
`website-template`, `tappylewis.cloud`, `skills`, `Ronstrapp`, `ReggeStar`, `psdepot-landing`, `performancesupplydepot`, `new-scraper`, `neon-courier`, `Myl0n.R0s`, `milkman-game`, `Memory`, `ivory-auto`, `hfi`, `Dusty`, `depotcrm`, `Cream`, `AOCROS-`, `antoniohudnall-e-ivory-auto`, `amhudsupply`, `amhud-supply`

**Recommendation:** Add a minimal README and a `.gitignore` to each. For the `.gitignore`, at minimum cover `*.db`, `*.sqlite*`, `node_modules/`, `build/`, `.venv/`, `__pycache__/`, `.env`, and API keys.

---

## 6. Prioritized Action Items

| Priority | Action | Repos |
|----------|--------|-------|
| 🔴 P0 | Enable Dependabot on all active repos | AOS-Brain, AGI-Company, aocros, cream-mobile, depotchaos, hfi, Dusty, Cream |
| 🔴 P0 | Purge committed DBs/build artifacts + gitignore | AOS-Brain, AGI-Company |
| 🟠 P1 | Review lead/prospect CSVs/JSONs for PII exposure | AGI-Company, cream-mobile |
| 🟠 P1 | Delete 7 stale branches | aocros |
| 🟡 P2 | Add .gitignore to 21 repos | see §5 |
| 🟡 P2 | Add README to 10 repos | see §5 |
| 🟡 P2 | Consolidate default branch to `main` | AOS-Brain, tappylewis.cloud, milkman-game |
| ⚪ P3 | Local `git status` sweep for uncommitted changes | active repos |

---

*Report generated automatically by the Monthly GitHub Audit cron job.*
