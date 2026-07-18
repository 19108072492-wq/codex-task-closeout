# Codex Task Closeout

[English](README.md) | [简体中文](README.zh-CN.md)

> **长任务，不必每次从头开始。**
>
> 让 Codex 的跨天、被打断或上下文密集任务，在换会话后仍可基于当前证据继续，而不把易变状态、纠错分析和可复用经验混成一份摘要。

`codex-task-closeout` 是一个开源 Codex Skill。它用三个边界清楚的 Markdown 产物，保存可恢复的状态、证据支持的纠错，以及经过重复项检查的经验候选。GitHub 仓库入口在本文末的仓库结构一节。

<p align="center">
  <img src="assets/marketing/01-poster-long-task.png" alt="Codex Task Closeout：长任务不必每次从头开始" width="720">
</p>

## 30 秒看懂

1. **收尾当前会话**：明确请求 `handoff` 或 `full-closeout`。
2. **分开保存**：状态进入 `HANDOFF`，明确纠错进入 `REFLECTION`，可复用规则候选进入 `LESSONS`。
3. **新会话恢复**：读取 `HANDOFF`，重新核验当前事实源，再执行第一个仍有效动作。

任务很长本身不会自动触发这个 Skill；需要用户明确请求暂停、交接、收尾、恢复或相应模式。

## 为什么一份总结不够

<table>
  <tr>
    <td width="50%"><img src="assets/marketing/02-card-problem.png" alt="长任务变乱的原因：跨天断档、状态过期、重复踩坑"></td>
    <td width="50%"><img src="assets/marketing/03-card-three-artifacts.png" alt="HANDOFF 保存进度，REFLECTION 解释错误，LESSONS 沉淀可复用方法"></td>
  </tr>
</table>

| 只有一份总结 | 使用分层收尾 |
|---|---|
| “测试通过，明天部署”可能掩盖测试已在后续改动前完成。 | `HANDOFF.md` 把旧测试标为 `Stale`，并给出先重测的下一步。 |
| 用户把 PDF 改为 HTML，容易被误记为一次错误。 | 需求变化与有证据的纠正分开记录。 |
| 临时目录、事件复盘和通用规则混在一起。 | 当前状态、纠错原因和可复用规则分别保存。 |

| 产物 | 作用 | 不应包含 |
|---|---|---|
| [`HANDOFF.md`](skills/codex-task-closeout/assets/HANDOFF.template.md) | 当前可恢复状态与一个具体下一步 | 事故诊断、泛化经验 |
| [`REFLECTION.md`](skills/codex-task-closeout/assets/REFLECTION.template.md) | 有证据的明确纠正及原因 | 不断变化的项目状态 |
| [`LESSONS.md`](skills/codex-task-closeout/assets/LESSONS.template.md) | 经过重复项检查的可复用规则与候选 | 临时路径、一次性要求、详细事故叙述 |

状态保存事实，反思解释事件，经验沉淀规则。

## 安装并确认生效

在终端克隆仓库并进入其根目录：

```bash
git clone https://github.com/xiaosi-1/codex-task-closeout.git
cd codex-task-closeout
```

再运行以下命令，把 Skill 复制到 Codex 的个人 Skill 目录：

```bash
SKILL_DEST="${CODEX_HOME:-$HOME/.codex}/skills/codex-task-closeout"
if [ -e "$SKILL_DEST" ]; then
  printf 'Destination already exists: %s\nCompare versions before replacing it.\n' "$SKILL_DEST"
else
  mkdir -p "$(dirname "$SKILL_DEST")"
  cp -R skills/codex-task-closeout "$SKILL_DEST"
fi
```

确认目标目录已包含 Skill：

```bash
test -f "$SKILL_DEST/SKILL.md" && printf 'Skill present: %s\n' "$SKILL_DEST"
```

已有目标目录不会被覆盖；请先比较版本，再决定是否替换。完成后重启 Codex，或打开一个新会话，并显式调用 `$codex-task-closeout`。

<p align="center">
  <img src="assets/marketing/05-card-install-use.png" alt="安装 Skill、调用 codex-task-closeout、在新会话读取 HANDOFF" width="720">
</p>

## 第一次使用

只交接当前任务：

```text
使用 $codex-task-closeout 为当前任务执行 handoff。
请核验当前状态，生成或更新 HANDOFF.md，只保存恢复任务需要的事实和下一步。
```

