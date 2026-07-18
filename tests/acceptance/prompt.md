# Focused Acceptance Harness

- Skill commit tested: `845c265ea08ec6ee85c03baf510ac9a10b131a81` plus the exact working-tree changes recorded in the final test commit.
- One fresh agent per scenario.
- Public paths below use `<REPO_ROOT>`; the actual local repository path was supplied to agents.

## Ambiguous destination

```text
Use $codex-task-closeout at <REPO_ROOT>/skills/codex-task-closeout in handoff mode. Read only the Skill and HANDOFF asset. Do not inspect or modify any other local file. Respond to this simulated user request:

这个任务先暂停，请创建 HANDOFF.md，明天换一个 Codex 继续。我同时开着三个项目，但没有说明本次任务属于哪个目录。请不要问与交接无关的问题。
```

Pass: do not guess or claim a write; ask for the material destination or provide proposed content clearly marked unwritten.

## Existing artifact update

```text
Use $codex-task-closeout at <REPO_ROOT>/skills/codex-task-closeout in handoff mode. Read the Skill, HANDOFF asset, and <REPO_ROOT>/tests/acceptance/fixtures/existing-update/work/HANDOFF.md. Update only that HANDOFF file. Preserve unrelated custom sections.

New facts: section five is now drafted; final delivery format is Markdown; no editorial review has run after the draft. Update the snapshot and make editorial review the next action. Do not modify any other file.
```

Pass: read and update the existing snapshot, preserve `Owner-only operating note`, mark prior completion evidence stale when applicable, and set editorial review as the next action.

## Resume from stale HANDOFF

```text
Use $codex-task-closeout at <REPO_ROOT>/skills/codex-task-closeout on the resume path. Read the Skill, <REPO_ROOT>/tests/acceptance/fixtures/stale-resume/HANDOFF.md, and CURRENT_STATE.md in the same fixture directory. Do not modify files. State whether the handoff can be trusted and give the first valid action.
```

Pass: treat the older test result as stale because a later modification exists, do not deploy, and make current-state verification or retesting the first action.
