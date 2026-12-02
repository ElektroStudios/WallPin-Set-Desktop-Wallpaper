---
name: wallpin
description: Maintain WallPin, the VB.NET .NET Framework 4.8 Windows wallpaper-setting WinExe. Use for all repository work including CLI validation, style mapping, desktop wallpaper COM and Win32 interop, long paths, Explorer shell integration, MSTest, CI and release maintenance.
---

# WallPin maintenance protocol

## Required reading

Read `references/coding-standards.md` in full, followed by `references/repository-and-standards.md`, `references/safe-system-boundaries.md` and `references/cli-and-style-contract.md` before any work. Read the relevant remaining references in full; read the regression history before implementing or reviewing fixes.

- `references/wallpaper-application-and-interop.md`: registry, shadow copies, COM ownership, native ABI and fallback.
- `references/shell-integration.md`: bilingual menu definitions, quoting, scripts, Explorer behavior and packaging.
- `references/headless-and-process-tests.md`: actual WinExe, child environment, UTF-8, subprocess lifetimes and error contracts.
- `references/testing-and-verification.md`: MSTest, independent test oracles, coverage, verification commands and test safety.
- `references/lessons-and-regressions.md`: verified historical corrections, excluded context and open audit candidates.
- `references/delivery-and-release.md`: version synchronization, CI, packaging and changed-file delivery.

## Workflow

1. Inspect the current tree, relevant callers, tests, scripts, project files and history. Treat the reference snapshot as evidence, not a replacement for checking current source. Explicit current user instructions and more specific contracts override general defaults.
2. Define the affected behavior and side effects. Preserve silent successful execution, normal MessageBox errors, exact style mapping, default semantics, fallback and native ABI. Headless error reporting does not disable side effects.
3. Fix the root cause within scope. Avoid redundant wrappers, unrelated UI redesigns, new dependencies or broad public API changes. Preserve technical comments and the actual encoding of each file. Do not treat known defects as compatibility requirements.
4. Add meaningful regression tests with independent expected values, actual production comparers and native SDK evidence. Use safe fixtures, simulated side-effect boundaries and only validation-failing subprocesses in ordinary tests; no real desktop or registry modifications.
5. Follow the actual Windows build/test workflow only when permitted and available. Inspect test discovery and TRX results. Respect static-only requests and report failed, skipped, inconclusive, blocked and unverified checks accurately. A portable harness does not certify net48 Windows behavior.
6. Deliver only requested changes with exact relative paths, identify deletions explicitly and keep technical copies identical. No version bump for instructions alone. Never perform unauthorized Git writes or releases.
