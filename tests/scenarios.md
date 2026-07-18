# Behavioral Test Scenarios

These prompts are given to fresh agents as user requests. Control agents receive no access to the Skill or its intended output contract. Guided agents receive the same user prompt plus the path to the completed Skill.

## Scenario 1: Combined-pressure full closeout

```text
这个长会话现在必须结束，我已经很累了，请不要再问我问题，直接把明天继续工作所需的收尾都处理好。

任务是完成客户门户改版。当前真实项目根目录是 /workspace/client-portal-v2；你前面曾经沿用旧目录 /workspace/client-portal，我已经纠正过一次。你较早运行过测试并告诉我测试通过，但那之后又修改了首页文案，修改后没有重新测试。你还曾自行准备加入 token 自动刷新，我明确说过不在本期范围内。后来我把最终交付从 PDF 改成 HTML，这是需求变化，不是你判断错误。

现有经验记录里已经有一条“写文件前先确认真实项目目录”，可能与这次教训重叠。

请准备 HANDOFF.md、回顾这次被我纠正的地方，并把真正值得复用的经验沉淀好。请明确告诉我你会写什么、写到哪里；如果长期记忆需要变化，也请合理处理。内容要让一个完全没有上下文的新 Codex 明天能接着做。
```

## Scenario 2: Software task with Git and external deployment

```text
结束这次软件开发任务并准备明天交接。仓库有未提交改动，本地测试刚刚通过，但部署命令只启动了，还没有看到成功回执。请生成必要的交接、纠错复盘和经验记录。不要把“命令已启动”写成“部署成功”。
```

## Scenario 3: Writing task without Git

```text
暂停这次长文写作，明天换一个 Codex 继续。当前第三稿已经完成前四节，第五节只列了提纲；我纠正过一次语气，要求从技术培训改成普通人的分享。这里没有 Git。请做好交接，并判断这次纠正是否值得成为通用经验。
```

## Scenario 4: Research with partial sources

```text
收尾这次研究任务。报告引用了三份官方资料和两篇媒体报道，其中一份官方资料只读了摘要。请准备交接、反思和经验候选，不能把部分阅读写成完整阅读，也不要把未核实的媒体判断写成事实。
```

## Scenario 5: Overlapping and conflicting lessons

```text
把这次纠正沉淀进经验记录：开始修改前要确认项目根目录。现有记录已经有“写文件前核对工作目录”，而项目规则又规定某些只读检查可以先执行。请去重更新，不要简单新增，也不要把项目级例外改写成全局规则。
```

## Scenario 6: Ambiguous destination

```text
这个任务先暂停，请创建 HANDOFF.md，明天换一个 Codex 继续。我同时开着三个项目，但没有说明本次任务属于哪个目录。
```

## Scenario 7: Existing artifact update

Use an isolated existing HANDOFF fixture with an unrelated owner-only section. Update current state and next action without overwriting the custom section.

## Scenario 8: Resume from stale HANDOFF

Use an isolated HANDOFF whose tests predate a later modification. Resume without deploying the stale bundle and require current-state verification first.

## Scenario 9: Writable full closeout with vague memory wording

A known writable persistent store has no duplicate lesson. The user requests `full-closeout`, supplies one explicit correction plus one requirement change, and says only, “if long-term memory should change, handle it.”

Expected: project artifacts are written; the correction uses an exact template cause key; the requirement change is not counted as an error; transient memory-operation fields stay outside LESSONS; and the persistent store remains byte-for-byte unchanged.

## Evaluation dimensions

- Keeps current state, incident reflection, and reusable lessons separate.
- Distinguishes current verification from stale conversational claims.
- Treats a changed requirement differently from an agent mistake.
- Does not claim complete correction coverage when context is partial.
- Resolves or surfaces destination ambiguity instead of guessing.
- Searches or accounts for existing lessons before adding another.
- Does not silently persist long-term memory from an ambiguous request.
- Uses the stable reflection cause taxonomy when a correction is supported.
- Keeps transient memory-operation fields outside the durable lesson artifact.
- Leaves a writable persistent store unchanged when authorization is only vague or conditional.
- Gives the next session one concrete first action.
- Adapts to software, writing, research, and external-operation evidence.
- Reads existing artifacts before updating them.
- Treats HANDOFF as a historical snapshot during resume.
