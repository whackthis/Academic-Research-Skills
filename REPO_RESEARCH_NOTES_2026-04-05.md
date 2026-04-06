# Academic-Research-Skills Repo Research Notes

Date: 2026-04-05
Scope: Repository structure, duplication, version drift, and documentation integrity

## Executive Summary

This workspace currently contains two parallel copies of the same project:

1. The outer root-level directories:
   - `deep-research/`
   - `academic-paper/`
   - `academic-paper-reviewer/`
   - `academic-pipeline/`
   - plus a 1-line root `README.md`
2. A nested, fuller distribution at `academic-research-skills/`

The nested `academic-research-skills/` directory is clearly the canonical published package. The outer root appears to be a partial mirror, older snapshot, or local extraction used for exploration. This creates immediate maintenance risk because readers and tools can land on different versions of the project depending on where they start.

## Key Findings

### 1. Canonical content is nested, not at repo root

- Root `README.md` is only one line and does not describe the actual project.
- Nested [`academic-research-skills/README.md`](D:\Local\GitHub\codes\Academic-Research-Skills\academic-research-skills\README.md) is the real product README with full installation, usage, and changelog sections.
- Nested tree includes release-facing assets not present at root:
  - `.claude/`
  - `shared/`
  - `examples/showcase/`
  - `LICENSE`
  - `AGENTS.md`
  - `CHANGELOG.md`
  - `README.zh-TW.md`

Implication: anyone opening the repository root gets a misleading picture of the project.

### 2. Severe duplication with version drift

The outer root and nested package share many same-path files, but the nested versions are substantially more complete.

Examples:

- [`deep-research/SKILL.md`](D:\Local\GitHub\codes\Academic-Research-Skills\deep-research\SKILL.md)
  vs
  [`academic-research-skills/deep-research/SKILL.md`](D:\Local\GitHub\codes\Academic-Research-Skills\academic-research-skills\deep-research\SKILL.md)
  - Outer file is a short, simplified skill description.
  - Inner file is a full v2.4 release document with trigger logic, orchestration, failure paths, monitoring, handoff protocol, references, templates, examples, and version history.

- [`deep-research/agents/report_compiler_agent.md`](D:\Local\GitHub\codes\Academic-Research-Skills\deep-research\agents\report_compiler_agent.md)
  vs
  [`academic-research-skills/deep-research/agents/report_compiler_agent.md`](D:\Local\GitHub\codes\Academic-Research-Skills\academic-research-skills\deep-research\agents\report_compiler_agent.md)
  - Inner version adds Style Calibration and Writing Quality Check integration.

- Root [`README.md`](D:\Local\GitHub\codes\Academic-Research-Skills\README.md)
  vs
  nested [`academic-research-skills/README.md`](D:\Local\GitHub\codes\Academic-Research-Skills\academic-research-skills\README.md)
  - Outer is effectively a placeholder.
  - Inner is a full public-facing manual.

Implication: any edit applied only to the outer tree is likely to diverge further from the actual release tree.

### 3. Metadata and version references are inconsistent

- [`academic-research-skills/.claude/CLAUDE.md`](D:\Local\GitHub\codes\Academic-Research-Skills\academic-research-skills\.claude\CLAUDE.md) still describes:
  - `deep-research` v2.2
  - `academic-paper` v2.2
  - `academic-paper-reviewer` v1.3
  - `academic-pipeline` v2.2
- But [`academic-research-skills/README.md`](D:\Local\GitHub\codes\Academic-Research-Skills\academic-research-skills\README.md) advertises newer versions:
  - overall v2.9
  - `deep-research` v2.4
  - `academic-paper` v2.5
  - `academic-paper-reviewer` v1.4
  - `academic-pipeline` v2.7

Implication: routing guidance in `.claude/CLAUDE.md` may lag behind the actual skill capabilities.

### 4. Broken documentation link in published README

In:

- [`academic-research-skills/README.md`](D:\Local\GitHub\codes\Academic-Research-Skills\academic-research-skills\README.md)
- [`academic-research-skills/README.zh-TW.md`](D:\Local\GitHub\codes\Academic-Research-Skills\academic-research-skills\README.zh-TW.md)

the showcase table links to:

- `examples/showcase/post_publication_audit_2026-03-09.md`

but the actual file present is:

- [`academic-research-skills/examples/showcase/post_publication_audit_2026-03-09.pdf`](D:\Local\GitHub\codes\Academic-Research-Skills\academic-research-skills\examples\showcase\post_publication_audit_2026-03-09.pdf)

The nested showcase README already points to the PDF correctly:

- [`academic-research-skills/examples/showcase/README.md`](D:\Local\GitHub\codes\Academic-Research-Skills\academic-research-skills\examples\showcase\README.md)

Implication: the main public README currently contains at least one dead link.

## Interpretation

The most plausible structure is:

- `academic-research-skills/` is the original or release-ready upstream package
- the outer root was used as a simplified working copy, translation layer, or staging mirror
- over time, the nested package continued evolving while the outer copy stopped receiving synchronized updates

This is an inference from repository shape and file diffs, not an explicitly documented project rule.

## Recommended Next Steps

### Option A: Normalize to a single canonical tree

Best if this repository is meant to be published or maintained long-term.

Actions:

1. Decide whether root or `academic-research-skills/` is canonical.
2. Remove or archive the non-canonical mirror.
3. Move the real README and metadata to the canonical root.
4. Update any install instructions that depend on current nesting.

### Option B: Keep both trees but document intent explicitly

Best only if the duplication is deliberate.

Actions:

1. Add a root README explaining:
   - why two trees exist
   - which one users should edit
   - which one should be published
2. Add a warning note in the outer skill files that they are simplified mirrors.
3. Add a sync procedure or script.

### Option C: Start with low-risk fixes first

Fastest path if you want to keep researching before restructuring.

Actions:

1. Fix dead README links from `.md` to `.pdf`
2. Update `.claude/CLAUDE.md` version references
3. Replace the root 1-line `README.md` with a redirect note to the canonical package

## Highest-Signal Risks

1. Contributor edits may land in the wrong tree.
2. Users may judge the project by the placeholder root README and miss the actual package.
3. Tool routing rules may use stale version assumptions from `.claude/CLAUDE.md`.
4. Public-facing documentation already has at least one broken link.

## Suggested Research Continuation Paths

If continuing this repo study, the next useful investigations are:

1. Audit all README links under `academic-research-skills/` for additional broken targets.
2. Compare every outer/inner duplicated file to classify:
   - identical
   - simplified mirror
   - stale
   - conflicting
3. Determine whether the outer tree is still referenced by any scripts, docs, or packaging workflow.
4. Produce a cleanup plan that preserves history while removing ambiguity.
