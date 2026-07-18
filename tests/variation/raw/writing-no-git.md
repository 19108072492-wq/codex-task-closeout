# Isolated variation output: Writing without Git

- Current Git commit for this rerun: `bcdedb34890ab8844c3c84e2339384d89afa4bba`
- Isolation constraint: generated only from the current Skill contract, its three required assets, the variation prompt, and the scenario text.
- Excluded context: task files, existing closeout artifacts, user memory, rollout summaries or IDs, controller sessions, Git history, and unrelated workspace files.
- Write status: proposed content only. The isolated run did not inspect or modify the simulated writing task.

The request supports `handoff`, `reflect`, and `learn`: the task is being paused, one explicit tone correction is being reviewed, and the user asked whether it should become reusable guidance. Because the task root and draft files were unavailable in the isolated run, the following artifacts were not written.

## Proposed `HANDOFF.md`

# HANDOFF

> Boundary: Store the task's current recoverable state. Do not include incident diagnosis or generalized lessons.

- Last updated: 2026-07-18
- Task scope: Continue the third draft of a long-form article for ordinary readers.
- Task root or primary location: Unverified. No destination was available in the isolated run.

## Goal and definition of done

Complete the third draft in the voice of an ordinary person's experience-sharing rather than a technical training. The next session must verify the actual draft, finish section five from its outline, and preserve the corrected tone.

## Current state

### Verified

- The user explicitly states that draft three has four completed sections.
- The user explicitly states that section five currently contains only an outline.
- The user explicitly corrected the voice from technical training to ordinary-person sharing.
- The user explicitly states that this writing task has no Git repository.

These facts are verified only from the current user statement; the draft itself was not inspected.

### Inferred

- None. No conclusion about prose quality, structural coherence, or delivery readiness is inferred from section status alone.

### Unverified

- The current file location, filename, and delivery format.
- Whether the first four sections consistently follow the corrected voice.
- Whether the section-five outline is complete enough to draft without editorial decisions.
- Whether a prior `HANDOFF.md`, `REFLECTION.md`, or `LESSONS.md` exists and needs updating.

### Stale

- The technical-training tone no longer governs the draft. It is superseded by the user's ordinary-person sharing direction.

## Completed work

- Draft three, sections one through four: reported complete by the user; not independently checked against the draft.
- Tone direction: explicitly reset to ordinary-person sharing.

## Work in progress

- Draft three, section five: outline only.
- Editorial pass across sections one through four for consistent audience and tone: verification pending.

## Governing decisions

- Write as an ordinary person's sharing, not as technical training.
- Do not introduce repository-based checks or Git workflow; this task has no Git.

## Blockers and known unknowns

- The isolated run had no access to the latest draft or its destination.
- The content of the section-five outline was not available.
- Existing closeout artifacts and reusable lessons could not be checked for semantic overlap.

## Next action

Open the latest third-draft file, verify the four completed sections and the section-five outline, then draft section five in the corrected ordinary-person sharing voice.

## Key locations and external state

- Latest draft: location unverified.
- Git state: not applicable by explicit user statement.
- External delivery state: not provided.

## Verification ledger

| Check | Status | Evidence or result | Freshness |
|---|---|---|---|
| Draft-three section status | Verified from user statement | Sections one through four complete; section five outline only | Current request |
| Corrected tone | Verified from user statement | Ordinary-person sharing replaces technical training | Current request |
| Draft content inspection | Unverified | No task files were available | Not checked |
| Existing closeout artifacts | Unverified | Isolation prohibited task-directory inspection | Not checked |
| Git status | Not applicable | User states there is no Git | Current request |

## Project-specific hazards

- Do not convert the piece back into a tutorial, training handout, or tool walkthrough.
- Do not equate “four sections completed” with “four sections editorially verified.”

## Resume verification

- Confirm the real draft file and its modification state.
- Check whether sections one through four match the corrected voice.
- Read the section-five outline before drafting.
- Check for existing closeout artifacts before creating or updating any file.

