# Formatting remediation (2026-11-16)

## Scope
Build on PR #37 (JSON-LD) and PR #38 (dependency remediation). Normalize the existing 70 source files reported by the unchanged Prettier configuration. No dependency, article body, feature, API, permission or production workflow changes belong in this patch.

## Steps
- [x] Reproduce existing style drift after resolving parser errors.
- [x] Apply npm run format until output is stable, without changing formatter configuration or ignore rules.
- [x] Verify candidate run 43806859783: zero npm audit findings, 77 tests, lint, build, complete formatting and six Chromium route/viewport cases.
- [x] Commit only formatted source and workflow records.
- [x] Run the exact repository diagnostic script on committed source and assert healthy.
- [x] Read the original diagnostic artifact and verify its archive digest for comparison.
- [x] Verify JSON-LD, HMR, Tailwind, responsive widths and interactive React theme toggling.
- [x] Remove temporary verifier and submit a formatting-only review PR against the dependency branch.

## Security
This is mechanical formatting of existing source. The temporary verifier is repository-scoped and read-only (contents/actions), with pinned actions and committed lockfile. No production permissions or diagnostics checks are weakened.

## Final evidence
Run 43807869408 verified application commit cbac13d53ffa3781d9bc45077c99b83aeb42f48c. The unchanged repository diagnostic script returned healthy at 2026-11-16T05:05:24.811Z; all six checks passed, including 77 tests and zero npm audit findings. Browser verification passed on three routes at 1440/390 px, including real React theme toggles, HMR, Tailwind and JSON-LD. Original artifact 13650912486 from run 42564755361 was downloaded, its SHA-256 verified, and its degraded JSON parsed for comparison. Final cleanup changes only this record, state, audit and the temporary verifier; verified application source is unchanged.


## Advisory refresh verification — 2026-12-14
Inherited PR #38's seven patched transitive packages; preserved all 70 formatted source files. Application source 02663bb6232826550d3c2845507a27d56ff598e0, verifier-only follow-up f39e9e41863cb770b3a4b76c80a59ad7082e38fd, run [49197319557](https://github.com/Mr-Unchain/my-tech-blog/actions/runs/49197319557): Ubuntu 24.04 and Windows 2022 both healthy, six checks passed, 77 tests, npm audit 0. Initial Windows run 49197057408 passed five checks; formatting failed because checkout converted LF to CRLF. Preserving repository LF before checkout made the unchanged application source pass. This was verifier environment behavior, not a code regression; no formatter configuration or article changes were made. Temporary workflow removed. Main run 47765873200 / SHA 4f90c775e45f3db0112967baad9482143b10d33c remains degraded; PRs #37/#38/#39 await review. Archived Dec7 audit57 (critical8) versus Nov30 audit56 (critical7), fresh Dec14 main audit62; new advisory rather than source change. Artifact16036571355 digest verified, JSON read and matched logs. Cloud execution unavailable; read-only branch CI used only for new-advisory remediation.
