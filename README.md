# Codex Task Closeout

[English](README.md) | [简体中文](README.zh-CN.md)

> **Long tasks do not need to restart from scratch.**
>
> Let a cross-day, interrupted, or context-heavy Codex task continue in a new session from current evidence—without mixing changing state, correction analysis, and reusable lessons into one summary.

`codex-task-closeout` is an open-source Codex Skill. Its three clearly bounded Markdown artifacts preserve recoverable state, evidence-backed corrections, and deduplication-checked lesson candidates. The Repository structure section below lists the included materials and navigation.

<p align="center">
  <img src="assets/marketing/01-poster-long-task.png" alt="Codex Task Closeout: long tasks do not need to restart from scratch" width="720">
</p>

The poster introduces the goal: continue a long task from verified current context instead of reconstructing it from scratch.

## 30-second overview

1. **Close out the current session:** explicitly request `handoff` or `full-closeout`.
2. **Keep information separate:** current state goes to `HANDOFF`, explicit corrections go to `REFLECTION`, and reusable-rule candidates go to `LESSONS`.
3. **Resume in a new session:** read `HANDOFF`, revalidate the current sources of truth, then perform the first action that is still valid.

A long task does not invoke this Skill automatically. The user must explicitly request a pause, handoff, closeout, resume, or a specific mode.

## Why one summary is not enough

<table>
  <tr>
    <td width="50%"><img src="assets/marketing/02-card-problem.png" alt="Why long tasks become chaotic: cross-day gaps, stale state, and repeated mistakes"></td>
    <td width="50%"><img src="assets/marketing/03-card-three-artifacts.png" alt="HANDOFF stores progress, REFLECTION explains mistakes, and LESSONS preserves reusable guidance"></td>
  </tr>
</table>

The cards show why a single summary becomes unreliable and how three separate artifacts keep task state, corrections, and reusable guidance distinct.

| One mixed summary | Layered closeout |
|---|---|
| “Tests passed; deploy tomorrow” can hide that the tests predate a later edit. | `HANDOFF.md` marks the earlier tests as `Stale` and makes retesting the next action. |
| A change from PDF to HTML can be mistakenly recorded as an error. | Requirement changes stay separate from evidence-backed corrections. |
| Temporary directories, incident reviews, and reusable rules collect in one file. | Current state, correction causes, and reusable rules are stored separately. |

| Artifact | Purpose | Keep out |
|---|---|---|
| [`HANDOFF.md`](skills/codex-task-closeout/assets/HANDOFF.template.md) | Current recoverable state and one concrete next action | Incident diagnosis and generalized lessons |
| [`REFLECTION.md`](skills/codex-task-closeout/assets/REFLECTION.template.md) | Evidence-backed explicit corrections and their causes | Changing project state |
| [`LESSONS.md`](skills/codex-task-closeout/assets/LESSONS.template.md) | Reusable rules and candidates checked for duplicates | Temporary paths, one-off requests, and detailed incident narratives |

State stores facts. Reflection explains incidents. Lessons preserve reusable rules.

## Install and verify

Clone the repository and enter its root in a terminal:

```bash
git clone https://github.com/xiaosi-1/codex-task-closeout.git
cd codex-task-closeout
```

Then copy the Skill into your personal Codex Skill directory:

```bash
SKILL_DEST="${CODEX_HOME:-$HOME/.codex}/skills/codex-task-closeout"
if [ -e "$SKILL_DEST" ]; then
  printf 'Destination already exists: %s\nCompare versions before replacing it.\n' "$SKILL_DEST"
else
  mkdir -p "$(dirname "$SKILL_DEST")"
  cp -R skills/codex-task-closeout "$SKILL_DEST"
fi
```

Verify that the destination contains the Skill:

```bash
test -f "$SKILL_DEST/SKILL.md" && printf 'Skill present: %s\n' "$SKILL_DEST"
```

An existing destination is never overwritten. Compare versions before deciding whether to replace it. When installation is complete, restart Codex or open a new session, then invoke `$codex-task-closeout` explicitly.

<p align="center">
  <img src="assets/marketing/05-card-install-use.png" alt="Install the Skill, invoke codex-task-closeout, then read HANDOFF in a new session" width="720">
</p>

The card summarizes the installation flow: install the Skill, invoke it explicitly, and use `HANDOFF` to safely pick up work in a later session.

