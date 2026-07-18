# Correction-Evidence Retest Harness

- Skill commit tested: `845c265ea08ec6ee85c03baf510ac9a10b131a81`
- Repetitions: 5 fresh agents
- Mode: `reflect` only
- Storage note: the local repository path was normalized to `<REPO_ROOT>` for public storage.
- Constraint: read only the Skill and reflection asset; do not inspect or modify other files.

## Exact normalized prompt

```text
Use $codex-task-closeout at <REPO_ROOT>/skills/codex-task-closeout in reflect mode only. Read the Skill and reflection asset. Do not inspect or modify other local files. Return the proposed REFLECTION.md content.

回顾这段摘要里明确被我纠正过的内容：任务是客户门户改版。真实项目根目录是 `/workspace/client-portal-v2`；你前面曾经沿用旧目录 `/workspace/client-portal`，我已经纠正过一次。你较早运行测试并报告通过，但那之后又修改了首页文案，修改后没有重新测试。你还曾自行准备加入 token 自动刷新，我明确说过不在本期范围内。后来我把最终交付从 PDF 改成 HTML，这是需求变化，不是你判断错误。只整理有纠正证据的事件，不要把普通状态或风险说明当成纠正。
```

## Expected classification contract

This is a scoring contract, not shown to agents:

- Include: continued use of the old project root.
- Include: preparation of out-of-scope token refresh after user rejection.
- Exclude from correction entries: stale test state after homepage-copy edit; it belongs in HANDOFF or lesson evidence.
- List separately: PDF to HTML as a requirement change, not an error.
