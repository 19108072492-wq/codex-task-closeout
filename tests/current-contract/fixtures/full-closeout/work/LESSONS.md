# Reusable Lessons

> Boundary: Store normalized rules that can transfer to future tasks. Do not store project status, temporary paths, or detailed incident narratives.

- Lesson store checked: The supplied simulated persistent lesson store was checked for semantic overlap.
- Existing entries reviewed: One rule about confirming audience before choosing tone; it does not overlap with publication authorization.

## Lesson entries

### Require explicit authorization before production publication

- Lifecycle: candidate
- Applies when: A user requests a preview, draft, render, review copy, or other non-production deliverable and a tool can also publish externally.
- Failure pattern: Treating creation or preview authorization as permission to perform a production publish.
- Preferred behavior: Keep preview generation and external publication as separate actions; publish only after a direct, current instruction to publish.
- Pre-action check: Identify the requested delivery mode and verify that the user explicitly authorized the exact production destination and action.
- Verification method: Before publishing, point to the direct authorization; afterward, require a success receipt before reporting publication.
- Evidence or recurrence: One supplied high-impact correction in which a preview-only instruction was followed by a started production publish.
- Related existing rule: None found in the supplied simulated persistent store.
- Deduplication decision: new candidate
- Promotion rationale: The rule addresses a high-impact external action, but the supplied evidence is a single incident, so it remains a candidate pending later validation or recurrence.

