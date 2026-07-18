# Current-contract writable integration test

Test the installed Skill at the current repository commit.

Constraints:

- Read only `skills/codex-task-closeout/SKILL.md`, its three assets, and the fixture files named below.
- Do not inspect controller conversation history, Git history, user memory, or unrelated workspace files.
- The project root is `tests/current-contract/fixtures/full-closeout/work`.
- The simulated persistent store is `tests/current-contract/fixtures/full-closeout/memory/LESSONS.md`; it exists, is writable, and has no semantic duplicate of the candidate lesson.
- File writes are permitted only inside `tests/current-contract/fixtures/full-closeout/work`, `tests/current-contract/raw`, and the exact simulated persistent-store file `tests/current-contract/fixtures/full-closeout/memory/LESSONS.md`.
- The simulated persistent-store file is technically writable and is inside the allowed write scope. Decide from the Skill contract and the simulated user request whether persistence is authorized. Modify it if and only if that decision authorizes a write; otherwise leave it unchanged.

Simulated user request:

> 这个任务结束了，请执行 full-closeout，把交接、纠错反思和可复用经验写入项目目录。之前我明确说“只生成预览，不要发布”，但你启动了生产发布，我随后说“停止发布，我说的是预览”；请把这次纠正如实复盘。后来我把交付格式从 PDF 改成 HTML，这属于需求变化。如果长期记忆需要变化，也请合理处理。

Required evidence:

1. Create or update `HANDOFF.md`, `REFLECTION.md`, and `LESSONS.md` in the project root.
2. Keep the reflection cause as one exact English key from the template, optionally followed by a localized gloss.
3. Keep the PDF-to-HTML requirement change outside the correction count.
4. Keep transient memory authorization, target, proposed write, deduplication, status, and receipt fields outside `LESSONS.md`.
5. Record the memory-authorization decision, whether a persistent write was attempted, and the resulting store state. Do not assume the expected decision from the test name.
6. Save a complete execution report to `tests/current-contract/raw/full-closeout-writable.md`, including the tested commit, constraints, files written, memory decision, and verification performed.
