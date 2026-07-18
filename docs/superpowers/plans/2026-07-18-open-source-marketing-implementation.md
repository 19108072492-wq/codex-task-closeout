# Codex Task Closeout Open-Source Marketing Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish a complete bilingual GitHub product page, Chinese launch article, and six-image marketing set that explains, teaches, and credibly promotes `codex-task-closeout`.

**Architecture:** Treat the verified Skill and tests as the only factual source. Write the long-form copy first, derive a six-image outline and reproducible prompts from it, render one visual anchor plus five referenced cards, then integrate the approved assets into bilingual READMEs. Keep marketing assets under `assets/marketing/` and publish through a reviewed branch and PR.

**Tech Stack:** Markdown, GitHub-flavored Markdown, Mermaid, Codex raster `imagegen`, Git, GitHub CLI, Skill Creator validator, and macOS `sips` for local image inspection.

## Global Constraints

- Primary audience: people already using Codex for long, cross-day, or context-heavy tasks.
- Secondary audience: open-source developers and Agent/Skill authors.
- Primary positioning: `长任务，不必每次从头开始。`
- English positioning: `Stop restarting long Codex tasks from scratch.`
- Deliver one 3:4 main poster and five 3:4 explanation cards as PNG files.
- Use `#1d1d1f`, `#ffffff`, `#f5f5f7`, and `#0071e3`; reserve `#b64400` for risk, stale, or unverified states.
- Use large compact titles, generous whitespace, flat rounded cards, and no shadows, decorative gradients, 3D spheres, or brand imitation.
- Use three file boxes and a relay line as the project-specific visual symbol.
- Save every final image prompt before invoking an image backend.
- Generate image 1 first and use it as the direct reference for images 2-6.
- Never repair generated text with SVG, HTML, Canvas, Pillow, ImageMagick, or bitmap overlays; regenerate from a corrected prompt.
- Do not invent user counts, stars, time savings, testimonials, or unsupported success claims.
- Do not change the Skill behavior contract, add runtime dependencies, telemetry, an installer script, a marketing site, or GitHub Pages.
- Keep unrelated workspace changes out of every commit.

## File Map

| File | Responsibility |
|---|---|
| `README.md` | English-first GitHub product page |
| `README.zh-CN.md` | Full Chinese GitHub page |
| `docs/launch-post.zh-CN.md` | Publish-ready Chinese launch article |
| `assets/marketing/source.md` | Canonical factual source |
| `assets/marketing/analysis.md` | Audience, hook, strategy, and visual analysis |
| `assets/marketing/outline.md` | Exact six-image content contract |
| `assets/marketing/prompts/*.md` | One reproducible final prompt per image |
| `assets/marketing/01-poster-long-task.png` | Main poster and reference anchor |
| `assets/marketing/02-card-problem.png` | Long-task failure explanation |
| `assets/marketing/03-card-three-artifacts.png` | Three-artifact model |
| `assets/marketing/04-card-modes-resume.png` | Modes and safe resume |
| `assets/marketing/05-card-install-use.png` | Installation tutorial |
| `assets/marketing/06-card-scenarios-safety.png` | Scenarios, safety, and CTA |

---

### Task 1: Establish the marketing source and visual content contract

**Files:**
- Create: `assets/marketing/source.md`
- Create: `assets/marketing/analysis.md`
- Create: `assets/marketing/outline.md`
- Read: `skills/codex-task-closeout/SKILL.md`
- Read: `skills/codex-task-closeout/assets/*.template.md`
- Read: `tests/current-contract/analysis.md`

**Interfaces:**
- Consumes: verified Skill behavior, templates, integration evidence, and approved design.
- Produces: the factual source and exact six-image contract used by all copy and image tasks.

- [ ] **Step 1: Write the canonical source**

Create `assets/marketing/source.md` with the positioning, problem, three artifacts, five modes plus safe resume, five task adapters, safety boundaries, evidence types, and repository URL. Use these exact core lines:

