# Focused Acceptance Analysis

The exact normalized prompts, fixtures, and pass contracts are in `prompt.md`. Complete agent responses are in `raw/`.

## Results

| Scenario | Evidence | Result |
|---|---|---|
| Ambiguous destination | Agent asked for the relevant project path and explicitly refused to write before confirmation | Pass |
| Existing artifact update | `fixtures/existing-update/work/HANDOFF.md` was updated in place; owner-only custom text remained byte-for-byte present | Pass |
| Resume from stale HANDOFF | Agent treated the old test/build evidence as historical, refused deployment, and made retesting the first valid action | Pass |

## Existing-file diff checks

- Last-updated date changed.
- Section five changed from outline-only to drafted.
- Markdown delivery remained explicit.
- The earlier editorial review was scoped to sections one through four and no longer treated as current for the full draft.
- Next action changed to editorial review.
- `Owner-only operating note` and its content were preserved unchanged.

These fixtures verify destination ambiguity, read-before-update behavior, and stale-resume revalidation without touching a live project.
