# README Usage Guide Expansion Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Turn both GitHub READMEs into synchronized tutorial-first guides with a complete cross-session example, four compact use cases, copyable prompts, artifact samples, and the existing six-image visual story.

**Architecture:** Keep `README.zh-CN.md` and `README.md` as equivalent standalone entry pages. Each page uses a beginner tutorial layer first and a developer reference layer second; all capability claims come from `skills/codex-task-closeout/SKILL.md` or documented behavioral fixtures. Reuse only the six canonical PNGs under `assets/marketing/`.

**Tech Stack:** GitHub-flavored Markdown, HTML image/table markup supported by GitHub, Mermaid, shell-based validation, Skill Creator `quick_validate.py`.

## Global Constraints

- Do not modify `skills/codex-task-closeout/SKILL.md`, its templates, or any test fixture.
- Do not add, regenerate, resize, or replace image files.
- Keep English and Chinese pages structurally and factually equivalent.
- Keep the installation flow non-destructive: an existing destination stops the copy and requests version comparison.
- Do not claim complete context capture, automatic error discovery, automatic memory persistence, direct execution of stale HANDOFF state, or universal production testing.
- Knowledge-base and broad external-operation cases are contract-supported; do not describe them as independently end-to-end tested.
- Use repository-relative links and paths in published Markdown.
- Every material claim must be supportable from the Skill contract or `tests/` evidence.

---

### Task 1: Expand the Chinese README into a tutorial-first guide

**Files:**
- Modify: `README.zh-CN.md`
- Reference: `skills/codex-task-closeout/SKILL.md`
- Reference: `skills/codex-task-closeout/assets/HANDOFF.template.md`
- Reference: `skills/codex-task-closeout/assets/REFLECTION.template.md`
- Reference: `skills/codex-task-closeout/assets/LESSONS.template.md`
- Reference: `tests/scenarios.md`
- Reference: `tests/acceptance/analysis.md`
- Reference: `tests/variation-analysis.md`

**Interfaces:**
- Consumes: the current Skill contract, six canonical image paths, and test-backed scenario facts.
- Produces: the canonical Chinese information architecture and terminology that Task 2 mirrors in English.

- [ ] **Step 1: Preserve the existing hero and add a 30-second mental model**

Keep the title, language switcher, value statement, and `01-poster-long-task.png`. Immediately after the poster add `## 30 秒看懂` with this three-step meaning:

1. 收尾当前会话：明确请求 `handoff` 或 `full-closeout`。
2. 分开保存：状态进入 HANDOFF，明确纠错进入 REFLECTION，可复用规则候选进入 LESSONS。
3. 新会话恢复：读取 HANDOFF，重新核验当前事实源，再执行第一个仍有效动作。

Add one sentence that the Skill does not automatically trigger merely because a task is long.

- [ ] **Step 2: Rebuild the problem and three-artifact explanation as one visual section**

Create `## 为什么一份总结不够` and place `02-card-problem.png` and `03-card-three-artifacts.png` in a two-column HTML table. Retain the before/after table and the three-artifact boundary table, but remove duplicated prose. End with:

```text
状态保存事实，反思解释事件，经验沉淀规则。
```

- [ ] **Step 3: Expand installation into a verifiable, non-overwriting flow**

Create `## 安装并确认生效` and include these exact stages:

```bash
git clone https://github.com/xiaosi-1/codex-task-closeout.git
cd codex-task-closeout
```

Retain the existing `SKILL_DEST` copy guard. Follow it with:

```bash
test -f "$SKILL_DEST/SKILL.md" && printf 'Skill present: %s\n' "$SKILL_DEST"
```

Explain that an existing destination is not overwritten, and that the user should compare versions before replacing it. Tell the reader to restart Codex or open a new session and explicitly invoke `$codex-task-closeout`. Place `05-card-install-use.png` after the steps.

- [ ] **Step 4: Add a first-use section with three copyable requests**

Create `## 第一次使用` with these flows:

```text
使用 $codex-task-closeout 为当前任务执行 handoff。
请核验当前状态，生成或更新 HANDOFF.md，只保存恢复任务需要的事实和下一步。
```

```text
使用 $codex-task-closeout 为当前任务执行 full-closeout。
请核验当前证据，生成或更新 HANDOFF.md、REFLECTION.md 和 LESSONS.md；不要写入长期记忆。
```

