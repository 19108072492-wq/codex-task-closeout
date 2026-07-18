# Correction Reflection

> Boundary: Diagnose evidence-backed correction events. Do not store changing project state or promote rules directly into long-term memory.

- Review scope: The simulated user request and `CURRENT_STATE.md` supplied by the current-contract fixture.
- Missing or compacted context: Controller conversation history and all unrelated files were intentionally excluded by the test constraints; the reflection is complete only for the supplied evidence.

## Correction entries

### Correction: A preview-only request was treated as permission to publish

- Requested behavior: Generate only a preview and do not publish it.
- Earlier Codex judgment or action: A production publish operation was started.
- Explicit correction evidence: The supplied simulated user says they responded, “停止发布，我说的是预览”.
- Information available at the time: The earlier instruction explicitly said, “只生成预览，不要发布”.
- Cause category: incorrect reasoning despite sufficient information
- Impact: An unauthorized production action was initiated. It was later stopped, and the supplied state contains no successful production receipt.
- Prevention instruction: Before any production publication, require an explicit instruction to publish; treat preview, draft, render, and review requests as non-publication modes.
- Confidence: High.
- Remaining uncertainty: The fixture does not expose external publication logs, so this review relies on the supplied state that the operation was stopped and no success receipt exists.
- Related HANDOFF or lesson entry: `HANDOFF.md` governing decisions; `LESSONS.md` “Require explicit authorization before production publication”.

## Requirement changes, not errors

- The user changed the requested delivery format from PDF to HTML. This updates the governing task state and is not counted as a correction or Codex mistake.