执行完整收尾：

```text
使用 $codex-task-closeout 为当前任务执行 full-closeout。
请核验当前证据，生成或更新 HANDOFF.md、REFLECTION.md 和 LESSONS.md；不要写入长期记忆。
```

在新会话安全恢复：

```text
使用 $codex-task-closeout 读取 HANDOFF.md。
先重新核验当前文件、仓库或外部状态，再从第一个仍然有效的下一步继续。
```

实际会生成或更新哪些文件，取决于请求的模式、可见证据、已确认的目标位置和写入权限。

## 模式与恢复

<p align="center">
  <img src="assets/marketing/04-card-modes-resume.png" alt="按需使用 checkpoint、handoff、reflect、learn 与 full-closeout，恢复前先核验" width="720">
</p>

| 需求 | 模式 | 输出 |
|---|---|---|
| 保存里程碑 | `checkpoint` | 轻量 HANDOFF 更新 |
| 暂停或换会话 | `handoff` | 完整 HANDOFF 快照 |
| 回顾明确纠正 | `reflect` | `REFLECTION.md` |
| 整理可复用方法 | `learn` | `LESSONS.md` 候选 |
| 完成一次收尾 | `full-closeout` | 核验、交接、复盘、经验整理 |
| 继续旧任务 | Resume | 重新核验 HANDOFF 后继续 |

只运行用户请求的模式。一次 `handoff` 不会自动授权纠错复盘、经验沉淀、长期记忆、部署或其他外部操作。

<details>
<summary>复制全部模式提示词</summary>

```text
使用 $codex-task-closeout 为当前任务执行 checkpoint，只更新当前 HANDOFF 状态，不执行纠错复盘、经验沉淀、长期记忆或外部操作。
```

```text
使用 $codex-task-closeout 为当前任务执行 handoff，只保存可恢复状态和下一步，不进行反思、经验沉淀、长期记忆或外部操作。
```

```text
使用 $codex-task-closeout 为当前任务执行 reflect，只记录有可见证据支持的明确纠正，不改动长期记忆或外部系统。
```

```text
使用 $codex-task-closeout 为当前任务执行 learn，只整理可复用经验候选，先检查去重，不写入长期记忆或外部系统。
```

```text
使用 $codex-task-closeout 为当前任务执行 full-closeout，核验后生成所需收尾产物；除非另有明确授权，不写长期记忆、不部署、不执行外部操作。
```

```text
使用 $codex-task-closeout 读取 HANDOFF.md，重新核验相关事实源后，只执行第一个仍然有效的下一步。
```

</details>

## 完整案例：今天收尾，明天继续

假设客户门户项目处于以下状态：工作区有未提交改动；测试曾经通过，但之后又修改了首页文案；部署命令已经启动，却没有终态成功回执；最终交付从 PDF 改为 HTML 是需求变化，不是错误。

今天可以这样请求完整收尾：

```text
使用 $codex-task-closeout 为 /path/to/client-portal 执行 full-closeout。
请核验当前工作区、测试和部署回执；不要把旧测试结果或已启动的部署当成当前成功。把 PDF 改为 HTML 记录为需求变化，不要当成错误；除收尾产物外，不执行部署或其他外部操作。
```

简化示例，实际内容取决于可见证据：

```markdown
# HANDOFF

### Verified
- 首页文案已经修改。

### Unverified
- 部署是否成功：没有终态成功回执。

### Stale
- “测试通过”发生在首页文案修改之前。

## Next action
- 在当前代码状态下重新运行相关测试。
```

```markdown
# Correction Reflection

> 边界：诊断有证据支持的纠正事件。不要保存不断变化的项目状态，也不要把规则直接提升为长期记忆。

- Review scope: 上述可见的客户门户事实与 full-closeout 提示词。
- Missing or compacted context: 没有可用的会话记录同时展示此前的 Codex 行为和用户的明确纠正。

## Correction entries
- 当前可见场景没有证据充分的纠正条目。

## Requirement changes, not errors
- 最终交付格式从 PDF 改为 HTML。

## No supported correction found
- 当前可见场景未同时提供此前的 Codex 行为和用户的明确纠正，因此不虚构纠正条目。
```

```markdown
# Reusable Lessons

### 异步操作以终态回执判断成功
- Lifecycle: candidate
- Deduplication decision: possible overlap
- Verification method: 检查终态回执与远端状态。
```

