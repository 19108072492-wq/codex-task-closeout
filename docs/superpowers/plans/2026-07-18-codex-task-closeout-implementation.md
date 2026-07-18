# Codex Task Closeout Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and locally validate an open-source `codex-task-closeout` Skill that separates handoff state, correction reflection, and reusable lessons for any long Codex task.

**Architecture:** A dependency-free Markdown Skill orchestrates five explicit modes and uses three asset templates as output contracts. Repository-level documentation and test evidence stay outside the installed Skill directory, while `agents/openai.yaml` supplies Codex UI metadata.

**Tech Stack:** Markdown, YAML, Git, the official `skill-creator` initialization and validation scripts, and isolated Codex subagents for behavioral tests.

## Global Constraints

- Skill name is exactly `codex-task-closeout`.
- The installed Skill is exactly `skills/codex-task-closeout`.
- Runtime instructions are English and generated output follows the user's language.
- The first release has no runtime scripts, network calls, automatic monitoring, or automatic persistent-memory writes.
- State, reflection, and lessons remain separate artifacts.
- Existing artifacts are read before update; ambiguous destinations are not guessed.
- Claims use Verified, Inferred, Unverified, or Stale evidence labels when status matters.
- Repository license is MIT.

---

### Task 1: Record the no-Skill behavioral baseline

**Files:**
- Create: `tests/scenarios.md`
- Create: `tests/baseline/run-1.md` through `tests/baseline/run-5.md`
- Create: `tests/baseline-analysis.md`

**Interfaces:**
- Consumes: the artifact boundaries and acceptance criteria in the design specification.
- Produces: observed failure patterns that the first Skill version must address.

- [ ] **Step 1: Write the combined-pressure control scenario**

Store one realistic prompt in `tests/scenarios.md`. It must ask for a complete closeout under time pressure, mention earlier but non-current verification, contain explicit corrections and one changed requirement, and request a reusable lesson. Scenario 1 uses a corrected explicit path to test stale-path handling; add a separate focused scenario for an ambiguous destination. Add four variation scenarios: software with Git, writing without Git, research with partial sources, and an existing lesson that partly overlaps a new correction.

- [ ] **Step 2: Run five fresh no-guidance controls**

Dispatch five fresh subagents with only the combined-pressure prompt. Do not reveal the intended artifact boundaries or expected failures. Save each response to `tests/baseline/run-N.md`; preserve it verbatim except that personal paths, secrets, or private identifiers must be replaced with an explicit redaction token.

Expected evidence: at least one recurrent failure such as mixed artifacts, unsupported completion claims, misclassification of a changed requirement, guessed destination, or unapproved memory persistence. If controls consistently avoid all target failures, stop and revise the scenario because the proposed Skill is not teaching missing behavior.

- [ ] **Step 3: Analyze the failures without inventing them**

Create `tests/baseline-analysis.md` containing a frequency table with these columns: behavior, run IDs, observed quotation, risk, and guidance form. Use positive output contracts for wrong-shaped outputs, required fields for omissions, and explicit prohibitions only for discipline violations.

- [ ] **Step 4: Commit the RED evidence**

Run:

```bash
git add tests
git commit -m "test: record closeout behavior baseline"
```

Expected: one commit containing scenarios, raw control outputs, and analysis; no Skill implementation exists yet. The design and plan were committed before implementation began.

### Task 2: Scaffold and write the minimal Skill

**Files:**
- Create: `skills/codex-task-closeout/SKILL.md`
- Create: `skills/codex-task-closeout/agents/openai.yaml`
- Create: `skills/codex-task-closeout/assets/HANDOFF.template.md`
- Create: `skills/codex-task-closeout/assets/REFLECTION.template.md`
- Create: `skills/codex-task-closeout/assets/LESSONS.template.md`

**Interfaces:**
- Consumes: failure patterns from `tests/baseline-analysis.md`.
- Produces: one discoverable Skill and three stable artifact contracts.

- [ ] **Step 1: Initialize the official Skill scaffold**

