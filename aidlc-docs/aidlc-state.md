# AIDLC State

## Project Info
- **Project**: my-tech-blog
- **Type**: Brownfield (existing codebase)
- **Created**: 2026-03-13
- **Current Workflow**: Repository Diagnostics Remediation (2026-11-16, PR review)

## Current Phase
- **Phase**: CONSTRUCTION
- **Stage**: All six diagnostics healthy on remediation branch; review PRs pending

## Workspace State
- **Existing Code**: Yes
- **Programming Languages**: TypeScript, Astro, SCSS, CSS
- **Build System**: npm (Astro + Vite)
- **Project Structure**: Monolith (SSR Tech Blog)
- **Workspace Root**: C:\Git\my-tech-blog
- **Deployment**: Vercel (SSR mode)
- **CMS**: Git-managed Markdown articles; microCMS for profile and projects
- **Backend**: Firebase Firestore (reactions, views, bookmarks)
- **Styling**: Tailwind CSS + SCSS
- **Testing**: Vitest (unit) + Playwright (E2E)

## Extension Configuration
<!-- Extensions enabled/disabled status will be recorded here -->

| Extension | Enabled | Decided At |
|---|---|---|
| Security Baseline | Yes | Requirements Analysis |

## Previous Workflow (2026-11-09, Article Publication)
- **Goal**: Publish the approved design retrospective with four comparison screenshots and the corrected inline link color through a PR.
- **Article**: `src/content/blog/blog-redesign-20261109.md`.
- **Writing guidance**: `aidlc-docs/construction/authoring-environment/writing-style.md`.
- **Validation**: Validate all article metadata and local images, then build the production site before submitting the PR.

## Previous Workflow (2026-11-09, Merged as PR #35)
- **Name**: Sitewide Editorial Design
- **Goal**: Extend the approved home and article typography, spacing, colors, and restrained surfaces to every visible page while retaining navigation and forms.
- **Plan**: `aidlc-docs/construction/plans/sitewide-editorial-design.md`.
- **Preview**: Deploy the existing protected Vercel preview branch after local verification. Production remains unchanged.
- **Portfolio follow-up**: The user requested that the unmaintained portfolio page be unpublished. Remove its route, navigation links, and sitemap entry; keep the historical blog article as editorial content.
- **Previous workflow**: Markdown Authoring / CMS Cutover remains documented below.

## Previous Workflow (2026-11-09, Merged)
- **Name**: Portfolio Withdrawal
- **Plan**: `aidlc-docs/construction/plans/portfolio-withdrawal.md`.
- **Result**: Merged as PR #34; portfolio route and navigation removed.

## Previous Workflow (2026-11-08, Locally Verified)
- **Name**: Markdown Authoring / CMS Cutover
- **Goal**: Write plain Markdown on PC in this repository and preview locally; smartphone authoring is out of scope.
- **Current Gate**: Review the local implementation before committing or deploying. No production deployment has been performed.
- **Active Plan**: `aidlc-docs/construction/plans/markdown-publishing-plan.md` supersedes the earlier MDX-only Unit 1 scope.
- **Draft Privacy**: Local drafts are Git-ignored, excluded from Vercel uploads and production collections, and previewed only in development. Committed content in this public repository is public regardless of the draft flag.
- **Migration**: Five publicly served articles imported; IDs, timestamps, text, links, and image references verified against the public site.
- **Verification**: 67 unit tests and 5 Chrome browser scenarios passed; production build, lint and TypeScript checks passed. Article body images were verified loading with the old CMS image host blocked. Existing dependency advisories remain outside this cutover scope.
- **Article Assets**: 16 local files (5 covers, 11 body images) under `public/images/articles/`. Article pages use Astro render()/Content to resolve image references.
- **Link Previews**: Standalone Spotify links use official embeds; standalone external HTTPS links use build-time metadata cards with a safe fallback. Inline links remain unchanged.
- **CMS Development Setup**: Development-only CMS settings restored to Git-ignored `.env.development.local`; profile and portfolio return200. Values are not stored in workflow artifacts.
- **Question File Language**: Japanese for this workflow and future AI-DLC question files.
- **Request Type**: Enhancement / possible migration
- **Initial Scope Estimate**: System-wide content management and publishing workflow
- **Initial Complexity Estimate**: Complex

## Previous Workflow (2026-03-13, Complete)
- All INCEPTION + CONSTRUCTION phases completed
- Code Generation: Unit 1-6 全完了
- Build and Test: Compilation OK, 26/26 tests pass

## Stage Progress (Current Workflow: Authoring Environment / CMS Strategy)

### INCEPTION PHASE

- [x] Workspace Detection
- [x] Reverse Engineering (SKIP - existing artifacts loaded)
- [x] Requirements Analysis
- [x] User Stories
- [x] Workflow Planning
- [x] Application Design
- [x] Units Generation

### CONSTRUCTION PHASE

- [x] Functional Design (Unit 1 approved)
- [x] NFR Requirements (Unit 1 approved)
- [x] NFR Design (Unit 1 approved)
- [x] Infrastructure Design (SKIP - existing GitHub / Vercel infrastructure is reused)
- [x] Code Generation (Markdown cutover scope, 2026-11-08)
- [x] Build and Test (67 tests, 5 browser scenarios and local HTTP verification, 2026-11-08)

### OPERATIONS PHASE

- [ ] Operations (placeholder)


## Current Workflow (2026-11-16, Repository Diagnostics Remediation)
- **User authorization**: Implement minimal fixes, test and open review PRs; never directly push to main or merge.
- **Baseline diagnostic**: Run 42564755361, main SHA 2b35ebf90d6d94c67ed3120f7e75abc5882404fa, degraded (format and dependency audit).
- **Rendering repair**: PR #37; 77 tests, lint, build and rendered JSON-LD verified.
- **Dependency repair**: Branch codex/security-dependencies-20261116; run 43806832219 verified a clean npm ci, zero audit findings, 77 tests, lint, build, JSON-LD and six Chromium page/viewport cases with working HMR.
- **Runtime**: Node >=24.12.0 within 24.x (.nvmrc: 24.12.0); supersedes the earlier Node22-only requirement after Firebase engine verification (2026-12-28).
- **Remaining work**: Review PR #37, PR #38 and the formatting-only PR in order. Do not treat main as repaired until these PRs are merged and main diagnostics confirm it.
- **Infrastructure limit**: Cloud executor capability lookup failed; repository changes were verified in isolated read-only GitHub Actions jobs. Reusable Cloud settings were not changed.

- **Review order**: PR #37, PR #38, then the formatting-only branch codex/format-diagnostics-baseline-20261116.
- **Formatting scope**: 70 mechanical source-file changes; package files and article bodies are unchanged relative to PR #38.

- **Combined verification**: Run 43807869408, application SHA cbac13d53ffa3781d9bc45077c99b83aeb42f48c; healthy at 2026-11-16T05:05:24.811Z; 6/6 checks, 77 tests, 0 audit findings and 6 Chromium route/viewport cases including React interaction passed.
- **Original artifact inspected**: Artifact 13650912486 from run 42564755361; ZIP digest matched and the JSON confirmed the known format/dependency failures.
- **Main is awaiting human review**: No automatic merge, direct push or manual diagnostic dispatch was performed.
