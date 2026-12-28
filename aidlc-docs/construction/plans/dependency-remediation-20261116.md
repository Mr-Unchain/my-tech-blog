# Dependency remediation (2026-11-16)

## Scope and authorization
The user authorized remediation, tests and review PRs. This patch builds on PR #37; main and production are never changed directly.

## Findings
Latest-main baseline: 56 npm audit findings (7 critical, 33 high, 12 moderate, 4 low).
An unscoped audit-fix candidate increased findings to 66 and was rejected.
Candidate run 43805364881 instead passed 75 tests, lint and production build with zero audit findings.

## Changes
- Upgrade Astro to 7.4.12, its React/Markdown/Vercel integrations, Vite 8.3.8, Firebase 13.3.0, Sharp 0.35.5, and Vitest/coverage 5.1.0.
- Keep Tailwind 3 and existing styling configuration. Replace its retired Astro integration with an explicit import of the existing global.css; declare autoprefixer directly.
- Remove the unused repository-local Vercel CLI dependency (no source/script references).
- Require Node 22.23.4 or newer within 22.x; record 22.23.4 in .nvmrc.
- Configure Vite's Oxc JSX automatic runtime for TSX tests.
- Pin transitive security fixes where upstream packages still pin vulnerable versions.

## Overrides and compatibility
| Package | Fixed version | Reason |
|---|---|---|
| @grpc/grpc-js | 1.13.6 | Patched certificate validation within the same major API |
| path-to-regexp | 6.3.0 | Patched backtracking within the same major API |
| zod | 4.6.7 | Patched constrained-collection validation within the same major API |
| postcss-selector-parser@6.0.10 | 6.1.6 | Patched selector parsing; preserve existing major-7 consumers |
| minimatch@9 | 11.0.8 | No patched major-9 release; development lint tooling uses the compatible named API, verified by full lint/tests |

Revisit overrides when upstream constraints are fixed; do not apply npm audit fix --force or accept suggested downgrades.

## Verification plan
- [x] Inspect official npm engine/peer metadata and existing imports.
- [x] Test the dependency candidate and achieve zero audit findings.
- [x] Verify committed lockfile with fresh npm ci, strict npm audit, 77 unit tests, lint and production build.
- [x] Verify rendered JSON-LD with PR #37 included.
- [x] Verify Chromium rendering, Tailwind utilities and PC/mobile widths.
- [x] Remove temporary branch-only CI and open the dependency PR against PR #37's branch.

## Security and limits
SECURITY-06/10/13: read-only pinned-action verifier, official npm registry, committed lockfile and explicit patch constraints.
Other infrastructure/authentication rules are N/A: no new endpoint, permission, credential, or production deployment configuration.
Existing global formatting drift is separate and must not be hidden or reported as healthy.

## Final verification
Application commit bea346d2455feb91ce1063e4138034da8ae59e7e, run 43806832219: fresh npm ci, npm audit 0 findings, 77 tests, lint, build, changed-file formatting, three rendered JSON-LD routes and six Chromium viewport/route combinations passed. Removed the old localhost:3000 HMR override; the browser check verifies each actual HMR connection. Temporary workflow deletion and final records do not change verified application source.


## Advisory refresh — 2026-12-14
Latest completed main run 47765873200 (SHA 4f90c775e45f3db0112967baad9482143b10d33c, 2026-12-07) remains degraded: format and dependency audit fail. Artifact 16036571355 ZIP digest verified; JSON matches logs (57 findings, critical 8). Same source as run 46368207828 (56/critical 7); new critical cross-spawn advisory, not a source regression. Fresh 2026-12-14 scans found main 62 and this PR's previous lockfile 18 findings (critical 2). Patch cross-spawn 7.1.2, websocket-driver 0.8.3 / extensions 0.3.0; override css-what 8.1.0, tar 8.0.2 and minimatch@9 11.0.10 (other minimatch resolves 11.0.13). No root framework upgrade, audit --force, or downgrade. css-what/tar require major overrides because constrained upstream versions remain vulnerable; Node 22.23.4 satisfies engines. Candidate run 49196712841 passed audit 0, 77 tests, lint and production build. Fresh committed-lockfile verification on Linux/Windows follows. Review order remains #37 → #38 → #39; main unchanged.


Committed-lockfile verification: application SHA 2fb3a973953ce164bdcd0e1117a0b9fd0db98382, run [49196950873](https://github.com/Mr-Unchain/my-tech-blog/actions/runs/49196950873). Linux Ubuntu 24.04 and Windows 2022 both passed fresh npm ci, strict npm audit (0), all 77 tests, lint and production build on Node 22.23.4. Temporary branch-only verifier removed; cleanup changes only records and CI. Main remains unmodified and review is pending.


## Advisory and runtime refresh — 2026-12-28
Main run 50727789449 (2026-12-21 13:24–13:25 JST), SHA 4f90c775e45f3db0112967baad9482143b10d33c, degraded: format/audit fail, other four checks and 75 tests pass; audit63 (critical9/high32/moderate18/low4), versus previous run49290351797 audit62. Artifact17407485987 digest86c1cac1eeb9edf40ec7b7b138b4f80d9deb19e3c30d0ac12987489deaf6a6f8 verified and JSON equals logs. New critical package is old Vite, GHSA-p4f5-76q4-ffq7; existing Vite8.3.8 in this PR is already outside affected ranges. No main source regression. Read-only investigation run52206751250 found current main73 versus this PR17 (high16/moderate1/critical0); these fresh scans are separate from archived63.

Patch current PR's newly disclosed domutils (GHSA-42h4-gpjh-8xhf and related) and parse5 (GHSA-wp8c-jm64-5g84) via exact overrides domutils4.1.2 / parse5 8.1.1; upstream constraints lack patched compatible releases. Compatible npm audit fix updates semver7.8.6 and6.3.2. No --force or root-framework downgrade. Official registry metadata checked; candidate run52207215877 passed strict audit0, 77 tests, lint/build. These major transitive overrides require full committed-source verification.

Also confirmed existing Firebase13.3.0's locked @firebase modules require Node>=24.12.0; prior Node22-only declaration was incompatible. Align package engines >=24.12.0 <25, .nvmrc24.12.0 and scheduled diagnostic Node24.12.0. Cron, read permissions and artifact retention unchanged. Linux/Windows fresh npm ci --engine-strict verification follows. Production runtime/deployment settings require reviewer attention; no production configuration change or main merge was performed.


Committed-source verification: application SHA b1cd23a2f6605bff9bb2ac81864ac7439cc3f186, run [52207449696](https://github.com/Mr-Unchain/my-tech-blog/actions/runs/52207449696). Ubuntu24.04 and Windows2022 both pass fresh npm ci --engine-strict, strict npm audit0, 77 tests, lint/build on Node24.12.0. No engine warning accepted as verification. Temporary verifier removed; final cleanup modifies only records and CI. SECURITY-06/10/13: pinned actions, least-privilege read-only verification, official registry, lockfile integrity and artifact digest confirmed. Other endpoint/identity/infrastructure rules are N/A to these changes. Production deployment/runtime settings require review for Node24; main unchanged.