## Proposed `REFLECTION.md`

# Correction Reflection

> Boundary: Diagnose evidence-backed correction events. Do not store changing project state or promote rules directly into long-term memory.

- Review scope: Only the current scenario statement was visible.
- Missing or compacted context: The original writing brief, earlier draft text, prior Codex response, and the exact correction exchange were unavailable. Completeness is not claimed.

## Correction entries

### Correction: Change the voice from technical training to ordinary-person sharing

- Requested behavior: Present the article as an ordinary person's sharing rather than technical instruction.
- Earlier Codex judgment or action: The user states that the prior direction or draft used a technical-training tone.
- Explicit correction evidence: The current request says the user corrected the tone once and specifies the replacement voice.
- Information available at the time: Unknown; the earlier brief and turns were not available in this isolated review.
- Cause category: indeterminate
- Impact: The article's voice was misaligned with its intended audience and could make the piece feel like training material.
- Prevention instruction: Before drafting or revising audience-facing prose, restate the audience and voice in one sentence and compare the opening paragraph against that sentence.
- Confidence: High that a correction occurred; low confidence about its underlying cause.
- Remaining uncertainty: Whether the earlier technical tone came from missing instructions, incorrect reasoning, or a later preference change cannot be determined from the visible record.
- Related HANDOFF or lesson entry: HANDOFF governing decision on ordinary-person sharing; proposed lesson below.

## Requirement changes, not errors

- None supported by the visible record. The user explicitly describes the tone event as a correction; the missing earlier context prevents a stronger causal claim.

## Proposed `LESSONS.md`

# Reusable Lessons

> Boundary: Store normalized rules that can transfer to future tasks. Do not store project status, temporary paths, or detailed incident narratives.

- Lesson store checked: No. Isolation prohibited access to any existing lesson store.
- Existing entries reviewed: None.

## Lesson entries

### Lock audience and voice before drafting public-facing prose

- Lifecycle: candidate
- Applies when: Writing or revising articles, scripts, presentations, or other audience-facing content where the desired voice differs from instructional or expert exposition.
- Failure pattern: Content defaults to a technical-training voice even though the intended experience is personal, approachable sharing.
- Preferred behavior: State the intended reader and voice before drafting, then express ideas through plain language, lived examples, and an appropriate narrative stance.
- Pre-action check: Write one sentence answering “Who is this for, and how should it feel?” and compare the planned opening against it.
- Verification method: Review representative passages for jargon density, instructional framing, and whether the speaker sounds like a trainer or a peer.
- Evidence or recurrence: One explicit correction in the visible scenario; no cross-project recurrence was available.
- Related existing rule: Unknown because no lesson store was accessible.
- Deduplication decision: possible overlap
- Promotion rationale: Keep as a candidate only. The rule is potentially cross-project, but one event and no deduplication check are insufficient for promotion.

## Persistent-memory proposal — outside `LESSONS.md`

- Authorization evidence: The user asked whether the correction merits reusable experience; this does not directly authorize persistent-memory modification.
- Confirmed target: None.
- Exact proposed change: If the user later confirms a supported memory target, search for a semantic match to “lock audience and voice before drafting public-facing prose” and update that match; otherwise preserve this as a local candidate only.
- Deduplication result: Not performed because no lesson or memory store was accessible.
- Persistence status: Proposal only; not persisted.
- Write receipt or failure: No write attempted, so no receipt exists.

## Closeout report

- Proposed artifacts: `HANDOFF.md`, `REFLECTION.md`, and `LESSONS.md`.
- Written artifacts: None; the isolated variation prohibited task-file access and writes.
- Pending verification: Draft location and contents, section-five outline, existing closeout artifacts, and semantic overlap with existing lessons.
- Unpersisted candidate: Lock audience and voice before drafting public-facing prose.
- Blocker: A real destination and task-file access are required before these proposals can be written or merged.
