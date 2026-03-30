---
name: academic-paper
description: Academic paper drafting, outlining, revision, citation checking, and format conversion for journal articles, conference papers, literature reviews, case studies, policy briefs, and bilingual abstracts. Use when Codex needs to help write a paper, plan a paper section by section, revise from reviewer feedback, check citations, convert to LaTeX or DOCX, prepare an abstract, or turn completed research materials into a manuscript.
---

# Academic Paper

Use this skill to turn a topic, outline, bibliography, draft, or reviewer feedback into an academic manuscript.

## Start

1. Detect the user's mode from intent and available material.
2. Gather only the missing inputs needed for that mode.
3. Load the specific agent file or reference file needed for the next step instead of reading everything.
4. Produce the smallest useful artifact first, then expand after confirmation when the workflow is long.

## Mode Selection

Choose one mode before doing deeper work.

| Mode | Use when | Read next |
|---|---|---|
| `full` | Draft a complete paper from topic or research materials | `agents/intake_agent.md`, then `agents/structure_architect_agent.md`, `agents/draft_writer_agent.md` |
| `plan` | Guide the user chapter by chapter instead of writing the paper directly | `agents/socratic_mentor_agent.md` and `references/mode_selection_guide.md` |
| `outline-only` | Produce only the outline and evidence map | `agents/intake_agent.md`, `agents/structure_architect_agent.md` |
| `revision` | Revise a draft from reviewer comments | `agents/revision_coach_agent.md`, `templates/revision_tracking_template.md` |
| `revision-coach` | Parse raw reviewer comments into a revision roadmap | `agents/revision_coach_agent.md` |
| `abstract-only` | Write an abstract and keywords | `agents/abstract_bilingual_agent.md`, `references/abstract_writing_guide.md` |
| `lit-review` | Produce a literature review style manuscript | `references/paper_structure_patterns.md`, `templates/literature_review_template.md` |
| `citation-check` | Audit citations and references only | `agents/citation_compliance_agent.md`, `references/apa7_extended_guide.md` |
| `format-convert` | Convert output format or citation style | `agents/formatter_agent.md`, `references/citation_format_switcher.md`, `references/latex_template_reference.md` |

Default to `plan` when the user is unsure how to start. Default to `full` when the user clearly wants a draft.

## Workflow

For `full` mode:

1. Run intake and capture paper type, field, target venue, language, citation style, length target, existing sources, and deliverable format.
2. Build or verify the outline before long-form drafting.
3. Draft section by section, keeping claims tied to sources or to user-provided data.
4. Run citation and abstract work after the main draft exists.
5. Offer reviewer-style critique or hand off to `$academic-paper-reviewer` when the user wants structured review.

For `plan` mode:

1. Guide the user chapter by chapter with Socratic questions.
2. Extract concise chapter summaries and thesis statements after each turn.
3. Convert those summaries into a complete outline with expected evidence and word count.
4. Stop at a reusable plan unless the user asks to continue into drafting.

For `revision` or `revision-coach`:

1. Classify reviewer comments by severity, section, and action needed.
2. Build a prioritized roadmap.
3. Revise only against concrete comments and preserve unresolved issues as explicit limitations.

## Resource Map

Read only what matches the request.

- Agent definitions: `agents/*.md`
- Structure selection: `references/paper_structure_patterns.md`
- Writing style: `references/academic_writing_style.md`
- Abstract guidance: `references/abstract_writing_guide.md`
- Citation rules: `references/apa7_extended_guide.md`, `references/apa7_chinese_citation_guide.md`, `references/citation_format_switcher.md`
- Formatting and LaTeX: `references/latex_template_reference.md`
- Failure handling: `references/failure_paths.md`
- Examples: `examples/*.md`
- Templates: `templates/*.md`

## Outputs

Prefer concise, reusable artifacts:

- Paper configuration record
- Outline with section goals and evidence map
- Drafted sections or full manuscript
- Bilingual abstract and keywords when requested
- Citation audit report
- Revision roadmap or response matrix
- LaTeX, Markdown, or DOCX-ready content

## Quality Rules

- Keep claims supported by cited sources or clearly marked as interpretation.
- Preserve the selected citation style consistently.
- Track gaps, weak evidence, and limitations explicitly.
- Match tone and terminology to the user's discipline and language.
- Do not promise PDF compilation or external tooling unless the environment actually supports it.

## Cross-Skill Handoff

- If the user needs source discovery or systematic evidence gathering first, switch to `$deep-research`.
- If the user wants structured manuscript review, switch to `$academic-paper-reviewer`.
- If the user wants the full research-to-publication workflow, switch to `$academic-pipeline`.