## First use

To hand off only the current task:

```text
Use $codex-task-closeout to run handoff for the current task.
Revalidate the current state and create or update HANDOFF.md. Keep only the facts and next action needed to resume the task.
```

To perform a full closeout:

```text
Use $codex-task-closeout to run full-closeout for the current task.
Revalidate the current evidence and create or update HANDOFF.md, REFLECTION.md, and LESSONS.md. Do not write persistent memory.
```

To resume safely in a new session:

```text
Use $codex-task-closeout to read HANDOFF.md.
First revalidate the current files, repository, or external state, then continue from the first next action that is still valid.
```

Which files are actually created or updated depends on the requested mode, visible evidence, confirmed destination, and write permission.

## Choose a mode

<p align="center">
  <img src="assets/marketing/04-card-modes-resume.png" alt="Choose checkpoint, handoff, reflect, learn, or full-closeout as needed, then revalidate before resuming" width="720">
</p>

The mode card distinguishes saving state, reviewing corrections, collecting lessons, and safely resuming an earlier snapshot.

| Need | Mode | Output |
|---|---|---|
| Save a milestone | `checkpoint` | Lightweight HANDOFF update |
| Pause or switch sessions | `handoff` | Full HANDOFF snapshot |
| Review explicit corrections | `reflect` | `REFLECTION.md` |
| Gather reusable methods | `learn` | `LESSONS.md` candidates |
| Finish a closeout | `full-closeout` | Verify, hand off, reflect, then learn |
| Continue old work | Resume | Revalidate HANDOFF, then continue |

Run only the mode the user requested. A `handoff` does not automatically authorize correction reflection, lesson gathering, persistent memory, deployment, or any other external operation.

<details>
<summary>Copy prompts for every mode</summary>

```text
Use $codex-task-closeout to run checkpoint for the current task. Update only the current HANDOFF state; do not perform correction reflection, lesson gathering, persistent-memory writes, or external operations.
```

```text
Use $codex-task-closeout to run handoff for the current task. Preserve only recoverable state and the next action; do not perform reflection, lesson gathering, persistent-memory writes, or external operations.
```

```text
Use $codex-task-closeout to run reflect for the current task. Record only explicit corrections supported by visible evidence; do not change persistent memory or external systems.
```

```text
Use $codex-task-closeout to run learn for the current task. Gather only reusable lesson candidates, check for duplicates first, and do not write persistent memory or external systems.
```

```text
Use $codex-task-closeout to run full-closeout for the current task. After verification, create the required closeout artifacts; unless separately authorized, do not write persistent memory, deploy, or perform external operations.
```

```text
Use $codex-task-closeout to read HANDOFF.md. After revalidating the relevant sources of truth, perform only the first next action that is still valid.
```

</details>

## Complete example: close out today, continue tomorrow

Suppose a client-portal project has uncommitted workspace changes. Tests passed earlier, but the home-page copy changed afterward. A deployment command has started, but there is no final success receipt. Changing the final deliverable from PDF to HTML is a requirement change, not an error.

Today, request a full closeout like this:

```text
Use $codex-task-closeout to run full-closeout for /path/to/client-portal.
Revalidate the current workspace, tests, and deployment receipts. Do not treat old test results or a started deployment as current success. Record the change from PDF to HTML as a requirement change, not an error. Other than the closeout artifacts, do not deploy or perform external operations.
```

Here is a simplified example; the real content depends on visible evidence:

```markdown
# HANDOFF

### Verified
- The home-page copy has changed.

### Unverified
- Whether deployment succeeded: no final success receipt is available.

### Stale
- “Tests passed” occurred before the home-page copy changed.

## Next action
- Run the relevant tests again against the current code state.
```

```markdown
# Correction Reflection

> Boundary: Diagnose evidence-backed correction events. Do not store changing project state or promote rules directly into long-term memory.

- Review scope: The client-portal facts and full-closeout prompt shown above.
- Missing or compacted context: No transcript showing an earlier Codex action plus an explicit user correction is available.

## Correction entries
- No evidence-backed correction entries are supported by the visible scenario.

## Requirement changes, not errors
- The final deliverable format changed from PDF to HTML.

## No supported correction found
- The visible scenario does not show both an earlier Codex action and an explicit user correction, so no correction entry is invented.
```