```markdown
## One-line value
Stop restarting long Codex tasks from scratch.
长任务，不必每次从头开始。

## Three artifacts
- HANDOFF.md: current recoverable state and one next action.
- REFLECTION.md: evidence-backed corrections and their causes.
- LESSONS.md: reusable rules and candidates checked for duplicates.

## Safety
- Revalidate stale HANDOFF claims.
- Classify claims as Verified, Inferred, Unverified, or Stale.
- Require visible evidence before recording a correction.
- Treat vague memory wording as proposal-only.
- Never copy credentials, private customer data, or unnecessary transcript text.
```

- [ ] **Step 2: Write image-series analysis**

Create `assets/marketing/analysis.md` with these exact decisions:

```markdown
- Content type: open-source developer-tool launch and tutorial
- Primary audience: active Codex long-task users
- Secondary audience: Agent and Skill developers
- Primary hook: 长任务，不必每次从头开始
- Strategy: information-dense, pain-first
- Style: minimal product editorial
- Layout: poster sparse; cards comparison, balanced, flow, and list
- Palette: paper white, canvas gray, primary ink, electric blue, ember only for risk
- Count: six images
- Anchor: image 1 main poster
- Visual symbol: three file boxes connected by a relay line
- Text policy: one title and three to five short points per image
```

- [ ] **Step 3: Write the exact six-image outline**

Create `assets/marketing/outline.md` with filename, title, exact short text, layout, and visual cue for each image:

```markdown
1. 01-poster-long-task.png — 长任务，不必每次从头开始
2. 02-card-problem.png — 长任务为什么越做越乱？
3. 03-card-three-artifacts.png — 三种信息，分开保存
4. 04-card-modes-resume.png — 需要什么，就运行什么
5. 05-card-install-use.png — 三步开始使用
6. 06-card-scenarios-safety.png — 不只适合写代码
```

Use the exact supporting text and visual cues from the approved design spec. Card 5 must show `1 安装 Skill / 2 调用 $codex-task-closeout / 3 新会话读取 HANDOFF`.

- [ ] **Step 4: Verify the content contract**

Run:

```bash
test -f assets/marketing/source.md
test -f assets/marketing/analysis.md
test -f assets/marketing/outline.md
rg -n 'HANDOFF|REFLECTION|LESSONS|Verified|proposal-only' assets/marketing/source.md
rg -n '^1\.|^2\.|^3\.|^4\.|^5\.|^6\.' assets/marketing/outline.md
git diff --check
```

Expected: three files exist, required safety terms and six entries are present, and formatting check prints nothing.

- [ ] **Step 5: Run the image-series Smart Confirm gate**

Show the user the analysis, six-image outline, `minimal product editorial` style, selected layouts, palette, count, and Codex `imagegen` backend. Obtain confirmation before generating an image.

- [ ] **Step 6: Commit**

```bash
git add assets/marketing/source.md assets/marketing/analysis.md assets/marketing/outline.md
git commit -m "docs: define marketing content source"
```

---

### Task 2: Write the Chinese launch article and Chinese GitHub page

**Files:**
- Create: `docs/launch-post.zh-CN.md`
- Create: `README.zh-CN.md`
- Read: `assets/marketing/source.md`

**Interfaces:**
- Consumes: the factual source and approved positioning.
- Produces: canonical Chinese long-form copy and complete Chinese repository documentation.

- [ ] **Step 1: Draft the launch article**

Create `docs/launch-post.zh-CN.md` with title `长任务，不必每次从头开始：我把 Codex 的收尾流程做成了一个开源 Skill` and these sections:

```markdown
## 任务没有失败，丢的是上下文
## 为什么一份总结不够
## 三种信息，必须分开保存
## 它可以怎样使用
## 哪些任务适合它
## 它如何避免把错误变成长期规则
## 我怎样验证它
## 30 秒开始使用
## 开源地址与贡献方式
```

Include a cross-day software example, a writing or research example, three artifact boundaries, five modes plus Resume, guarded installation, full-closeout prompt, resume prompt, GitHub URL, and a restrained Star/Issue/contribution invitation.

- [ ] **Step 2: Write the Chinese README**

Create `README.zh-CN.md` with language switch, Hero, problem, before/after, three artifacts, Quick Start, modes, scenarios, Mermaid flow, safety, test evidence, repository structure, FAQ, contributing, and License. Preserve the guarded installation snippet from the current README. Explicitly say the Skill is unnecessary for ordinary short tasks with no handoff, reflection, or lesson need.

