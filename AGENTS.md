# WallPin

## Mandatory project skill

Use `wallpin` for all work on this repository: implementation, review, refactoring, tests, native interop, shell integration, documentation, build and release preparation.

Select exactly one local copy, using native discovery when available:

- OpenAI Codex and compatible agents: `.agents/skills/wallpin/SKILL.md`.
- Claude Code: `.claude/skills/wallpin/SKILL.md`.
- Other agents: use their supported discovery mechanism or the `.agents/skills/` copy.

If the preferred copy is unavailable, use the identical alternative. Never load both technical copies simultaneously. Resolve references relative to the selected SKILL.md. Report missing instructions instead of inventing compliance.

## Non-negotiable requirements

- Read the complete coding standards, repository baseline, safety boundaries, and task-relevant references. Preserve net48, MSTest and the silent WinExe contract; this is not an interactive console or WinForms main-window application.
- Preserve the exact style/registry/COM mapping, especially Tile (registry `0`/`1`, COM position `1`) and default/omitted/empty style semantics. Keep the two localized shell menus synchronized with the application and preserve CommandStateSync.
- Keep `WALLPIN_HEADLESS=1` child-process-local for automated error reporting, not a dry-run flag. Ordinary tests must never mutate actual wallpaper, registry, shell integration or system settings; do not execute the installation/restoration scripts. Validate the safety of every subprocess case before running it.
- Test real production contracts, not reconstructed copies or test-supplied comparers. Audit COM against native declarations, not merely existing reflection expectations. In particular, do not call the currently unsafe GetMonitorRECT declaration or freeze it as a valid native signature.
- Preserve unrelated work, respect static-only requests, and distinguish actual build/test results from historical reports, native behavior and static findings. Never commit, push, publish or release without explicit authorization.
- Keep technical copies byte-identical. Each NOTES.md is private local context, not a technical instruction: do not copy it to shared files, stage it or include it in public deliveries. Do not edit .gitignore for it; inspect staged paths before any authorized commit.