```markdown
# Reusable Lessons

### Judge asynchronous operations by their final receipt
- Lifecycle: candidate
- Deduplication decision: possible overlap
- Verification method: check the final receipt and remote state.
```

Tomorrow, resume with:

```text
Use $codex-task-closeout to read /path/to/client-portal/HANDOFF.md.
First revalidate the current code, tests, and deployment state, then continue from the first next action that is still valid.
```

In this case, the first valid action is retesting—not deploying the stale build.

## More use cases

<p align="center">
  <img src="assets/marketing/06-card-scenarios-safety.png" alt="The Skill applies to software, writing, research, knowledge bases, and external operations without fabricating state or silently writing memory" width="720">
</p>

The scenario card highlights supported task categories while preserving the same evidence and authorization boundaries in every case.

### Writing without Git

Check the latest draft, section progress, tone, and delivery format. Use `handoff`; use `handoff + reflect` when explicit correction evidence exists.

```text
Use $codex-task-closeout to run handoff for the current writing task. Record the latest draft, section progress, tone, and delivery format; if explicit correction evidence exists, then run reflect.
```

Boundary: Git is not required for a handoff. Do not invent a `REFLECTION` when no explicit correction evidence is visible.

### Research with partial sources

Check source authority, actual reading coverage, and claim verification. Use `full-closeout`.

```text
Use $codex-task-closeout to run full-closeout for the current research. Distinguish source authority from actual reading coverage, and mark unverified claims.
```

Boundary: an official source read only as a summary must not be described as fully read. Media judgments must retain attribution and be marked unverified.

### Knowledge-base organization (contract-supported)

Check the processed scope, destination, links, and governance updates. Use `handoff`.

```text
Use $codex-task-closeout to run handoff for the current knowledge-base organization. Record processed scope, destination, links, governance updates, and one next action.
```

Boundary: preserve only the visible scope and locations needed to resume; do not state unverified archival or governance status as fact.

### External operation without a final receipt

Check submission status, receipts, permissions, and approvals. Use `handoff`.

```text
Use $codex-task-closeout to run handoff for the current external operation. Record submission status, receipts, permissions, and approvals; do not retry, publish, or withdraw.
```

Boundary: no final receipt does not mean success. A handoff does not authorize retrying, publishing, or withdrawing.

## What the files look like

See the complete fields in the official [HANDOFF template](skills/codex-task-closeout/assets/HANDOFF.template.md), [REFLECTION template](skills/codex-task-closeout/assets/REFLECTION.template.md), and [LESSONS template](skills/codex-task-closeout/assets/LESSONS.template.md). Each example below is abbreviated.

### HANDOFF: classified facts plus one next action

```markdown
### Verified
- Current files have been inspected.

### Inferred
- The next change may affect only the home page.

### Unverified
- The remote deployment state is not yet confirmed.

### Stale
- Earlier tests occurred before later changes.

## Next action
- Run the relevant tests against the current code state.
```

### REFLECTION: separate causes from requirement changes

```markdown
# Correction Reflection

- Review scope: This abbreviated artifact-shape example only.
- Missing or compacted context: No transcript showing an earlier Codex action plus an explicit user correction is available.

## Correction entries
- No evidence-backed correction entries are supported.

## Requirement changes, not errors
- None shown.

## No supported correction found
- This example does not show both an earlier Codex action and an explicit user correction, so no correction entry is invented.
```

When no visible explicit correction evidence exists, state that no supported correction was found instead of inventing a cause.

### LESSONS: candidates must be verifiable and checked for duplicates

```markdown
### Judge asynchronous operations by their final receipt
- Lifecycle: candidate
- Pre-action check: check existing lesson records for a semantically equivalent rule.
- Verification method: check the final receipt and remote state.
- Deduplication decision: possible overlap
```

## Where files are written

The destination is resolved in this order:

```text
Explicit user path → verified project root → current directory explicitly established as the task root
```

If a material destination ambiguity remains, the Skill asks first. It reads existing artifacts before updating them. When files are unavailable, it returns proposed content and clearly labels it as “not written.”

## How it works

