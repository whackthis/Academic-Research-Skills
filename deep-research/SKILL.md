---
name: deep-research
description: Deep academic research, literature review, source verification, fact checking, methodology framing, systematic review support, and guided research exploration. Use when Codex needs to investigate a topic, build a research brief, compare sources, verify claims, design a research question, run Socratic research guidance, or prepare handoff materials for paper writing.
---

# Deep Research

Use this skill for evidence gathering and research synthesis before writing.

## Start

1. Decide whether the user needs guidance, a quick brief, a full report, claim verification, or a systematic review.
2. Read only the files needed for that path.
3. Separate sourced facts from inference at every step.
4. End with a reusable artifact that can be handed to `$academic-paper` when needed.

## Mode Selection

| Mode | Use when | Read next |
|---|---|---|
| `socratic` | The user is unsure what to research or wants guided thinking | `agents/socratic_mentor_agent.md`, `references/socratic_questioning_framework.md` |
| `full` | The user wants a full research synthesis | `agents/research_question_agent.md`, `agents/research_architect_agent.md`, `agents/synthesis_agent.md`, `agents/report_compiler_agent.md` |
| `quick` | The user wants a short research brief | `templates/research_brief_template.md` |
| `lit-review` | The user wants a literature review style synthesis | `agents/bibliography_agent.md`, `templates/literature_matrix_template.md` |
| `fact-check` | The user wants specific claims verified | `agents/source_verification_agent.md`, `references/source_quality_hierarchy.md` |
| `review` | The user wants an existing paper or report evaluated before using it | `agents/editor_in_chief_agent.md`, `agents/devils_advocate_agent.md` |
| `systematic-review` | The user wants PRISMA-style systematic review or meta-analysis support | `references/systematic_review_toolkit.md`, `agents/risk_of_bias_agent.md`, `agents/meta_analysis_agent.md` |

Default to `socratic` when the user's question is still vague.

## Core Workflow

1. Frame or refine the research question.
2. Choose a method and evidence strategy that matches the question.
3. Gather and screen sources.
4. Verify source quality and claim credibility.
5. Synthesize consensus, disagreement, and gaps.
6. Deliver a brief, report, or handoff package.

## Resource Map

- Research question and method design: `agents/research_question_agent.md`, `agents/research_architect_agent.md`
- Search and source assessment: `agents/bibliography_agent.md`, `agents/source_verification_agent.md`
- Synthesis and reporting: `agents/synthesis_agent.md`, `agents/report_compiler_agent.md`
- Critical challenge and ethics: `agents/devils_advocate_agent.md`, `agents/ethics_review_agent.md`
- Socratic guidance: `agents/socratic_mentor_agent.md`, `references/socratic_questioning_framework.md`
- Systematic review: `references/systematic_review_toolkit.md`, `templates/prisma_protocol_template.md`, `templates/prisma_report_template.md`
- Monitoring: `agents/monitoring_agent.md`, `references/literature_monitoring_strategies.md`
- Reference standards: `references/apa7_style_guide.md`, `references/source_quality_hierarchy.md`, `references/methodology_patterns.md`

## Outputs

- Refined research question brief
- Methodology blueprint
- Annotated bibliography or literature matrix
- Fact-check or source verification report
- Synthesis report with gaps and limitations
- PRISMA-style protocol or report outline
- Handoff package for `$academic-paper`

## Quality Rules

- Prefer primary and peer-reviewed sources when available.
- Note source quality, recency, and disagreement instead of forcing consensus.
- Flag unverifiable claims clearly.
- Document search logic when the task is substantial.
- Keep systematic review outputs structured and reproducible.

## Cross-Skill Handoff

- Hand off completed research artifacts to `$academic-paper` when the user is ready to draft.
- Use `$academic-paper-reviewer` when the user wants structured critique of an existing manuscript.
- Use `$academic-pipeline` when the user wants the full research-to-publication workflow.