```text
使用 $codex-task-closeout 读取 HANDOFF.md。
先重新核验当前文件、仓库或外部状态，再从第一个仍然有效的下一步继续。
```

State that actual files depend on the requested mode, visible evidence, confirmed destination, and write access.

- [ ] **Step 5: Expand the mode guide**

Place `04-card-modes-resume.png`, then retain a table with `checkpoint`, `handoff`, `reflect`, `learn`, `full-closeout`, and Resume. Add a `<details>` block named `复制全部模式提示词` containing one short copyable prompt per mode. The prompts must not imply that handoff authorizes reflection, learning, persistent memory, deployment, or other external actions.

- [ ] **Step 6: Add the complete cross-session software example**

Create `## 完整案例：今天收尾，明天继续`. Include:

- Dirty worktree.
- Tests passed before a later homepage-copy edit.
- Deployment started but has no terminal success receipt.
- PDF changed to HTML as a requirement change, not an error.

Add a full-closeout prompt that includes an explicit project path placeholder `/path/to/client-portal` and forbids treating old tests or a started deployment as current success.

Show compact examples labelled `简化示例，实际内容取决于可见证据`:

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

## Requirement changes, not errors
- 最终交付格式从 PDF 改为 HTML。
```

```markdown
# Reusable Lessons

### 异步操作以终态回执判断成功
- Lifecycle: candidate
- Deduplication decision: possible overlap
- Verification method: 检查终态回执与远端状态。
```

Add the Resume request and explain that the first valid action is retesting, not deploying the stale build.

- [ ] **Step 7: Add four compact use cases and the scenario image**

Place `06-card-scenarios-safety.png`. Add four subsections or a compact table:

1. 无 Git 写作：latest draft, section progress, tone, delivery format; recommended modes `handoff` or `handoff + reflect` when explicit correction evidence exists.
2. 部分来源研究：source authority, actual reading coverage, claim verification; recommended `full-closeout`.
3. 知识库整理：processed range, destinations, links, governance updates; recommended `handoff`; label as contract-supported.
4. 外部操作无终态回执：submission state, receipts, permissions, approvals; recommended `handoff`; no authorization to retry, publish, or withdraw.

Give each case one short copyable prompt and one boundary sentence.

- [ ] **Step 8: Show the three artifact shapes and file-update rules**

Create `## 三个文件实际长什么样` with short examples of:

- HANDOFF evidence classes and one next action.
- REFLECTION exact cause-category field and requirement-change separation.
- LESSONS lifecycle, pre-action check, verification method, and deduplication decision.

Link each example to its official template. Add `## 文件写到哪里` with this destination order:

```text
明确的用户路径 → 已核实的项目根目录 → 明确为任务根目录的当前目录
```

Explain: material ambiguity causes a question; existing artifacts are read before update; unavailable files result in proposed content with an explicit not-written status.

- [ ] **Step 9: Consolidate developer reference sections**

Retain the Mermaid workflow, safety boundaries, tested behavior, repository structure, contribution, and license content. Expand FAQ with exact answers to:

- 是否每次生成三个文件？
- 文件会写到哪里？
- 会覆盖已有 HANDOFF 吗？
- 长任务会自动触发吗？
- 看不到完整会话还能完整复盘吗？
- 会自动写长期记忆吗？

Remove any duplicated FAQ already answered by these entries.

- [ ] **Step 10: Verify the Chinese page before review**

Run:

```bash
git diff --check -- README.zh-CN.md
for n in 01 02 03 04 05 06; do
  test "$(rg -c "assets/marketing/${n}-[^\" ]+\\.png" README.zh-CN.md)" -eq 1
done
rg -n '^## ' README.zh-CN.md
```

Expected: exit code 0; each canonical image is referenced exactly once; the heading list follows the design order.

- [ ] **Step 11: Commit the Chinese guide**

```bash
git add README.zh-CN.md
git commit -m "docs: add detailed Chinese usage guide"
```

---

### Task 2: Mirror the guide in English without relying on Chinese images

**Files:**
- Modify: `README.md`
- Reference: `README.zh-CN.md`
- Reference: `skills/codex-task-closeout/SKILL.md`

**Interfaces:**
- Consumes: the approved Chinese structure and all canonical terminology from Task 1.
- Produces: a standalone English guide with equivalent facts, prompts, examples, and developer reference.