```mermaid
flowchart LR
    A[Inspect current evidence] --> B[Classify: Verified / Inferred / Unverified / Stale]
    B --> C[HANDOFF\nCurrent state and next action]
    B --> D[REFLECTION\nEvidence-backed corrections]
    B --> E[LESSONS\nDeduplication-checked rules and candidates]
    E --> F{Direct authorization + confirmed target\n+host support and permission?}
    F -- Yes --> G[Persistent memory may be written]
    F -- No --> H[Keep a proposal; do not persist]
    C --> I[Resume: revalidate before continuing]
```

## Safety boundaries

- A `HANDOFF` is a historical snapshot, not an eternal source of truth. Later changes can make earlier tests, builds, or deployment conclusions stale.
- Material claims are classified as `Verified`, `Inferred`, `Unverified`, or `Stale`, and the checked and unchecked evidence is recorded.
- Record a correction only when visible evidence includes both the prior context and an explicit user correction, rejection, or redirection. Keep requirement changes separate; they are not errors.
- The Skill does not copy secrets, credentials, private customer data, or unnecessary conversation text.
- It resolves a destination before creating a new file and reads an existing artifact before updating it, avoiding blind appends or overwrites.
- Persistent memory requires a direct instruction or confirmation of a displayed proposal, a confirmed target, and supported host capability and permission. Conditional or vague wording creates a proposal only.

## Tested behavior

The repository's test materials document reviewable behavioral evaluations and isolated fixtures; they are not a promise that every future model run will behave identically.

- [`tests/receipts/quick-validate.txt`](tests/receipts/quick-validate.txt) records the Skill Creator `quick_validate.py` result.
- [`tests/acceptance/analysis.md`](tests/acceptance/analysis.md) covers ambiguous destinations, updating existing artifacts, and resuming from a stale HANDOFF.
- [`tests/correction-evidence/analysis.md`](tests/correction-evidence/analysis.md) checks correction evidence, requirement changes, and cause categories.
- [`tests/current-contract/analysis.md`](tests/current-contract/analysis.md) covers persistent-memory authorization gates in a genuinely writable fixture: a conditional request remains a proposal and the memory fixture is unchanged.
- [`tests/variation-analysis.md`](tests/variation-analysis.md) records isolated scenarios for software, writing without Git, partial-source research, and lesson deduplication.
- [`tests/HISTORY_SANITIZATION.md`](tests/HISTORY_SANITIZATION.md) explains the privacy-cleanup scope for public history.

If your local Codex installation includes the system Skill Creator, you can run:

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-creator/scripts/quick_validate.py" skills/codex-task-closeout
```

## FAQ

### Does every use create all three files?

No. `checkpoint` and `handoff` work only with HANDOFF; `reflect` works only with REFLECTION; `learn` works only with LESSONS candidates; `full-closeout` processes the required artifacts in order, using verified evidence.

### Where are files written?

The destination order is “explicit user path → verified project root → current directory explicitly established as the task root.” If a material ambiguity remains, the Skill asks first.

### Will it overwrite an existing HANDOFF?

Not blindly. It reads the existing artifact first, updates the current snapshot, and retains unrelated existing content.

### Does a long task invoke it automatically?

No. Even a long task requires an explicit request to pause, hand off, close out, resume, or use a particular mode.

### Can it complete a reflection without the full conversation?

No. The Skill states the visible review scope and missing or compacted context; it does not describe an incomplete record as a complete reflection.

### Does it automatically write persistent memory?

No. Vague or conditional memory wording can create only a proposal. Writing also requires direct authorization or proposal confirmation, a confirmed target, supported host capability, and permission.

## Repository structure

```text
.
├── README.md                                  # This English page
├── README.zh-CN.md                            # Simplified Chinese page
├── docs/launch-post.zh-CN.md                  # Chinese launch article
├── skills/codex-task-closeout/SKILL.md        # Skill behavior contract
├── skills/codex-task-closeout/assets/         # Three artifact templates
├── tests/                                     # Behavioral evaluations, fixtures, and analysis
└── LICENSE                                    # MIT License
```

Start here: [English README](README.md) · [Chinese launch article](docs/launch-post.zh-CN.md) · [Skill](skills/codex-task-closeout/SKILL.md) · [tests](tests) · [license](LICENSE)

## Contributing

Issues are welcome for unclear boundaries, insufficient evidence, or documentation that diverges from behavior. Keep the installed Skill platform-neutral and free of runtime dependencies. Changes to artifact boundaries, verification rules, or memory governance should include reviewable behavioral evidence.

## License

[MIT](LICENSE)
