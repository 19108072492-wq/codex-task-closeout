# codex-task-closeout Xiaohongshu Promotion Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Create and publish a Chinese Xiaohongshu-ready promotional post for `codex-task-closeout` using the six existing marketing images.

**Architecture:** Keep the deliverable in one Markdown source of truth that separates publishable copy from operator notes. Reuse the existing image set in its current order, and validate platform tone, repository facts, asset paths, and privacy boundaries before pushing the branch.

**Tech Stack:** Markdown, existing PNG assets, Git, GitHub CLI.

## Global Constraints

- Follow `docs/superpowers/specs/2026-07-18-xiaohongshu-promotion-design.md`.
- Do not generate, modify, crop, watermark, or replace the six existing marketing PNGs.
- Use a pain-first, first-person Xiaohongshu voice instead of README or product-manual prose.
- Do not invent usage numbers, Star counts, performance multipliers, testimonials, or guarantees.
- Keep the three artifact boundaries accurate: state in `HANDOFF.md`, evidence-backed corrections in `REFLECTION.md`, reusable rules and candidates checked for duplicates in `LESSONS.md`.
- Use `https://github.com/xiaosi-1/codex-task-closeout` as the only repository URL.
- Do not claim persistent memory writes happen without direct authorization, a confirmed target, and host support.
- Do not include local absolute paths, memory citations, rollout identifiers, private data, or credentials in the public deliverable.

---

### Task 1: Write the publish-ready Xiaohongshu post

**Files:**
- Create: `docs/xiaohongshu-launch-post.zh-CN.md`
- Reference: `docs/superpowers/specs/2026-07-18-xiaohongshu-promotion-design.md`
- Reference: `docs/launch-post.zh-CN.md`
- Reference: `assets/marketing/source.md`
- Reference: `assets/marketing/01-poster-long-task.png`
- Reference: `assets/marketing/02-card-problem.png`
- Reference: `assets/marketing/03-card-three-artifacts.png`
- Reference: `assets/marketing/04-card-modes-resume.png`
- Reference: `assets/marketing/05-card-install-use.png`
- Reference: `assets/marketing/06-card-scenarios-safety.png`

**Interfaces:**
- Consumes: Verified repository facts and the fixed six-image narrative sequence.
- Produces: One Markdown document containing a recommended title, two alternate titles, publishable body copy, image order, hashtags, and one pinned comment.

- [ ] **Step 1: Verify the source facts and assets**

Run:

```bash
test -f docs/launch-post.zh-CN.md
test -f assets/marketing/source.md
for image_number in 01 02 03 04 05 06; do
  find assets/marketing -maxdepth 1 -type f -name "${image_number}-*.png" | grep -q .
done
rg -n 'github.com/xiaosi-1/codex-task-closeout' README.zh-CN.md assets/marketing/source.md
```

Expected: every command exits `0`; all six image numbers and the canonical repository identity are present.

- [ ] **Step 2: Write the minimal complete deliverable**

Create `docs/xiaohongshu-launch-post.zh-CN.md` with these exact top-level sections in order:

```markdown
# 小红书发布稿：codex-task-closeout

## 推荐标题
## 备选标题
## 正文
## 配图顺序
## 话题标签
## 置顶评论
```

Writing requirements:

- Recommended title: pain or outcome first, no exaggerated promise.
- Body: first-person, short paragraphs, understandable without opening the README.
- Opening: describe the repeated-context or cross-day-task pain within the first three paragraphs.
- Middle: explain why one mixed summary is insufficient, then explain the three artifacts in one concise line each.
- Use cases: mention development, writing, research, knowledge bases, and external operations without turning them into a long checklist.
- Usage: include one short invocation phrase and the repository URL; do not paste the full installation shell block.
- CTA: primary action is visiting GitHub; collecting, starring, and commenting are secondary.
- Image order: list all six existing paths once, in numeric order, with one sentence describing each card's job.
- Hashtags: provide 8-12 relevant tags, avoiding unrelated trending terms.
- Pinned comment: concise, includes the canonical URL, and invites concrete boundary or use-case feedback.