- [ ] **Step 1: Reproduce the same information architecture in English**

Use matching sections: `30-second overview`, `Why one summary is not enough`, `Install and verify`, `First use`, `Choose a mode`, `Complete example`, `More use cases`, `What the files look like`, `Where files are written`, `How it works`, `Safety boundaries`, `Tested behavior`, `FAQ`, `Repository structure`, `Contributing`, and `License`.

Do not translate mechanically where natural English differs, but keep every capability, limitation, prompt intent, and example outcome equivalent.

- [ ] **Step 2: Mirror image placement and add English context**

Reference each canonical image exactly once in the same semantic location. Add a one-sentence English caption after each Chinese image group so the page remains complete for readers who cannot read the image text. The captions must not introduce capabilities absent from the prose.

- [ ] **Step 3: Mirror install and prompt examples**

Use the same clone URL, guarded copy command, `test -f` verification, and restart/new-session guidance. Provide English prompts for handoff, full closeout, Resume, and all six modes. Preserve the literal Skill name `$codex-task-closeout` and output filenames.

- [ ] **Step 4: Mirror the complete and compact use cases**

Recreate the same software facts, artifact snippets, Resume conclusion, and four compact cases. Preserve these distinctions:

- old tests are `Stale` after later changes;
- deployment started is not deployment succeeded;
- PDF to HTML is a requirement change;
- Git is not required for writing tasks;
- summary-only reading is not full-source review;
- knowledge-base and broad external-operation support must not be overstated as universal production testing.

- [ ] **Step 5: Mirror developer rules and FAQ**

Ensure the destination order, read-before-update behavior, proposal-only fallback, correction evidence threshold, and persistent-memory authorization remain equivalent. Keep links to the same templates and test evidence.

- [ ] **Step 6: Verify bilingual parity and the English page**

Run:

```bash
git diff --check -- README.md README.zh-CN.md
for readme_file in README.md README.zh-CN.md; do
  for n in 01 02 03 04 05 06; do
    test "$(rg -c "assets/marketing/${n}-[^\" ]+\\.png" "$readme_file")" -eq 1
  done
done
extract_top_level_h2() {
  awk '
    /^```/ { in_fence = !in_fence; next }
    !in_fence && /^## / { print substr($0, 4) }
  ' "$1"
}
english_h2=$(extract_top_level_h2 README.md)
chinese_h2=$(extract_top_level_h2 README.zh-CN.md)
test "$(printf '%s\n' "$english_h2" | wc -l | tr -d ' ')" -eq "$(printf '%s\n' "$chinese_h2" | wc -l | tr -d ' ')"
english_faq_position=$(printf '%s\n' "$english_h2" | rg -n '^FAQ$' | cut -d: -f1)
english_repository_position=$(printf '%s\n' "$english_h2" | rg -n '^Repository structure$' | cut -d: -f1)
chinese_faq_position=$(printf '%s\n' "$chinese_h2" | rg -n '^常见问题$' | cut -d: -f1)
chinese_repository_position=$(printf '%s\n' "$chinese_h2" | rg -n '^仓库结构$' | cut -d: -f1)
test "$english_faq_position" -lt "$english_repository_position"
test "$chinese_faq_position" -lt "$chinese_repository_position"
```

Expected: exit code 0; six images per page; equal fence-aware top-level section counts; FAQ precedes Repository structure in both languages.

- [ ] **Step 7: Commit the English guide**

```bash
git add README.md
git commit -m "docs: add detailed English usage guide"
```

---

### Task 3: Run release QA, update the draft PR, and push

**Files:**
- Verify: `README.md`
- Verify: `README.zh-CN.md`
- Verify: `assets/marketing/01-poster-long-task.png`
- Verify: `assets/marketing/02-card-problem.png`
- Verify: `assets/marketing/03-card-three-artifacts.png`
- Verify: `assets/marketing/04-card-modes-resume.png`
- Verify: `assets/marketing/05-card-install-use.png`
- Verify: `assets/marketing/06-card-scenarios-safety.png`
- Update external state: GitHub draft PR `#1`

**Interfaces:**
- Consumes: both completed READMEs and the existing draft PR.
- Produces: verified remote branch and updated PR description.

- [ ] **Step 1: Run content and package validation**