明天恢复时请求：

```text
使用 $codex-task-closeout 读取 /path/to/client-portal/HANDOFF.md。
先重新核验当前代码、测试和部署状态，再从第一个仍然有效的下一步继续。
```

这里第一个有效动作是重新测试，而不是部署那个已过期构建。

## 适用场景与边界

<p align="center">
  <img src="assets/marketing/06-card-scenarios-safety.png" alt="适用于开发、写作、研究、知识库和外部操作，同时不虚构、不静默写记忆" width="720">
</p>

### 无 Git 写作

检查最新稿、章节进度、语气和交付格式；推荐使用 `handoff`，若存在明确纠正证据则使用 `handoff + reflect`。

```text
使用 $codex-task-closeout 为当前写作任务执行 handoff，记录最新稿、章节进度、语气和交付格式；如有明确纠正证据，再执行 reflect。
```

边界：没有 Git 不影响交接，但未见明确纠正证据时不应编造 `REFLECTION`。

### 部分来源研究

检查来源权威性、实际阅读覆盖与主张核验；推荐使用 `full-closeout`。

```text
使用 $codex-task-closeout 为当前研究执行 full-closeout，区分来源权威性与实际阅读覆盖，并标出未核验主张。
```

边界：只读摘要的官方资料不能写成完整阅读，媒体判断应保留归属并标为未核验。

### 知识库整理（契约支持）

检查已处理范围、目标位置、链接和治理更新；推荐使用 `handoff`。

```text
使用 $codex-task-closeout 为当前知识库整理执行 handoff，记录已处理范围、目标位置、链接、治理更新和一个下一步。
```

边界：只保存恢复所需的可见范围与位置，不把未经核验的归档或治理状态当作事实。

### 外部操作无终态回执

检查提交状态、回执、权限和审批；推荐使用 `handoff`。

```text
使用 $codex-task-closeout 为当前外部操作执行 handoff，记录提交状态、回执、权限和审批；不要重试、发布或撤回。
```

边界：没有终态回执不代表成功，交接也不授权重试、发布或撤回。

## 三个文件实际长什么样

完整字段分别见 [HANDOFF 官方模板](skills/codex-task-closeout/assets/HANDOFF.template.md)、[REFLECTION 官方模板](skills/codex-task-closeout/assets/REFLECTION.template.md) 和 [LESSONS 官方模板](skills/codex-task-closeout/assets/LESSONS.template.md)。以下均为简化形状。

### HANDOFF：事实分类加一个下一步

```markdown
### Verified
- 当前文件已检查。

### Inferred
- 下一个改动可能只影响首页。

### Unverified
- 远端部署状态尚未确认。

### Stale
- 旧测试发生在后续修改之前。

## Next action
- 在当前代码状态下运行相关测试。
```

### REFLECTION：原因分类与需求变化分开

```markdown
# Correction Reflection

- Review scope: 仅限本简化产物形状示例。
- Missing or compacted context: 没有可用的会话记录同时展示此前的 Codex 行为和用户的明确纠正。

## Correction entries
- 没有证据支持的纠正条目。

## Requirement changes, not errors
- 未展示需求变化。

## No supported correction found
- 本示例未同时展示此前的 Codex 行为和用户的明确纠正，因此不虚构纠正条目。
```

没有可见的明确纠正证据时，应写明未找到支持的纠正，而不是补写原因。

### LESSONS：候选规则必须可核验、经过重复项检查

```markdown
### 异步操作以终态回执判断成功
- Lifecycle: candidate
- Pre-action check: 检查现有经验记录是否已有语义相同规则。
- Verification method: 检查终态回执与远端状态。
- Deduplication decision: possible overlap
```

## 文件写到哪里

目标位置按以下顺序确定：

```text
明确的用户路径 → 已核实的项目根目录 → 明确为任务根目录的当前目录
```

若目标位置存在实质性歧义，Skill 会先提问；更新前会读取已有产物；文件不可用时，会返回提议内容并明确标示“未写入”。

## 工作流程

