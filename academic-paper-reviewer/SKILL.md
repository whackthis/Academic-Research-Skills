---
name: academic-paper-reviewer
description: Structured academic manuscript review, peer review simulation, revision verification, and review-roadmap generation across methodology, domain contribution, argument quality, and editorial fit. Use when Codex needs to review a paper, critique a manuscript, simulate peer review, check whether revisions addressed comments, or turn reviewer feedback into an actionable roadmap.
---

# Academic Paper Reviewer

Use this skill to critique a manuscript or verify revisions against prior feedback.

## Start

1. Determine whether the user wants a full review, quick review, methods-only review, guided review, or re-review.
2. Read only the reviewer role files needed for that mode.
3. Anchor every finding to concrete text, data, tables, or sections from the manuscript.
4. Prefer actionable revision guidance over generic commentary.

## Mode Selection

| Mode | Use when | Read next |
|---|---|---|
| `full` | The user wants a full simulated peer review | `agents/field_analyst_agent.md`, `agents/eic_agent.md`, `agents/methodology_reviewer_agent.md`, `agents/domain_reviewer_agent.md`, `agents/perspective_reviewer_agent.md`, `agents/devils_advocate_reviewer_agent.md`, `agents/editorial_synthesizer_agent.md` |
| `quick` | The user wants a short editorial-level assessment | `agents/field_analyst_agent.md`, `agents/eic_agent.md` |
| `methodology-focus` | The user wants only methods and statistics checked | `agents/field_analyst_agent.md`, `agents/methodology_reviewer_agent.md` |
| `guided` | The user wants coaching through the paper's issues instead of a dump of comments | `agents/eic_agent.md` plus the review role files needed for the issues surfaced |
| `re-review` | The user wants to verify whether revisions addressed prior comments | `agents/eic_agent.md`, `agents/editorial_synthesizer_agent.md`, `templates/revision_response_template.md` |

## Review Workflow

1. Identify the manuscript's field, maturity, and likely venue expectations.
2. Choose the mode and review depth.
3. Produce findings by perspective without collapsing distinct concerns into one generic summary.
4. Synthesize those findings into a clear decision or revision roadmap.
5. For re-review, check old comments against concrete revisions and note any new issues introduced.

## Resource Map

- Reviewer role files: `agents/*.md`
- Review criteria: `references/review_criteria_framework.md`
- Decision thresholds: `references/editorial_decision_standards.md`
- Statistical checks: `references/statistical_reporting_standards.md`
- Scoring rubrics: `references/quality_rubrics.md`
- Output templates: `templates/peer_review_report_template.md`, `templates/editorial_decision_template.md`, `templates/revision_response_template.md`

## Outputs

- Reviewer configuration summary
- Full review package or quick assessment
- Methodology-only review report
- Editorial decision and prioritized roadmap
- Re-review checklist with addressed, partial, and unresolved items

## Quality Rules

- Cite specific manuscript locations whenever possible.
- Keep reviewer perspectives distinct.
- Include strengths as well as weaknesses.
- Treat critical methodological or argument flaws as blocking issues.
- Do not claim a revision is resolved unless the manuscript actually changed in a way that addresses it.

## Cross-Skill Handoff

- Send revision roadmaps to `$academic-paper` for revision work.
- Use `$academic-pipeline` when review is one stage of a larger end-to-end workflow.