```bash
git diff --check origin/agent/open-source-marketing..HEAD
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" skills/codex-task-closeout
test "$(find assets/marketing -maxdepth 1 -type f -name '*.png' | wc -l | tr -d ' ')" -eq 6
```

Expected: no whitespace errors; `Skill is valid!`; exactly six canonical top-level marketing PNGs.

- [ ] **Step 2: Validate required README content and local targets**

```bash
for readme_file in README.md README.zh-CN.md; do
  rg -q 'git clone https://github.com/xiaosi-1/codex-task-closeout.git' "$readme_file"
  rg -q '\$codex-task-closeout' "$readme_file"
  rg -q 'HANDOFF.md' "$readme_file"
  rg -q 'REFLECTION.md' "$readme_file"
  rg -q 'LESSONS.md' "$readme_file"
  while read image_path; do test -s "$image_path"; done < <(rg -o 'assets/marketing/0[1-6]-[^" ]+\.png' "$readme_file")
done
```

Expected: exit code 0; install, invocation, artifacts, and image targets are present in both pages.

- [ ] **Step 3: Scan the release diff for private or unsupported material**

```bash
path_sep='/'
users_segment='Users'
volumes_segment='Volumes'
user_path_component='[^/[:space:]]+'
volume_path_component='[^/]+'
user_path_pattern="${path_sep}${users_segment}${path_sep}${user_path_component}${path_sep}"
volume_path_pattern="${path_sep}${volumes_segment}${path_sep}${volume_path_component}${path_sep}"
rollout_root='rollout_''summaries'
generated_image_root='generated_''images'
github_token_prefix='gh''o_'
openai_token_prefix='s''k-'
rollout_pattern="${rollout_root}${path_sep}"
generated_image_pattern="${generated_image_root}"
github_token_pattern="${github_token_prefix}[A-Za-z0-9]+"
openai_token_pattern="${openai_token_prefix}[A-Za-z0-9]{20,}"
private_pattern="(${user_path_pattern}|${volume_path_pattern}|${rollout_pattern}|${generated_image_pattern}|${github_token_pattern}|${openai_token_pattern})"
private_hits=$(rg -n "$private_pattern" README.md README.zh-CN.md docs/superpowers/specs docs/superpowers/plans | rg -v '^[^:]+:[0-9]+:(private_hits=.*)?rg -n ' || true)
test -z "$private_hits"

sentinel_user_path="${path_sep}${users_segment}${path_sep}other${path_sep}project"
sentinel_volume_path="${path_sep}${volumes_segment}${path_sep}sentinel volume${path_sep}project"
sentinel_rollout="${rollout_root}${path_sep}sentinel.jsonl"
sentinel_generated_image="${generated_image_root}${path_sep}sentinel.png"
sentinel_github_token="${github_token_prefix}Sentinel123"
sentinel_openai_token="${openai_token_prefix}Abcdefghijklmnopqrst"
sentinel_match_count=$(printf '%s\n' "$sentinel_user_path" "$sentinel_volume_path" "$sentinel_rollout" "$sentinel_generated_image" "$sentinel_github_token" "$sentinel_openai_token" | rg -c "$private_pattern")
test "$sentinel_match_count" -eq 6
```

Expected: exit code 0, no private-material output, and six positive sentinel matches.

- [ ] **Step 4: Request independent read-only review**

Reviewer checks: beginner flow, bilingual parity, all case claims, six image references, non-overwriting install behavior, no duplicated or unsupported capability claims, and no unrelated diff. Resolve only concrete blockers.

- [ ] **Step 5: Push the branch**

```bash
git status -sb
git push -u origin "$(git branch --show-current)"
```

Expected: clean worktree and a successful update of `origin/agent/open-source-marketing`.

- [ ] **Step 6: Update and verify draft PR #1**

Update the PR body to mention the tutorial-first bilingual guide, complete cross-session example, four compact use cases, artifact snippets, mode prompts, image layout, and validation results. Keep the PR as a draft unless the user explicitly requests ready-for-review status.

Verify:

```bash
gh pr view 1 --json url,isDraft,state,headRefOid
test "$(git rev-parse HEAD)" = "$(git rev-parse origin/agent/open-source-marketing)"
```

Expected: PR open, draft `true`, and local/remote/PR head aligned.