- [ ] **Step 3: Validate structure and factual boundaries**

Run:

```bash
post_file=docs/xiaohongshu-launch-post.zh-CN.md
test "$(rg -c '^## ' "$post_file")" -eq 6
for heading in '推荐标题' '备选标题' '正文' '配图顺序' '话题标签' '置顶评论'; do
  rg -q "^## ${heading}$" "$post_file"
done
for image_number in 01 02 03 04 05 06; do
  test "$(rg -c "assets/marketing/${image_number}-[^ )]+\\.png" "$post_file")" -eq 1
done
test "$(rg -o 'https://github.com/xiaosi-1/codex-task-closeout' "$post_file" | wc -l | tr -d ' ')" -ge 1
! rg -n '/Users/|/Volumes/|rollout_summaries|generated_images|oai-mem-citation|gh[o-p]_[A-Za-z0-9]+|sk-[A-Za-z0-9]{20,}' "$post_file"
! rg -n '完全不会丢|永久记住|100%|提效[0-9]+|自动写入长期记忆' "$post_file"
git diff --check -- "$post_file"
```

Expected: six sections, all six assets exactly once, canonical URL present, and all privacy and overclaim scans clean.

- [ ] **Step 4: Commit the post**

Run:

```bash
git add docs/xiaohongshu-launch-post.zh-CN.md
git diff --cached --check
git commit -m "docs: add Xiaohongshu launch post"
```

Expected: one new public marketing document is committed; no image or Skill file changes are included.

---

### Task 2: Review and publish the marketing update

**Files:**
- Review: `docs/xiaohongshu-launch-post.zh-CN.md`
- Review: `docs/superpowers/specs/2026-07-18-xiaohongshu-promotion-design.md`
- Review: `docs/superpowers/plans/2026-07-18-xiaohongshu-promotion.md`

**Interfaces:**
- Consumes: The committed post from Task 1.
- Produces: An independently reviewed, remotely published branch and an updated Draft PR.

- [ ] **Step 1: Run an independent editorial and factual review**

Ask a fresh reviewer to check:

```text
1. Does the opening lead with a recognizable user pain instead of the project announcement?
2. Can a Xiaohongshu reader understand the value without reading the README?
3. Are HANDOFF, REFLECTION, and LESSONS described without boundary drift?
4. Are all reliability, memory, and automation claims supported by repository facts?
5. Is the copy concise, human, and free of product-manual tone?
6. Do the image order, hashtags, pinned comment, and GitHub CTA form one coherent path?
```

Expected: reviewer returns Critical, Important, and Minor findings with a publishability verdict.

- [ ] **Step 2: Apply only supported review fixes**

If the reviewer reports a Critical or Important issue, edit only `docs/xiaohongshu-launch-post.zh-CN.md`, rerun Task 1 Step 3, and commit:

```bash
git add docs/xiaohongshu-launch-post.zh-CN.md
git diff --cached --check
git commit -m "docs: refine Xiaohongshu launch copy"
```

Expected: every blocking finding is closed without changing the six images, Skill behavior, tests, README, or unrelated files.

- [ ] **Step 3: Run the final release checks**

Run:

```bash
git diff --check origin/main...HEAD
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" skills/codex-task-closeout
test "$(find assets/marketing -maxdepth 1 -type f -name '*.png' | wc -l | tr -d ' ')" -eq 6
git status --short
```

Expected: diff check passes, Skill validation prints `Skill is valid!`, six PNGs remain, and the working tree is clean.

- [ ] **Step 4: Push and verify GitHub alignment**

Run:

```bash
branch_name=$(git branch --show-current)
git push -u origin "$branch_name"
local_head=$(git rev-parse HEAD)
remote_head=$(git rev-parse "origin/$branch_name")
pr_head=$(gh pr view 1 --repo xiaosi-1/codex-task-closeout --json headRefOid --jq .headRefOid)
test "$local_head" = "$remote_head"
test "$local_head" = "$pr_head"
```

Expected: local branch, remote branch, and Draft PR #1 point to the same commit.