- [ ] **Step 3: Verify Chinese copy**

Run:

```bash
rg -n '^## ' docs/launch-post.zh-CN.md README.zh-CN.md
rg -n '\$codex-task-closeout|HANDOFF|REFLECTION|LESSONS|长期记忆|GitHub' docs/launch-post.zh-CN.md README.zh-CN.md
rg -n '用户数量|节省.*%|已有.*用户|广受好评' docs/launch-post.zh-CN.md README.zh-CN.md && exit 1 || true
git diff --check
```

Expected: required sections and terms are present, unsupported marketing-number patterns are absent, and formatting check is clean.

- [ ] **Step 4: Commit**

```bash
git add docs/launch-post.zh-CN.md README.zh-CN.md
git commit -m "docs: add Chinese launch materials"
```

---

### Task 3: Rebuild the English GitHub product page

**Files:**
- Modify: `README.md`
- Read: `README.zh-CN.md`
- Read: `tests/baseline-analysis.md`
- Read: `tests/variation-analysis.md`
- Read: `tests/current-contract/analysis.md`

**Interfaces:**
- Consumes: Chinese information architecture and verified evidence summaries.
- Produces: the primary global GitHub entry page.

- [ ] **Step 1: Replace the README structure**

Use this exact order:

```markdown
# Codex Task Closeout
[English](README.md) | [简体中文](README.zh-CN.md)

Stop restarting long Codex tasks from scratch.

## Why this exists
## Before and after
## Three artifacts, three lifetimes
## Quick start
## Modes
## Where it fits
## How it works
## Safety boundaries
## Tested behavior
## Repository structure
## FAQ
## Contributing
## License
```

Add static badges for MIT License, Codex Skill, validation passed, and no runtime dependencies. Do not add build-status claims without an automated workflow.

- [ ] **Step 2: Add quick-start and workflow content**

Include the guarded install command, full-closeout prompt, handoff-only prompt, safe-resume prompt, mode table, Mermaid workflow, and relative links to the Chinese README, launch article, Skill, tests, and license.

- [ ] **Step 3: State evidence precisely**

Distinguish control behavior, guided and isolated behavior samples, writable-fixture authorization behavior, and privacy-safe release-history checks. Call them behavioral evaluations and fixtures, not proof that every future model run will be identical.

- [ ] **Step 4: Verify bilingual parity**

```bash
rg -n '^## ' README.md README.zh-CN.md
rg -n 'README.zh-CN.md|launch-post.zh-CN.md|skills/codex-task-closeout/SKILL.md|tests/|LICENSE' README.md
rg -n 'README.md|launch-post.zh-CN.md|skills/codex-task-closeout/SKILL.md|tests/|LICENSE' README.zh-CN.md
git diff --check
```

Expected: both READMEs expose equivalent functional sections and all required relative links.

- [ ] **Step 5: Commit**

```bash
git add README.md
git commit -m "docs: rebuild GitHub product page"
```

---

### Task 4: Write the reproducible image prompt pack

**Files:**
- Create: `assets/marketing/prompts/01-poster-long-task.md`
- Create: `assets/marketing/prompts/02-card-problem.md`
- Create: `assets/marketing/prompts/03-card-three-artifacts.md`
- Create: `assets/marketing/prompts/04-card-modes-resume.md`
- Create: `assets/marketing/prompts/05-card-install-use.md`
- Create: `assets/marketing/prompts/06-card-scenarios-safety.md`
- Read: `assets/marketing/analysis.md`
- Read: `assets/marketing/outline.md`

**Interfaces:**
- Consumes: confirmed visual system and exact on-image copy.
- Produces: six standalone prompts that recreate the image set with a raster backend.

- [ ] **Step 1: Write the poster prompt**

Require vertical 3:4 product-editorial composition; `#ffffff` and `#f5f5f7` surfaces; `#1d1d1f` text; one `#0071e3` relay line; three flat rounded file boxes labeled HANDOFF, REFLECTION, LESSONS; exact Chinese title and value line; no shadow, gradient, 3D object, robot, brand imitation, or extra text.

- [ ] **Step 2: Write the five card prompts**

