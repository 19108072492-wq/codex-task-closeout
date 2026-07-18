# Codex Task Closeout

[English](README.md) | [简体中文](README.zh-CN.md)

Stop restarting long Codex tasks from scratch.

[![License: MIT](https://img.shields.io/badge/License-MIT-0071e3.svg)](LICENSE)
[![Codex Skill](https://img.shields.io/badge/Codex-Skill-1d1d1f.svg)](skills/codex-task-closeout/SKILL.md)
[![Skill validation](https://img.shields.io/badge/validation-passed-2ea44f.svg)](tests/receipts/quick-validate.txt)
[![Runtime dependencies](https://img.shields.io/badge/runtime%20dependencies-none-1d1d1f.svg)](skills/codex-task-closeout/SKILL.md)

`codex-task-closeout` is an open-source Codex Skill for keeping cross-day, interrupted, and context-heavy work resumable. It separates changing task state, correction analysis, and reusable lesson candidates instead of turning them into one increasingly unreliable summary.

<p align="center">
  <img src="assets/marketing/01-poster-long-task.png" alt="Codex Task Closeout: long tasks do not need to restart from scratch" width="720">
</p>

## Why this exists

Long tasks do not merely lose notes; they lose recoverable context. An earlier test can be mistaken for a current fact, a user-directed change can be mislabeled as an error, and temporary project detail can leak into durable guidance.

This Skill checks the evidence that is currently available, then creates only the artifacts the request calls for. It does not pretend to see missing context or silently turn an ambiguous memory request into a persistent write.

<p align="center">
  <img src="assets/marketing/02-card-problem.png" alt="Why long tasks become chaotic: cross-day gaps, stale state, and repeated mistakes" width="720">
</p>

## Before and after

| One mixed summary | Layered closeout |
| --- | --- |
| “Tests passed; deploy tomorrow” can hide that the tests predate a later edit. | `HANDOFF.md` labels old evidence `Stale` and makes retesting the next action. |
| A request to switch from PDF to HTML can be recorded as an agent failure. | Requirement changes remain separate from evidence-backed corrections. |
| Temporary state, incident detail, and reusable advice accumulate in one document. | Current state, correction causes, and reusable rules have separate homes. |

## Three artifacts, three lifetimes

| Artifact | Purpose | Keep out |
| --- | --- | --- |
| [`HANDOFF.md`](skills/codex-task-closeout/assets/HANDOFF.template.md) | Current recoverable state and one concrete next action | Incident diagnosis and generalized lessons |
| [`REFLECTION.md`](skills/codex-task-closeout/assets/REFLECTION.template.md) | Evidence-backed corrections and their causes | Changing project state |
| [`LESSONS.md`](skills/codex-task-closeout/assets/LESSONS.template.md) | Deduplicated reusable rules and candidates | Temporary paths, one-off requests, and detailed incident narratives |

**State stores facts. Reflection explains incidents. Lessons preserve reusable rules.**

<p align="center">
  <img src="assets/marketing/03-card-three-artifacts.png" alt="HANDOFF stores progress, REFLECTION explains mistakes, and LESSONS preserves reusable guidance" width="720">
</p>

## Quick start

### 1. Install without overwriting an existing Skill

Clone or download this repository, then run this from its root:

```bash
SKILL_DEST="${CODEX_HOME:-$HOME/.codex}/skills/codex-task-closeout"
if [ -e "$SKILL_DEST" ]; then
  printf 'Destination already exists: %s\nCompare versions before replacing it.\n' "$SKILL_DEST"
else
  mkdir -p "$(dirname "$SKILL_DEST")"
  cp -R skills/codex-task-closeout "$SKILL_DEST"
fi
```

If the destination exists, compare versions before replacing it. Restart Codex or begin a new session after installation.

### 2. Choose the smallest useful request

**Full closeout**

```text
Use $codex-task-closeout to complete a full closeout for this task.
```

**Handoff only**

```text
Use $codex-task-closeout to create HANDOFF.md for this task. Preserve only the current state and next action; do not update persistent memory.
```

**Safe resume**

```text
Use $codex-task-closeout to read HANDOFF.md, revalidate the current state, and continue from the first still-valid next action.
```

Resume treats a handoff as a previous-session snapshot: recheck relevant files, repository state, or external systems; identify conflicts and stale claims; then continue.

<p align="center">
  <img src="assets/marketing/05-card-install-use.png" alt="Install the Skill, invoke codex-task-closeout, then read HANDOFF in a new session" width="720">
</p>

## Modes

| Need | Mode | Output |
| --- | --- | --- |
| Save a milestone | `checkpoint` | Lightweight HANDOFF update |
| Pause or switch sessions | `handoff` | Full HANDOFF snapshot |
| Review explicit corrections | `reflect` | `REFLECTION.md` |
| Gather reusable methods | `learn` | `LESSONS.md` candidates |
| Finish a closeout | `full-closeout` | Verify, hand off, reflect, then learn |
| Continue old work | Resume | Revalidate HANDOFF, then continue |

Run only the requested mode. A handoff does not automatically authorize reflection or persistent-memory changes.

<p align="center">
  <img src="assets/marketing/04-card-modes-resume.png" alt="Choose checkpoint, handoff, reflect, learn, or full-closeout, then revalidate before resuming" width="720">
</p>

## Where it fits

- **Software:** files, repository state, tests, builds, and deployment receipts.
- **Writing:** the latest draft, revision state, and delivery format.
- **Research:** reviewed sources, evidence strength, and unresolved claims.
- **Knowledge bases:** processed scope, destinations, links, and governance updates.
- **External operations:** submission state, receipts, permissions, and approvals.

For an ordinary short task with no handoff, reflection, or lesson need, this Skill is unnecessary.

<p align="center">
  <img src="assets/marketing/06-card-scenarios-safety.png" alt="The Skill applies to software, writing, research, knowledge bases, and external operations without fabricating state or silently writing memory" width="720">
</p>

## How it works

```mermaid
flowchart LR
    A[Inspect current evidence] --> B[Classify: Verified / Inferred / Unverified / Stale]
    B --> C[HANDOFF: state and next action]
    B --> D[REFLECTION: supported corrections]
    B --> E[LESSONS: deduplicated rules and candidates]
    E --> F{Direct authorization + confirmed target + host support and permission?}
    F -- Yes --> G[Persistent memory may be written]
    F -- No --> H[Keep a proposal; do not persist]
    C --> I[Resume: revalidate before continuing]
```

## Safety boundaries

- A `HANDOFF` is historical context, not an eternal source of truth. Later changes can make tests, builds, deployments, and receipts stale.
- Material claims are classified as `Verified`, `Inferred`, `Unverified`, or `Stale`, with checked and unchecked evidence made visible.
- A correction requires visible context for the earlier action plus an explicit user correction, rejection, or redirection. Requirement changes are recorded separately.
- The Skill does not copy secrets, credentials, private customer data, or unnecessary transcript text.
- It resolves a destination before creating a new artifact and reads an existing artifact before updating it.
- Persistent memory requires direct instruction or confirmation of a displayed proposal, a confirmed target, and supported host permission. Conditional or vague wording produces a proposal only.

## Tested behavior

The repository documents behavioral evaluations and fixtures—not a promise that every future model run will behave identically.

- A five-agent [control evaluation](tests/baseline-analysis.md) observed recurring boundary and authorization failures without the Skill, while recording strengths that did not need extra guidance.
- [Guided and isolated samples](tests/forward-analysis.md) and [four isolated task-type variations](tests/variation-analysis.md) exercise software, non-Git writing, research provenance, and scoped lesson governance. Contaminated runs are disclosed and excluded from scoring.
- A genuinely writable [authorization fixture](tests/current-contract/analysis.md) allowed access to the exact test store; vague memory wording still resulted in no persistence, with matching controller-recorded before/after hashes.
- [Acceptance fixtures](tests/acceptance/analysis.md) cover ambiguous destinations, read-before-update behavior, and resuming a stale HANDOFF. The [public-history sanitation note](tests/HISTORY_SANITIZATION.md) explains the privacy-safe release-history boundary and redacted invalid-run tombstones.
- The [Skill Creator validation receipt](tests/receipts/quick-validate.txt) records a successful validation of the tested Skill tree.

## Repository structure

```text
.
├── README.md                                  # This English page
├── README.zh-CN.md                            # Simplified Chinese page
├── docs/launch-post.zh-CN.md                  # Chinese launch article
├── skills/codex-task-closeout/SKILL.md        # Skill behavior contract
├── skills/codex-task-closeout/assets/         # Artifact templates
├── tests/                                     # Behavioral evaluations and fixtures
└── LICENSE                                    # MIT License
```

Start here: [Chinese README](README.zh-CN.md) · [launch article](docs/launch-post.zh-CN.md) · [Skill](skills/codex-task-closeout/SKILL.md) · [tests](tests/) · [license](LICENSE)

## FAQ

### Does it automatically write persistent memory?

No. Vague or conditional language creates a proposal only. Persistence also requires direct authorization or proposal confirmation, a confirmed target, supported host capability, and permission.

### Can I use it without Git?

Yes. The writing adapter checks the latest draft, revision state, and delivery format; Git is not a requirement.

### Why not execute a HANDOFF directly?

Because it is a snapshot. Files, tests, permissions, and external submission state may have changed. Revalidation finds the first action that is still valid.

### When should I skip it?

Skip it for ordinary short work that has no need for handoff, correction reflection, or reusable lessons.

## Contributing

Issues and contributions are welcome for unclear boundaries, weak evidence, or documentation that diverges from behavior. Keep the installed Skill platform-neutral and free of runtime dependencies. Changes to artifact boundaries, verification rules, or memory governance should include reviewable behavioral evidence.

## License

[MIT](LICENSE)
