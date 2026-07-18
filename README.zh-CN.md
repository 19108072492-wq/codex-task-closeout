# Codex Task Closeout

[English](README.md) | [简体中文](README.zh-CN.md)

> **长任务，不必每次从头开始。**
>
> 让 Codex 的跨天、被打断或上下文密集任务，在换会话后仍可基于当前证据继续，而不把易变状态、纠错分析和可复用经验混成一份摘要。

`codex-task-closeout` 是一个开源 Codex Skill。它用三个边界清楚的 Markdown 产物，保存可恢复的状态、证据支持的纠错，以及去重后的经验候选。GitHub 仓库入口在本文末的仓库结构一节。

<p align="center">
  <img src="assets/marketing/01-poster-long-task.png" alt="Codex Task Closeout：长任务不必每次从头开始" width="720">
</p>

## 为什么需要它

长任务最容易丢失的不是一段文字，而是可恢复上下文：旧测试结果可能被当成当前事实，用户的需求变化可能和错误混在一起，临时项目状态也可能被写进长期记忆。

这个 Skill 先检查当前能看到的证据，再按边界生成所需产物。它不会假装看到了已经丢失的上下文；对于长期记忆，模糊或条件性的说法只允许形成提案，不能静默写入。

<p align="center">
  <img src="assets/marketing/02-card-problem.png" alt="长任务变乱的原因：跨天断档、状态过期、重复踩坑" width="720">
</p>

## 使用前后

| 只有一份总结 | 使用分层收尾 |
|---|---|
| “测试通过，明天部署”可能掩盖测试已在后续改动前完成。 | `HANDOFF.md` 把旧测试标为 `Stale`，并给出先重测的下一步。 |
| 用户把 PDF 改为 HTML，容易被误记为一次错误。 | 需求变化与有证据的纠正分开记录。 |
| 临时目录、事件复盘和通用规则混在一起。 | 当前状态、纠错原因和可复用规则分别保存。 |

## 三种产物，三条边界

| 产物 | 作用 | 不应包含 |
|---|---|---|
| [`HANDOFF.md`](skills/codex-task-closeout/assets/HANDOFF.template.md) | 当前可恢复状态与一个具体下一步 | 事故诊断、泛化经验 |
| [`REFLECTION.md`](skills/codex-task-closeout/assets/REFLECTION.template.md) | 有证据的明确纠正及原因 | 不断变化的项目状态 |
| [`LESSONS.md`](skills/codex-task-closeout/assets/LESSONS.template.md) | 去重后的可复用规则与候选 | 临时路径、一次性要求、详细事故叙述 |

核心原则：**状态保存事实，反思解释事件，经验沉淀规则。**

<p align="center">
  <img src="assets/marketing/03-card-three-artifacts.png" alt="HANDOFF 保存进度，REFLECTION 解释错误，LESSONS 沉淀可复用方法" width="720">
</p>

## 快速开始

### 1. 安装

下载或克隆仓库后，在仓库根目录运行以下命令，把 Skill 复制到 Codex 的个人 Skill 目录：

```bash
SKILL_DEST="${CODEX_HOME:-$HOME/.codex}/skills/codex-task-closeout"
if [ -e "$SKILL_DEST" ]; then
  printf 'Destination already exists: %s\nCompare versions before replacing it.\n' "$SKILL_DEST"
else
  mkdir -p "$(dirname "$SKILL_DEST")"
  cp -R skills/codex-task-closeout "$SKILL_DEST"
fi
```

目标已经存在时，请先比较版本，不要直接覆盖。安装后重启 Codex，或在下一个新会话中使用。

### 2. 收尾或交接

完整收尾：

```text
Use $codex-task-closeout to complete a full closeout for this task.
```

只做交接：

```text
使用 $codex-task-closeout 为当前任务生成 HANDOFF.md，只保存当前状态和下一步，不做长期记忆更新。
```

### 3. 安全恢复

```text
使用 $codex-task-closeout 读取 HANDOFF.md，先重新核验当前状态，再从第一个仍然有效的下一步继续。
```

Resume 会把 HANDOFF 当成上次会话的快照：先重查相关文件、仓库或外部系统，标出冲突或过期主张，再继续。

<p align="center">
  <img src="assets/marketing/05-card-install-use.png" alt="安装 Skill、调用 codex-task-closeout、在新会话读取 HANDOFF" width="720">
</p>

## 模式

| 需求 | 模式 | 输出 |
|---|---|---|
| 保存里程碑 | `checkpoint` | 轻量 HANDOFF 更新 |
| 暂停或换会话 | `handoff` | 完整 HANDOFF 快照 |
| 回顾明确纠正 | `reflect` | `REFLECTION.md` |
| 整理可复用方法 | `learn` | `LESSONS.md` 候选 |
| 完成一次收尾 | `full-closeout` | 核验、交接、复盘、经验整理 |
| 继续旧任务 | Resume | 重新核验 HANDOFF 后继续 |

只运行用户请求的模式。一次 handoff 不会自动授权纠错复盘或长期记忆变更。

<p align="center">
  <img src="assets/marketing/04-card-modes-resume.png" alt="按需使用 checkpoint、handoff、reflect、learn 与 full-closeout，恢复前先核验" width="720">
</p>

## 适用场景

- **软件开发**：核对文件、仓库状态、测试、构建和部署回执。
- **写作**：核对最新稿、修订状态与交付格式。
- **研究**：核对已审阅来源、证据强度与未解决主张。
- **知识库整理**：核对处理范围、目标位置、链接和治理更新。
- **外部操作**：核对提交状态、回执、权限与审批。

普通的短任务，如果不需要交接、反思或经验提炼，**不需要**使用这个 Skill。

<p align="center">
  <img src="assets/marketing/06-card-scenarios-safety.png" alt="适用于开发、写作、研究、知识库和外部操作，同时不虚构、不静默写记忆" width="720">
</p>

## 工作流程

```mermaid
flowchart LR
    A[检查当前证据] --> B[标记 Verified / Inferred / Unverified / Stale]
    B --> C[HANDOFF\n当前状态与下一步]
    B --> D[REFLECTION\n有证据的纠错]
    B --> E[LESSONS\n去重的规则与候选]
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

### 它会自动写长期记忆吗？

不会。模糊或条件性的记忆措辞只能形成提案。要写入，还必须有直接授权或确认、已确认的目标、宿主支持和权限。

### 没有 Git 的写作任务能用吗？

可以。写作适配器检查最新稿、修订状态和交付格式；Git 不是前提。

### Resume 为什么不直接照着 HANDOFF 做？

因为 HANDOFF 是旧会话快照。文件、测试、权限或外部提交状态都可能已变化；先重查才能找出第一个仍然有效的下一步。

### 什么时候不需要它？

普通短任务若没有交接、反思或经验提炼的需要，直接完成任务即可。

## 贡献

欢迎通过 Issue 报告边界不清、证据不足或文档与行为不一致的问题。提交改动时，请保持安装后的 Skill 无运行时依赖、平台中立；凡涉及产物边界、核验规则或记忆治理的调整，都请补充可审阅的行为证据。

## 许可证

[MIT](LICENSE)