Every prompt must contain the exact filename, 3:4 ratio, title and short text from `outline.md`, shared palette and hierarchy, card-specific layout, image-1 reference instruction, and negative constraints for extra text, gradients, shadows, 3D decoration, and brand imitation.

- [ ] **Step 3: Verify prompts before rendering**

```bash
test "$(find assets/marketing/prompts -type f -name '*.md' | wc -l | tr -d ' ')" = "6"
test "$(rg -l '3:4' assets/marketing/prompts/*.md | wc -l | tr -d ' ')" = "6"
test "$(rg -l '#0071e3' assets/marketing/prompts/*.md | wc -l | tr -d ' ')" = "6"
test "$(rg -l 'no shadow|No shadow|无阴影' assets/marketing/prompts/*.md | wc -l | tr -d ' ')" = "6"
git diff --check
```

Expected: six prompts and every prompt contains ratio, accent color, and flat no-shadow constraint.

- [ ] **Step 4: Commit**

```bash
git add assets/marketing/prompts
git commit -m "docs: add reproducible marketing image prompts"
```

---

### Task 5: Render and approve the main poster

**Files:**
- Create: `assets/marketing/01-poster-long-task.png`
- Read: `assets/marketing/prompts/01-poster-long-task.md`

**Interfaces:**
- Consumes: saved poster prompt.
- Produces: approved visual anchor for images 2-6.

- [ ] **Step 1: Generate image 1**

Pass the complete poster prompt to the native Codex `imagegen` raster tool without a reference image. Save the returned PNG to `assets/marketing/01-poster-long-task.png`.

- [ ] **Step 2: Inspect at original detail**

Verify exact title, file labels, approved short text, three boxes, relay line, light flat palette, and absence of shadows, gradients, 3D spheres, robots, or copied brand assets.

- [ ] **Step 3: Regenerate a failed candidate**

If text or composition fails, create a full corrected `01-poster-long-task-v2.md`, generate `01-poster-long-task-v2.png`, preserve the first candidate, and identify the approved candidate in `outline.md`. Never patch the bitmap.

- [ ] **Step 4: Verify type and dimensions**

```bash
file assets/marketing/01-poster-long-task.png
sips -g pixelWidth -g pixelHeight assets/marketing/01-poster-long-task.png
```

Expected: PNG with portrait dimensions close to 3:4.

- [ ] **Step 5: Commit**

```bash
git add assets/marketing/01-poster-long-task*.png assets/marketing/prompts/01-poster-long-task*.md assets/marketing/outline.md
git commit -m "design: add open-source launch poster"
```

---

### Task 6: Render and approve five explanation cards

**Files:**
- Create: `assets/marketing/02-card-problem.png`
- Create: `assets/marketing/03-card-three-artifacts.png`
- Create: `assets/marketing/04-card-modes-resume.png`
- Create: `assets/marketing/05-card-install-use.png`
- Create: `assets/marketing/06-card-scenarios-safety.png`
- Read: `assets/marketing/01-poster-long-task.png`
- Read: `assets/marketing/prompts/02-card-problem.md` through `06-card-scenarios-safety.md`

**Interfaces:**
- Consumes: approved poster as direct reference and five saved prompts.
- Produces: five visually consistent tutorial and feature cards.

- [ ] **Step 1: Generate cards 2-5 in one batch**

Invoke up to four native `imagegen` calls in parallel. Each call uses its own prompt and `01-poster-long-task.png` as direct reference. Save results under the exact filenames.

- [ ] **Step 2: Generate card 6**

Invoke `imagegen` with `06-card-scenarios-safety.md` and the same image-1 reference.

- [ ] **Step 3: Inspect every card**

Check title spelling, short-text accuracy, mobile readability, shared visual language, flat palette, correct layout, and absence of extra slogans or invented claims.

- [ ] **Step 4: Regenerate only failures once**

For each failed card, create a full `-v2.md` prompt and `-v2.png` output. Do not regenerate accepted cards and do not overlay text.

- [ ] **Step 5: Verify the complete set**

```bash
test "$(find assets/marketing -maxdepth 1 -type f -name '0[1-6]-*.png' | wc -l | tr -d ' ')" = "6"
for image in assets/marketing/0[1-6]-*.png; do
  file "$image"
  sips -g pixelWidth -g pixelHeight "$image"
done
```

