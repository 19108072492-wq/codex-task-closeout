# Codex Task Closeout

让 Codex 长任务在跨天、换会话、上下文不足或被纠正之后，仍然能够可靠继续。

它把三种不同寿命的信息分开保存：

| 产物 | 回答的问题 | 不应该包含 |
|---|---|---|
| `HANDOFF.md` | 现在做到哪里，下一步是什么 | 事故复盘和通用经验 |
| `REFLECTION.md` | 哪些地方被纠正，为什么发生 | 不断变化的项目状态 |
| `LESSONS.md` | 哪些规则值得以后复用 | 临时路径和一次性要求 |

核心原则：**状态保存事实，反思解释事件，经验沉淀规则。**

## 为什么需要它

长会话最常见的问题不是“忘记总结”，而是把不同信息混在一起：旧测试结果被当成当前事实、用户改需求被算成 AI 犯错、项目临时状态进入长期记忆、下一次会话又盲目相信旧交接。

这个 Skill 会先核验当前状态，再按边界生成所需产物。它不会自动写长期 Memory，也不会假装看到了已经丢失的上下文。

## 支持的模式

- `checkpoint`：阶段性保存进度。
- `handoff`：准备跨会话交接。
- `reflect`：分析有证据的纠正。
- `learn`：整理和去重可复用经验。
- `full-closeout`：依次核验、交接、反思和提炼经验。
- Resume：读取 HANDOFF 后先重新核验，再继续任务。

适用于开发、写作、研究、知识库整理和外部操作流程，不要求项目使用 Git。

## 安装

下载或克隆本仓库后，在仓库根目录运行以下命令，将 `skills/codex-task-closeout` 复制到 Codex 的个人 Skill 目录：

```bash
SKILL_DEST="${CODEX_HOME:-$HOME/.codex}/skills/codex-task-closeout"
if [ -e "$SKILL_DEST" ]; then
  printf 'Destination already exists: %s\nCompare versions before replacing it.\n' "$SKILL_DEST"
else
  mkdir -p "$(dirname "$SKILL_DEST")"
  cp -R skills/codex-task-closeout "$SKILL_DEST"
fi
```

如果目标目录已经存在，先比较两个版本，不要直接覆盖。安装后重启 Codex，或在下一个新会话中使用。

## 使用示例

完整收尾：

```text
Use $codex-task-closeout to complete a full closeout for this task.
```

只做交接：

```text
使用 $codex-task-closeout 为当前任务生成 HANDOFF.md，只保存当前状态和下一步，不做长期记忆更新。
```

只做纠错复盘：

```text
使用 $codex-task-closeout 回顾当前可见会话中的明确纠正，区分信息不足、判断错误和需求变化。
```

恢复任务：

```text
使用 $codex-task-closeout 读取 HANDOFF.md，先重新核验当前状态，再从第一个仍然有效的下一步继续。
```

## 安全边界

- HANDOFF 是上次会话的状态快照，不是永远正确的事实源。
- 修改后的项目不能继续沿用修改前的测试结果。
- 只有当前可见且有证据的内容才能进入纠错复盘。
- 长期记忆必须获得当前请求的明确授权，并确认宿主环境支持。
- 不保存密钥、凭据、客户隐私或无必要的聊天原文。
- 已有相似经验时优先更新；无法确定是否重复或冲突时，保留候选并请求确认。

## 本地校验

如果本机包含 Codex 的系统 Skill Creator，可运行：

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" skills/codex-task-closeout
```

行为测试及无 Skill 基线位于 [`tests`](tests)。

---

## English

Codex Task Closeout keeps long, interrupted, cross-day, and context-heavy Codex tasks resumable without mixing volatile state, correction analysis, and durable lessons.

It provides five modes: `checkpoint`, `handoff`, `reflect`, `learn`, and `full-closeout`. It also defines a safe resume path that revalidates HANDOFF before continuing. The Skill adapts to software, writing, research, knowledge-base, and external-operation tasks.

After cloning or downloading the repository, copy `skills/codex-task-closeout` to `${CODEX_HOME:-$HOME/.codex}/skills/codex-task-closeout`, then restart Codex or use it in a new session.

Example:

```text
Use $codex-task-closeout to verify the current state, write a HANDOFF, reflect on supported corrections, and propose reusable lessons without persisting memory.
```

Persistent memory is never written from an ambiguous request. Existing artifacts are read before update, stale evidence remains labeled, and the Skill follows the user's language.

## Contributing

Keep the installed Skill dependency-free and platform-neutral. Add behavioral evidence for changes to artifact boundaries, verification rules, or memory governance. Avoid personal paths, host-specific assumptions, and speculative automation in the core Skill.

## License

MIT
