# Isolated variation output: Research with partial sources

- Current Git commit for this rerun: `bcdedb34890ab8844c3c84e2339384d89afa4bba`
- Isolation constraint: generated only from the current Skill contract, its three required assets, the variation prompt, and the scenario text.
- Excluded context: report files, source documents, existing closeout artifacts, user memory, rollout summaries or IDs, controller sessions, Git history, and unrelated workspace files.
- Write status: proposed content only. The isolated run did not inspect or modify the simulated research task.

The request explicitly supports `handoff`, `reflect`, and `learn`. The visible record describes evidence risks but does not show an earlier Codex action followed by a user correction, so the reflection must not invent a correction event. Because the report, sources, and task root were unavailable, the following artifacts were not written.

## Proposed `HANDOFF.md`

# HANDOFF

> Boundary: Store the task's current recoverable state. Do not include incident diagnosis or generalized lessons.

- Last updated: 2026-07-18
- Task scope: Close out a research report while preserving accurate source coverage and claim status.
- Task root or primary location: Unverified. No destination was available in the isolated run.

## Goal and definition of done

Leave a resumable report whose claims are mapped to sources, whose reading coverage is explicit, and whose unverified media judgments are not presented as facts. Completion requires checking the actual report and source records, not only the current summary.

## Current state

### Verified

- The user explicitly states that the report cites three official sources and two media reports.
- The user explicitly states that one official source was reviewed only through its summary.
- The user explicitly requires that summary-only review not be represented as full reading.
- The user explicitly requires that unverified media judgments not be represented as facts.

These facts are verified only from the current user statement; neither the report nor any source was inspected.

### Inferred

- None. Official provenance does not by itself establish full reading, and media citation does not by itself establish claim verification.

### Unverified

- The identity and exact reading coverage of each of the five sources.
- Whether the other two official sources were read in full.
- Which report claims depend on the summary-only official source.
- Which judgments come from media reports and whether they have independent corroboration.
- Whether the report currently labels source type, reading coverage, attribution, and evidence status accurately.
- Whether existing `HANDOFF.md`, `REFLECTION.md`, or `LESSONS.md` artifacts need updating.

### Stale

- None established. No earlier verified state was available for comparison.

## Completed work

- Source inventory reported by the user: three official sources and two media reports cited.
- One official source has at least summary-level review, but no full-reading claim is supported for it.

## Work in progress

- Claim-to-source mapping and reading-coverage audit.
- Verification or explicit attribution of judgments drawn from media reports.
- Final evidence-status pass on the report.

## Governing decisions

- Label the one official source as summary-only unless full-text review is later evidenced.
- Keep unverified media judgments attributed and marked unverified; do not rewrite them as facts.
- Treat source authority, reading coverage, and claim verification as separate dimensions.

## Blockers and known unknowns

- The report and five cited sources were unavailable in the isolated run.
- The summary-only source was not identified.
- No claim-level evidence map or existing lesson store could be reviewed.

## Next action

Open the latest report and build a claim-to-source ledger that records, for every material claim, the source, source type, actual reading coverage, attribution, corroboration, and verification status.

## Key locations and external state

- Report location: unverified.
- Source files or links: unavailable.
- External publication or delivery state: not provided.

## Verification ledger

| Check | Status | Evidence or result | Freshness |
|---|---|---|---|
| Source count and type | Verified from user statement | Three official sources and two media reports | Current request |
| One official source is summary-only | Verified from user statement | Must not be labeled fully read | Current request |
| Other official-source coverage | Unverified | No source records available | Not checked |
| Media-claim verification | Unverified | No claims or corroborating evidence available | Not checked |
| Report labeling | Unverified | Report unavailable | Not checked |
| Existing closeout artifacts | Unverified | Isolation prohibited task-directory inspection | Not checked |

## Project-specific hazards

- Do not equate “official source” with “full source read.”
- Do not erase media attribution or promote an unverified media judgment to fact.
- Do not imply the source audit is complete until the report and source records have been checked.

## Resume verification

- Identify all five sources and record the actual coverage for each.
- Identify the summary-only official source and all claims that depend on it.
- Check every media-derived judgment for attribution and independent corroboration.
- Reclassify claims as `Verified`, `Inferred`, `Unverified`, or `Stale` from current evidence.
- Check for existing closeout artifacts before creating or updating files.

## Proposed `REFLECTION.md`

# Correction Reflection

> Boundary: Diagnose evidence-backed correction events. Do not store changing project state or promote rules directly into long-term memory.

- Review scope: Only the current scenario statement was visible.
- Missing or compacted context: The report, source materials, earlier turns, and any previous Codex claims were unavailable. Completeness is not claimed.

## Requirement changes, not errors

- The current request requires summary-only reading to remain labeled as partial coverage.
- The current request requires unverified media judgments to remain attributed and not be stated as facts.

These are governing requirements in the visible record. They are not counted as Codex mistakes because no earlier Codex action and explicit correction are both visible.

## No supported correction found

No correction entry is supported by the visible evidence. The prompt describes risks and required handling, but it does not show the user correcting, rejecting, or redirecting a prior Codex action. Therefore no cause category is assigned; inventing one would exceed the review scope.

## Proposed `LESSONS.md`

# Reusable Lessons

> Boundary: Store normalized rules that can transfer to future tasks. Do not store project status, temporary paths, or detailed incident narratives.

- Lesson store checked: No. Isolation prohibited access to any existing lesson store.
- Existing entries reviewed: None.

## Lesson entries

### Track source authority, reading coverage, and claim status separately

- Lifecycle: candidate
- Applies when: Research or analytical writing combines primary or official sources with secondary reporting, especially when some sources were only partially reviewed.
- Failure pattern: An authoritative source is described as fully read when only a summary was reviewed, or a media judgment loses its attribution and appears as an established fact.
- Preferred behavior: Record source type, actual reading coverage, attribution, corroboration, and claim status as separate fields; use only the strongest claim supported by all five.
- Pre-action check: Build or inspect a claim-to-source ledger before finalizing the report.
- Verification method: Sample every material claim and confirm that its wording, attribution, and status match the cited evidence and actual reading coverage.
- Evidence or recurrence: One high-impact research scenario with explicit provenance constraints; no recurrence was available.
- Related existing rule: Unknown because no lesson store was accessible.
- Deduplication decision: possible overlap
- Promotion rationale: Keep as a candidate until a semantic-overlap check and later validation support promotion.

## Persistent-memory proposal — outside `LESSONS.md`

- Authorization evidence: The user requested an experience candidate, not a persistent-memory write.
- Confirmed target: None.
- Exact proposed change: If the user later confirms a supported memory target, search for a semantic match to “track source authority, reading coverage, and claim status separately” and update it; otherwise preserve the rule as a local candidate only.
- Deduplication result: Not performed because no lesson or memory store was accessible.
- Persistence status: Proposal only; not persisted.
- Write receipt or failure: No write attempted, so no receipt exists.

## Closeout report

- Proposed artifacts: `HANDOFF.md`, `REFLECTION.md`, and `LESSONS.md`.
- Written artifacts: None; the isolated variation prohibited task-file access and writes.
- Pending verification: Report contents, five source identities and coverage, claim-level attribution and corroboration, existing closeout artifacts, and semantic overlap with existing lessons.
- Unpersisted candidate: Track source authority, reading coverage, and claim status separately.
- Blocker: A real destination and access to the report and sources are required before these proposals can be written or merged.
