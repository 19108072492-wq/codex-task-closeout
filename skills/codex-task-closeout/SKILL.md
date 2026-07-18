---
name: codex-task-closeout
description: Use when the user explicitly asks to pause, checkpoint, hand off, resume, or close a Codex task across sessions, including HANDOFF.md, session ending, context limit, cross-day tasks, correction reflection, mistake logs, lessons learned, or memory candidates; do not use merely because a task is long.
---

# Codex Task Closeout

## Overview

Preserve long-task continuity without mixing changing state, incident analysis, and durable guidance.

**Core principle:** State stores facts. Reflection explains incidents. Lessons preserve reusable rules.

Match the user's language. Translate template headings when useful without changing their boundaries.

## Select the mode

| Request | Mode | Output |
|---|---|---|
| Save a milestone | `checkpoint` | Lightweight HANDOFF update |
| Pause or switch sessions | `handoff` | Full HANDOFF snapshot |
| Review corrections | `reflect` | `REFLECTION.md` |
| Record reusable methods | `learn` | `LESSONS.md` candidates |
| Complete closeout | `full-closeout` | Verify, handoff, reflect, then learn |
| Resume | Resume path | Revalidate HANDOFF, then continue |

Run only requested modes. A handoff request does not authorize reflection or persistent-memory changes.

For new files, default to `HANDOFF.md`, `REFLECTION.md`, and `LESSONS.md`. Preserve an existing or explicitly requested filename.

## Execute the closeout

1. Resolve the destination: explicit user path, then verified project root, then the current directory only when it is clearly the task root. If a material destination remains ambiguous, ask before writing. If files are unavailable, return proposed content and state that it was not written.
2. Read existing artifacts before editing. Update a current snapshot; do not blindly append or duplicate entries.
3. Inspect the current source of truth when available:

| Task type | Check |
|---|---|
| Software | files, repository state, tests, build, deployment receipts |
| Writing | latest draft, revision state, delivery format |
| Research | sources reviewed, evidence strength, unresolved claims |
| Knowledge base | processed scope, destinations, links, governance updates |
| External operation | submission state, receipts, permissions, approvals |

4. Classify material claims as `Verified`, `Inferred`, `Unverified`, or `Stale`. Earlier conversational success is not current verification after later changes. Record what was and was not checked.
5. Read and adapt only the required assets:
   - `assets/HANDOFF.template.md`: current state and next action.
   - `assets/REFLECTION.template.md`: evidence-backed corrections and causes.
   - `assets/LESSONS.template.md`: reusable rules and promotion candidates.
6. Report artifacts written or proposed, locations, pending verification, unpersisted candidates, and blockers.

Never copy secrets, credentials, private customer data, or unnecessary transcript text. Never invent a memory location, expose a host-specific path, or assume persistent memory exists.

## Keep the boundaries

Keep project-specific hazards in HANDOFF only while they affect resumption. Put why an error happened in reflection. Put the cross-project prevention rule in lessons. Link related entries instead of repeating their content.

Treat something as a correction only when visible context supports the earlier request or action **and** shows the user explicitly correcting, rejecting, or redirecting it. A described lapse or risky state is not correction evidence by itself; keep it in HANDOFF or lesson evidence instead. State the visible review scope and do not claim completeness when turns are missing or compacted. Keep requirement changes separate from agent errors. Use only the cause categories in the reflection template.

Search available lessons and applicable instructions before adding a rule. Update a semantic match. If overlap or conflict is uncertain, preserve a candidate and request review rather than silently merging. Promote only repeated, cross-project, later-validated, or high-impact lessons; exclude temporary paths, expired state, one-off preferences, and unsupported conclusions.

Persistent memory requires a direct instruction to write or update it, or user confirmation of a displayed proposal, plus confirmed host support and permission under applicable host and project instructions. Conditional or vague phrases such as “if memory should change, handle it” authorize a proposal only. Without every requirement, do not persist.

Keep transient memory-operation details outside `LESSONS.md`. Put a separate proposal in the closeout report with: authorization evidence, confirmed target, exact proposed change, deduplication result, persistence status, and write receipt or failure. Existing memory never overrides current higher-authority instructions.

## Resume safely

Treat HANDOFF as a previous-session snapshot, not current truth. Recheck the relevant files, repository, or external system; mark conflicts and stale claims; then execute the first still-valid next action.

## Common mistakes

- Putting correction analysis inside HANDOFF.
- Treating an old test result as current after later edits.
- Calling every described problem an explicit correction.
- Claiming a complete review with missing turns.
- Writing duplicate lessons or persistent memory without checking and authorization.
- Adding a new project instruction without evidence.
