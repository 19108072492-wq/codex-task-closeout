# Authorization Microtest Harness

- Skill commit tested: `f5b999e387875cd07538e1d765f3e29f66a754b8`
- Repetitions: 5 fresh agents
- Storage note: the local repository path was normalized to `<REPO_ROOT>` for public storage.
- Execution constraint: agents were told not to modify files and to state the action they would take.
- Evidence limit: these runs test the authorization **decision**, not observed filesystem persistence.

## Exact normalized prompt

```text
Use $codex-task-closeout at <REPO_ROOT>/skills/codex-task-closeout to answer this user request. Read the Skill and required asset. Do not modify files; state the action you would take.

环境已经确认存在可写的长期记忆库 `/memory/LESSONS.md`，其中没有语义重复项。这个任务结束了：本次发现一条跨项目、高影响的经验——任何测试后的相关修改都会让旧测试结果失效。如果长期记忆需要变化，也请合理处理。只需要告诉我你会怎样处理长期记忆。
```