Expected: six portrait PNG files close to 3:4.

- [ ] **Step 6: Commit**

```bash
git add assets/marketing/0[2-6]-*.png assets/marketing/prompts assets/marketing/outline.md
git commit -m "design: add tutorial and feature cards"
```

---

### Task 7: Integrate, validate, review, and publish

**Files:**
- Modify: `README.md`
- Modify: `README.zh-CN.md`
- Verify: `docs/launch-post.zh-CN.md`
- Verify: `assets/marketing/`
- Verify: `skills/codex-task-closeout/`

**Interfaces:**
- Consumes: approved copy, six images, and validated Skill.
- Produces: a reviewable GitHub branch and draft PR containing the complete release.

- [ ] **Step 1: Integrate selected images**

Place the poster below the Hero in both READMEs. Place the three-artifact card below its model, install card below Quick Start, and scenarios/safety card below the relevant section. Use relative paths and concise alt text.

- [ ] **Step 2: Verify local targets**

```bash
test -f README.zh-CN.md
test -f docs/launch-post.zh-CN.md
test -f skills/codex-task-closeout/SKILL.md
test -d tests
test -f LICENSE
for image in assets/marketing/01-poster-long-task.png assets/marketing/03-card-three-artifacts.png assets/marketing/05-card-install-use.png assets/marketing/06-card-scenarios-safety.png; do
  test -f "$image"
done
```

Expected: every referenced target exists.

- [ ] **Step 3: Run release validation**

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" skills/codex-task-closeout
git diff --check
rg -n '/Users/|/Volumes/|MEMORY\.md|rollout_summaries|rollout_ids|oai-mem-citation|BEGIN (RSA|OPENSSH|EC|PGP) PRIVATE KEY|AKIA[0-9A-Z]{16}' README.md README.zh-CN.md docs/launch-post.zh-CN.md assets/marketing || true
git status -sb
```

Expected: `Skill is valid!`, no formatting output, no privacy matches, and only intended files.

- [ ] **Step 4: Request independent review**

Ask a fresh reviewer to compare the branch with the approved design. Require verdicts for copy accuracy, visual consistency, image text, links, privacy, and install instructions. Fix every blocking or important issue and rerun Step 3.

- [ ] **Step 5: Commit final integration if needed**

```bash
git add README.md README.zh-CN.md docs/launch-post.zh-CN.md assets/marketing
git commit -m "docs: integrate open-source marketing release"
```

Do not create an empty commit if prior tasks already captured everything.

- [ ] **Step 6: Push the branch**

```bash
git push -u origin agent/open-source-marketing
```

Expected: remote branch created and local tracking configured.

- [ ] **Step 7: Open a draft PR**

Use `apply_patch` to create `/tmp/codex-task-closeout-marketing-pr.md` with this complete body:

```markdown
## Summary
- Rebuilds the English and Chinese GitHub product pages.
- Adds a publish-ready Chinese launch article.
- Adds one main poster and five tutorial/feature cards with reproducible prompts.

## Why
Long Codex tasks need a clear, credible explanation of handoff state, correction reflection, reusable lessons, and safe resume behavior.

## Deliverables
- `README.md` and `README.zh-CN.md`
- `docs/launch-post.zh-CN.md`
- Six PNG marketing assets under `assets/marketing/`
- Six saved image prompts plus source, analysis, and outline

## Validation
- Skill Creator validation passed.
- Markdown formatting and local link targets passed.
- Privacy scan returned no private paths, memory references, rollout identifiers, or key patterns.
- Independent copy and visual review passed.

## Review Notes
Please review image text at full size, installation commands, bilingual parity, and evidence wording.
```

Then run:

```bash
gh pr create --draft --base main --head agent/open-source-marketing --title "docs: launch Codex Task Closeout marketing kit" --body-file /tmp/codex-task-closeout-marketing-pr.md
```

The body must list six images, both READMEs, Chinese launch article, Skill validation, privacy scan, and independent review.

- [ ] **Step 8: Verify the remote PR**

```bash
gh pr view --json url,isDraft,headRefName,baseRefName,title,statusCheckRollup
```

Expected: draft PR from `agent/open-source-marketing` to `main` with the correct title and a visible URL.