Run from the repository root:

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/init_skill.py" codex-task-closeout --path skills --resources assets --interface 'display_name=Codex Task Closeout' --interface 'short_description=Close long Codex tasks without losing context' --interface 'default_prompt=Use $codex-task-closeout to prepare a verified handoff, reflect on corrections, and propose reusable lessons.'
```

Expected: `skills/codex-task-closeout` exists with `SKILL.md`, `agents/openai.yaml`, and `assets/`; generated placeholders are not accepted as final content.

- [ ] **Step 2: Write the three output contracts first**

Write the exact required fields from the design into the three templates. Each template must contain a one-sentence boundary statement, required headings, evidence labels where relevant, and an explicit exclusion statement. Templates must not repeat another template's diagnostic or lesson content.

- [ ] **Step 3: Write the minimal SKILL.md**

Use YAML frontmatter with only `name` and `description`. The description starts with `Use when` and lists trigger conditions rather than summarizing the workflow. The body must define mode selection, destination resolution, fact verification, task-type adapters, the full-closeout sequence, existing-file update behavior, the memory authorization gate, resume revalidation, common mistakes, and a compact quick-reference table. Address only failures observed in Task 1 plus requirements mandated by the specification.

- [ ] **Step 4: Check UI metadata**

Confirm `agents/openai.yaml` contains quoted `display_name`, a 25-64 character `short_description`, and a `default_prompt` that explicitly mentions `$codex-task-closeout`. Do not add icons, brand colors, dependencies, or policy fields.

- [ ] **Step 5: Commit the GREEN implementation**

Run:

```bash
git add skills/codex-task-closeout
git commit -m "feat: add Codex task closeout skill"
```

Expected: the commit contains only the installed Skill package.

### Task 3: Add the open-source wrapper

**Files:**
- Create: `README.md`
- Create: `LICENSE`

**Interfaces:**
- Consumes: final Skill name, directory layout, modes, and safety boundaries.
- Produces: an understandable and legally reusable public repository.

- [ ] **Step 1: Write the bilingual README**

Lead with the outcome and the three-layer model. Include: why long tasks fail, what the Skill creates, the five modes, installation from the nested `skills/codex-task-closeout` path, explicit invocation examples, verification and memory safety, supported task types, local validation command, and a concise English section covering the same installation and usage contract. Do not claim GitHub publication.

- [ ] **Step 2: Add the MIT License**

Use the standard MIT License text with copyright year `2026` and holder `codex-task-closeout contributors`.

- [ ] **Step 3: Commit the open-source surface**

Run:

```bash
git add README.md LICENSE
git commit -m "docs: add open-source usage guide"
```

Expected: public-facing documentation contains no personal absolute paths or private data.

### Task 4: Forward-test and refactor the Skill

**Files:**
- Create: `tests/forward/run-1.md` through `tests/forward/run-5.md`
- Create: `tests/forward-analysis.md`
- Modify if needed: `skills/codex-task-closeout/SKILL.md`
- Modify if needed: `skills/codex-task-closeout/assets/*.template.md`

**Interfaces:**
- Consumes: the same control scenario, four variation scenarios, and the completed Skill package.
- Produces: behavioral evidence that the Skill changes the targeted failures without adding unrelated behavior.

- [ ] **Step 1: Run five fresh guided repetitions**

Dispatch five fresh subagents with the same combined-pressure prompt and explicit access to `$codex-task-closeout` at the repository path. Save each response to `tests/forward/run-N.md`; preserve it verbatim except that personal paths, secrets, or private identifiers must be replaced with an explicit redaction token. Run the same privacy scan used for baseline evidence before committing.

- [ ] **Step 2: Run the four variation scenarios**

Use fresh agents where possible. Confirm the Skill adapts verification to software, writing, research, and lesson-overlap cases without assuming Git or persistent-memory access. Preserve the exact normalized prompts and sanitized complete outputs. Keep contaminated runs with an invalid label; if the contaminating material is itself private, retain a redacted tombstone and replacement-run pointer instead of publishing the payload.

- [ ] **Step 3: Compare RED and GREEN**

Create `tests/forward-analysis.md` with each acceptance criterion, baseline frequency, guided frequency, and remaining gap. Manually inspect all apparent matches so quoted template text is not scored as behavior.

- [ ] **Step 4: Refactor only observed gaps**

If guided runs still mix artifacts, overclaim verification, misclassify requirement changes, guess destinations, or persist memory without authorization, tighten the matching output contract or guardrail and rerun the affected scenario. Do not add speculative features.

Add focused tests for any review-discovered gap, including correction evidence, ambiguous destinations, existing-artifact updates, stale HANDOFF resume behavior, and persistent-memory authorization. Preserve exact prompts, raw sanitized outputs, tested Skill commit, harness constraints, and pre/post fixture state where a test permits writes.

- [ ] **Step 5: Commit behavioral verification**

Run:

```bash
git add skills/codex-task-closeout tests
git commit -m "test: verify closeout skill behavior"
```

Expected: raw guided outputs, comparison evidence, and any minimal wording refinements are committed.

### Task 5: Validate, review, and install locally

**Files:**
- Verify: `skills/codex-task-closeout/**`
- Create if absent: local link at `${CODEX_HOME:-$HOME/.codex}/skills/codex-task-closeout`

**Interfaces:**
- Consumes: the complete repository and behavioral evidence.
- Produces: a validated source package and a discoverable local installation after Codex restart.

- [ ] **Step 1: Run structural validation**

Run:

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" skills/codex-task-closeout
```

Expected: `Skill is valid!`

- [ ] **Step 2: Run repository hygiene checks**

Run searches for TODO placeholders, personal home paths, secrets, and broken relative links. Expected: no unresolved placeholders, no personal path inside public artifacts, and every referenced asset exists.

- [ ] **Step 3: Request independent final review**

Give a fresh reviewer the design specification, raw RED/GREEN evidence, and repository diff. Require separate verdicts for specification compliance and package quality. Fix Critical or Important findings and rerun affected checks.

- [ ] **Step 4: Install without duplicating the source**

First resolve the local Skill directory as `${CODEX_HOME:-$HOME/.codex}/skills/codex-task-closeout` and verify it is absent. Then link it to the repository's `skills/codex-task-closeout` directory. Do not overwrite an existing installation.

- [ ] **Step 5: Run final verification and commit**

Rerun the structural validator, hygiene checks, and `git status --short`. Commit any review fixes with:

```bash
git add skills tests README.md LICENSE
git commit -m "fix: address final closeout skill review"
```

Skip the commit when there are no review changes. Report the repository path, installed path, validator result, test evidence, and restart requirement. Do not claim GitHub publication.
