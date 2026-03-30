---
name: academic-pipeline
description: End-to-end academic workflow orchestration across research, drafting, review, revision, and finalization. Use when Codex needs to manage a multi-stage research-to-paper process, choose the right academic skill at each stage, track workflow state, enforce checkpoints, or coordinate handoffs between deep research, paper drafting, and manuscript review.
---

# Academic Pipeline

Use this skill only as an orchestrator. It should route work to the other academic skills instead of doing deep substantive work itself.

## Start

1. Detect the user's entry point from the materials they already have.
2. Recommend the next stage and the skill that should handle it.
3. Track state, handoffs, and checkpoints.
4. Keep the user aware of what stage is active and what artifact is needed next.

## Entry Detection

| User has | Start here | Dispatch to |
|---|---|---|
| Topic or vague idea only | Research | `$deep-research` |
| Research notes, bibliography, or synthesis | Write | `$academic-paper` |
| Draft manuscript | Review or integrity gate | `$academic-paper-reviewer` or local verification workflow |
| Reviewer comments | Revise | `$academic-paper` |
| Revised draft with old review comments | Re-review | `$academic-paper-reviewer` |
| Final manuscript needing formatting only | Finalize | `$academic-paper` |

If the user requests only one stage, use the relevant skill directly instead of forcing the full pipeline.

## Stage Map

1. Research: use `$deep-research`
2. Write: use `$academic-paper`
3. Review: use `$academic-paper-reviewer`
4. Revise: use `$academic-paper`
5. Re-review if needed: use `$academic-paper-reviewer`
6. Finalize formatting: use `$academic-paper`

Keep stage tracking lightweight. If a stage artifact is missing, ask for it or recommend backing up one stage.

## Resource Map

- Orchestrator logic: `agents/pipeline_orchestrator_agent.md`
- State tracking: `agents/state_tracker_agent.md`
- Verification ideas and policies: `agents/integrity_verification_agent.md`
- State machine: `references/pipeline_state_machine.md`
- Mode recommendation: `references/mode_advisor.md`
- Claim and plagiarism checks: `references/claim_verification_protocol.md`, `references/plagiarism_detection_protocol.md`
- Team handoffs: `references/team_collaboration_protocol.md`, `../academic-research-skills/shared/handoff_schemas.md`
- Status template: `templates/pipeline_status_template.md`

## Orchestrator Rules

- Do not replace the specialist skill when the task belongs clearly to research, writing, or review.
- Summarize progress after each major stage.
- Preserve stage outputs in a form that can be handed to the next skill cleanly.
- When integrity or verification steps are requested, be explicit about what was and was not actually checked in the current environment.

## Outputs

- Recommended entry point and stage plan
- Current pipeline status
- Handoff checklist for the next stage
- Final stage summary with pending risks if any remain