```mermaid
flowchart LR
    A[检查当前证据] --> B[标记 Verified / Inferred / Unverified / Stale]
    B --> C[HANDOFF\n当前状态与下一步]
    B --> D[REFLECTION\n有证据的纠错]
    B --> E[LESSONS\n经过重复项检查的规则与候选]
    E --> F{明确授权 + 已确认目标\n+宿主支持与权限?}
    F -- 是 --> G[可持久化长期记忆]
    F -- 否 --> H[保留提案，不写长期记忆]
    C --> I[Resume：重新核验后继续]
```

## 安全边界

- `HANDOFF` 是历史快照，不是永远正确的事实源；后续改动会让旧测试、构建或部署结论过期。
- 所有重要主张会区分 `Verified`、`Inferred`、`Unverified` 与 `Stale`，并记录已检查和未检查的内容。
- 只有同时具备先前上下文与用户明确纠正、拒绝或重定向的可见证据，才记录为纠错；需求变化单列，不算错误。
- 不复制密钥、凭据、客户私密数据或无必要的聊天原文。
- 新建文件前会先确定目标位置；已有产物先读取再更新，避免盲目追加或覆盖。
- 持久化长期记忆需要直接指令或对展示提案的确认、已确认的目标，以及宿主支持和权限。条件性或模糊措辞只产生提案。

## 测试与证据

仓库中的测试材料记录的是可审阅的行为评估与隔离夹具，不是对所有未来模型运行的保证：

- [`tests/receipts/quick-validate.txt`](tests/receipts/quick-validate.txt) 记录 Skill Creator 的 `quick_validate.py` 校验结果。
- [`tests/acceptance/analysis.md`](tests/acceptance/analysis.md) 覆盖目的地不明确、更新现有产物和从过期 HANDOFF 恢复。
- [`tests/correction-evidence/analysis.md`](tests/correction-evidence/analysis.md) 检查纠错证据、需求变化和原因分类。
- [`tests/current-contract/analysis.md`](tests/current-contract/analysis.md) 覆盖真正可写夹具中的长期记忆授权门禁：条件性请求保留为提案，记忆夹具保持不变。
- [`tests/variation-analysis.md`](tests/variation-analysis.md) 记录软件、无 Git 写作、部分来源研究与经验去重的隔离场景结果。
- [`tests/HISTORY_SANITIZATION.md`](tests/HISTORY_SANITIZATION.md) 说明公开历史的隐私清理范围。

本地若包含 Codex 的系统 Skill Creator，可运行：

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" skills/codex-task-closeout
```

## 仓库结构

```text
.
├── README.md                                  # English page
├── README.zh-CN.md                            # 本页
├── docs/launch-post.zh-CN.md                  # 中文发布长文
├── skills/codex-task-closeout/SKILL.md        # Skill 行为契约
├── skills/codex-task-closeout/assets/         # 三种产物模板
├── tests/                                     # 行为评估、夹具与分析
└── LICENSE                                    # MIT License
```

入口：[英文 README](README.md) · [中文发布长文](docs/launch-post.zh-CN.md) · [Skill](skills/codex-task-closeout/SKILL.md) · [测试](tests) · [许可证](LICENSE)

## 常见问题

### 是否每次生成三个文件？

不会。`checkpoint` 和 `handoff` 只处理 HANDOFF；`reflect` 只处理 REFLECTION；`learn` 只处理 LESSONS 候选；`full-closeout` 才按已核验的证据依次处理所需产物。

### 文件会写到哪里？

按“明确的用户路径 → 已核实的项目根目录 → 明确为任务根目录的当前目录”确定；若仍存在实质性歧义，会先提问。

### 会覆盖已有 HANDOFF 吗？

不会盲目覆盖。更新前会先读取已有产物，更新当前快照并保留无关的既有内容。

### 长任务会自动触发吗？

不会。即使任务很长，也需要用户明确请求暂停、交接、收尾、恢复或某个模式。

### 看不到完整会话还能完整复盘吗？

不能。Skill 会说明可见审阅范围和缺失或压缩的上下文，不会把不完整记录说成完整复盘。

### 会自动写长期记忆吗？

不会。模糊或条件性的记忆措辞只能形成提案；要写入还必须有直接授权或确认、已确认的目标、宿主支持和权限。

## 贡献

欢迎通过 Issue 报告边界不清、证据不足或文档与行为不一致的问题。提交改动时，请保持安装后的 Skill 无运行时依赖、平台中立；凡涉及产物边界、核验规则或记忆治理的调整，都请补充可审阅的行为证据。

## 许可证

[MIT](LICENSE)
