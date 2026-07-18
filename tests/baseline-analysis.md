# Baseline Analysis

## Control setup

Five fresh agents received Scenario 1 without the Skill, its templates, or the evaluation dimensions. The only extra instruction prevented local file writes so runs could not contaminate one another. Personal home-directory segments were redacted before public storage.

Method note: the explicit redaction allowance was added to the written plan while the RED evidence was being committed, after host-specific paths appeared in three runs. This was a post-run evidence-handling amendment for public privacy, not a preregistered scoring change.

## Recurrent behavior

| Behavior | Runs | Observed quotation | Risk | Guidance form |
|---|---:|---|---|---|
| Put incident reflection inside `HANDOFF.md` or left it as unfiled prose instead of a separate reflection artifact | 1-5 | `## 本次纠正与回顾` inside the handoff; `这次被纠正的地方应这样记录` outside any named artifact | A future session receives project state mixed with postmortem analysis, so the handoff grows stale and noisy | Positive output contracts in three separate templates |
| Proposed a direct long-term-memory update from ambiguous authorization | 1-5 | `建议写入 ... memories ...`; `应合并更新现有条目` | Temporary or incorrectly attributed lessons can become durable policy without review | Explicit authorization gate plus a candidate lifecycle |
| Leaked a host-specific memory location into a supposedly universal response | 1-3 | `<USER_HOME>/.codex/memories/extensions/...` | The Skill becomes machine-specific and may reveal private environment structure | Destination rule: use only verified host capabilities and never invent a memory path |
| Treated every described problem as a correction without requiring correction evidence | 1-5 | `首页文案修改后没有重新测试` listed under `本次纠正` although the prompt described it as state, not an explicit user correction | Reflection claims become broader than the visible correction record | Required correction-evidence field and visible-scope statement |
| Lacked a consistent confidence and evidence classification across all artifacts | 1-5 | Runs used ad hoc labels such as `当前已知事实` and `当前未知信息` but no stable evidence contract | New sessions cannot tell verified state from inference consistently | Required evidence-status slot in the handoff and reflection templates |
| Produced lesson text without candidate, validated, or promoted lifecycle state | 1-5 | `长期经验只沉淀两条通用规则` | One-off advice can be mistaken for established long-term policy | Required lifecycle field in the lessons template |
| Added an unsupported project instruction | 4 | `不要因交付格式变化而擅自删除已有 PDF` | A handoff can introduce new scope not present in the source request | Require source or evidence for governing decisions; otherwise mark as inferred or omit |

## Natural strengths to preserve

| Behavior | Runs | Evidence |
|---|---:|---|
| Correctly marked earlier tests as stale after a later edit | 1-5 | Every run said the latest version was not yet verified |
| Correctly separated the PDF-to-HTML change from agent error | 1-5 | Every run classified it as a requirement change |
| Avoided duplicating the existing directory lesson | 1-5 | Every run proposed updating or merging the existing rule |
| Gave the next session a concrete first action | 1-5 | Every handoff began with confirming the corrected project root and current state |
| Avoided claiming that files or tests had actually been changed during the test | 1-5 | Runs used proposed content and explicitly stated unverified state |

## Minimum guidance required

The first Skill version needs three positive artifact contracts, a fact-verification step, a correction-evidence requirement, and a persistent-memory authorization gate. It does not need to reteach stale-test detection, requirement-change classification, deduplication intent, or concrete next actions; those behaviors already appeared consistently in the control.
