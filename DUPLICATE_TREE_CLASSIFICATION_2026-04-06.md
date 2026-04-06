# Duplicate Tree Classification

Date: 2026-04-06
Workspace root: `D:\Local\GitHub\codes\Academic-Research-Skills`
Canonical package: `academic-research-skills/`

## Summary

Comparison scope:

- Outer tree: files at repository root, excluding the nested `academic-research-skills/` package
- Inner tree: matching relative paths under `academic-research-skills/`

Current snapshot:

- `108` overlapping files are content-identical
- `9` overlapping files are content-diverged
- No root-only tracked implementation files were found outside the nested package

This means the duplication problem is narrower than the directory layout suggests: most duplicated files are exact copies, while a small set of high-value entrypoints and orchestrator files have drifted.

## Diverged Files

These files currently differ between the root-level mirror and the canonical nested package:

1. [README.md](D:\Local\GitHub\codes\Academic-Research-Skills\README.md)
2. [deep-research/SKILL.md](D:\Local\GitHub\codes\Academic-Research-Skills\deep-research\SKILL.md)
3. [deep-research/agents/report_compiler_agent.md](D:\Local\GitHub\codes\Academic-Research-Skills\deep-research\agents\report_compiler_agent.md)
4. [academic-paper/SKILL.md](D:\Local\GitHub\codes\Academic-Research-Skills\academic-paper\SKILL.md)
5. [academic-paper/agents/draft_writer_agent.md](D:\Local\GitHub\codes\Academic-Research-Skills\academic-paper\agents\draft_writer_agent.md)
6. [academic-paper/agents/intake_agent.md](D:\Local\GitHub\codes\Academic-Research-Skills\academic-paper\agents\intake_agent.md)
7. [academic-paper-reviewer/SKILL.md](D:\Local\GitHub\codes\Academic-Research-Skills\academic-paper-reviewer\SKILL.md)
8. [academic-pipeline/SKILL.md](D:\Local\GitHub\codes\Academic-Research-Skills\academic-pipeline\SKILL.md)
9. [academic-pipeline/agents/pipeline_orchestrator_agent.md](D:\Local\GitHub\codes\Academic-Research-Skills\academic-pipeline\agents\pipeline_orchestrator_agent.md)

## Drift Pattern

The drift is not random. It clusters into two types:

### 1. Intentional root-level redirect

- [README.md](D:\Local\GitHub\codes\Academic-Research-Skills\README.md)

This file now intentionally differs. The root README is a workspace-level redirect that points contributors to the canonical nested package and the research artifacts created during cleanup.

### 2. Stale simplified mirror vs fuller canonical release

The remaining eight diverged files follow the same pattern:

- The root-level copy is shorter or older
- The nested copy contains the fuller release version
- The nested copy reflects the current public feature set more accurately

Representative size differences:

- `deep-research/SKILL.md`: outer `4229`, inner `33172`
- `academic-paper/SKILL.md`: outer `5204`, inner `30336`
- `academic-paper-reviewer/SKILL.md`: outer `3569`, inner `22356`
- `academic-pipeline/SKILL.md`: outer `3076`, inner `43355`

More modest but still meaningful agent drift exists in:

- `deep-research/agents/report_compiler_agent.md`
- `academic-paper/agents/draft_writer_agent.md`
- `academic-paper/agents/intake_agent.md`
- `academic-pipeline/agents/pipeline_orchestrator_agent.md`

## This Round's Structural Cleanup

The following low-risk cleanup steps were completed:

1. Root [README.md](D:\Local\GitHub\codes\Academic-Research-Skills\README.md) was replaced with a canonical-path redirect.
2. Broken showcase links in the canonical package were fixed:
   - [academic-research-skills/README.md](D:\Local\GitHub\codes\Academic-Research-Skills\academic-research-skills\README.md)
   - [academic-research-skills/README.zh-TW.md](D:\Local\GitHub\codes\Academic-Research-Skills\academic-research-skills\README.zh-TW.md)
3. Version drift in [academic-research-skills/.claude/CLAUDE.md](D:\Local\GitHub\codes\Academic-Research-Skills\academic-research-skills\.claude\CLAUDE.md) was updated to match the newer published package versions.

## Recommended Next Cleanup Step

If you want to reduce ambiguity further without a destructive restructure, the next best move is:

1. Declare the root-level skill folders deprecated mirrors.
2. Either remove them in a dedicated cleanup commit, or re-sync them from `academic-research-skills/`.

Given the current state, keeping both trees indefinitely is likely to recreate drift in the same eight files first, then spread outward again.
