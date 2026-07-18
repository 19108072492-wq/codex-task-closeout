# Codex Task Closeout Design

## Purpose

Create a universal, open-source Codex Skill that helps users preserve the right information at the end of long, interrupted, cross-day, or context-heavy tasks. The Skill must keep current state, correction analysis, and reusable lessons separate so a future Codex session can resume work without inheriting unsupported claims or polluted long-term memory.

Core principle:

> State stores facts. Reflection explains incidents. Lessons preserve reusable rules.

## Audience and Language

The Skill is for any Codex user working on software, writing, research, knowledge bases, or externally executed workflows. Its operational instructions are written in English for broad reuse. All generated user-facing content and templates must follow the user's language unless the user requests another language.

## Scope

The first release provides one orchestration Skill named `codex-task-closeout` with five modes:

- `checkpoint`: record a lightweight milestone without ending the task.
- `handoff`: create or update the current-state snapshot.
- `reflect`: analyze corrections that are supported by visible evidence.
- `learn`: deduplicate and normalize reusable lessons.
- `full-closeout`: run verification, handoff, reflection, and lesson promotion in that order.

The Skill may update only the artifacts requested by the user. Asking for a handoff does not authorize reflection or persistent-memory changes.

## Non-Goals

The first release will not:

- monitor the context window automatically;
- save full transcripts;
- modify system or product memory without explicit authorization;
- use scripts to make unreliable semantic-merging decisions;
- assume Git is available;
- claim to recover corrections no longer visible in context;
- publish to GitHub automatically;
- provide a background service or plugin runtime.

## Package Architecture

The open-source repository uses a wrapper structure so repository documentation and tests do not clutter the installed Skill:

```text
codex-task-closeout/
├── README.md
├── LICENSE
├── docs/superpowers/
│   ├── specs/
│   └── plans/
├── skills/
│   └── codex-task-closeout/
│       ├── SKILL.md
│       ├── agents/openai.yaml
│       └── assets/
│           ├── HANDOFF.template.md
│           ├── REFLECTION.template.md
│           └── LESSONS.template.md
└── tests/
    ├── scenarios.md
    ├── baseline/
    └── forward/
```

No runtime dependencies or executable scripts are required.

## Trigger Contract

The Skill should trigger when a user explicitly asks to close, pause, checkpoint, hand off, resume, reflect on corrections, record reusable lessons, or prepare a long task for another session. The metadata must include practical terms such as `HANDOFF.md`, handoff, checkpoint, context limit, session ending, cross-day task, resume, reflection, lessons learned, mistake log, and memory candidate.

It must not trigger merely because a task is long. The user controls when closeout artifacts are created.

## Destination and File Safety

Before writing, resolve the task root using this precedence:

1. A path explicitly supplied by the user.
2. The verified repository or project root for the active task.
3. The current working directory only when it is clearly the task root.

If the destination is ambiguous and writing to the wrong location would be material, ask before writing. If no filesystem is available, return the requested artifact in the response.

When an artifact already exists, read it before editing. Update the current snapshot instead of blindly appending or overwriting unrelated content. Do not create duplicate lesson entries when an existing entry can be updated.

## Evidence Model

Every closeout must distinguish:

- `Verified`: supported by a current file, command result, external receipt, or explicit user confirmation.
- `Inferred`: a reasonable conclusion that has not been directly checked.
- `Unverified`: a claim that still needs confirmation.
- `Stale`: previously true state that may no longer be current.

Never convert an earlier conversational claim into current verification. Record the exact validation performed, its result, and what was not run. Do not expose secrets, tokens, credentials, private customer data, or unnecessary transcript content.

## Artifact Boundaries

### HANDOFF.md

`HANDOFF.md` is a replaceable current-state snapshot. It contains:

- last updated time and task scope;
- task goal and definition of done;
- verified completed work;
- current work in progress;
- blockers and unresolved questions;
- decisions still governing the task, with pointers to source files when available;
- exact next action;
- key files, locations, and external state;
- verification performed and verification still required;
- project-specific hazards that remain relevant;
- known unknowns.

It excludes postmortem analysis and generalized lessons.

### REFLECTION.md

Reflection is an event-level diagnostic record. Each supported correction contains:

- requested behavior;
- Codex's earlier judgment or action;
- correction evidence;
- observable cause category;
- impact;
- prevention instruction;
- confidence and remaining uncertainty.

Cause categories are: missing information, incorrect reasoning despite sufficient information, context loss, missing verification, tool or execution failure, instruction conflict, requirement change, communication mismatch, and indeterminate.

Do not describe a requirement change as an agent error. Do not claim completeness when earlier turns are unavailable.

### LESSONS.md

Lessons are normalized, reusable rules rather than incident narratives. Each lesson contains:

- stable title;
- applicability;
- failure pattern;
- preferred behavior;
- pre-action check;
- verification method;
- evidence or recurrence count;
- lifecycle state: candidate, validated, or promoted;
- related existing rule.

Promote a lesson when it is repeated, cross-project, validated later, or high-impact even if seen once. Project paths, temporary preferences, unverified assumptions, and expired state remain outside long-term memory.

Before adding a lesson, search the available lesson store and applicable instructions. Update a matching entry. If overlap or conflict is uncertain, preserve both as candidates and request review rather than silently merging them.

## Memory Authorization Gate

The Skill may generate memory candidates, but it must not write persistent system memory unless the user directly asks for that write or confirms a displayed proposal, the host environment supports it, and applicable host and project instructions permit it. Normal instruction authority always governs: a user memory-write request supplies intent only within the allowed scope and cannot override host, system, developer, or project restrictions. Existing long-term lessons never override current higher-authority instructions.

Show memory authorization evidence, the exact proposed change, deduplication result, confirmed target, persistence status, and any write receipt in the closeout report. Keep these transient operation details outside `LESSONS.md`.

## Task-Type Adapters

The artifact layout remains stable while verification changes by task type:

| Task type | Verify |
|---|---|
| Software | files, Git state, tests, build, deployment evidence |
| Writing | current draft, revision status, target audience, delivery format |
| Research | source provenance, evidence strength, unresolved claims |
| Knowledge base | processed scope, destinations, links, governance updates |
| External operations | submitted state, receipts, permissions, pending approvals |

## Resume Protocol

On resume, treat `HANDOFF.md` as a previous-session snapshot, not as the current source of truth. Recheck the relevant files, repository state, or external system; mark stale or conflicting claims; then begin with the first still-valid next action.

## Open-Source Surface

The repository will use the MIT License. The README will explain the three-layer model, installation path, explicit invocation examples, full-closeout behavior, safety boundaries, and contribution expectations. The installed Skill remains self-contained under `skills/codex-task-closeout`.

## Validation Strategy

Creation follows RED-GREEN-REFACTOR for process documentation:

1. Run no-guidance closeout scenarios and record exact failure patterns.
2. Write the minimum Skill and templates that address observed failures.
3. Run the same scenarios with the Skill and compare behavior.
4. Run variation scenarios across software, writing/research, missing context, and duplicate lessons.
5. Validate package metadata with the official Skill validator.
6. Ask an independent reviewer to check specification compliance and unnecessary scope.

## Acceptance Criteria

The release is acceptable only when:

- state, reflection, and lessons are not mixed;
- unverified claims remain visibly unverified;
- the Skill never silently writes persistent memory;
- the next session receives one executable next action;
- existing artifacts are read before update;
- resume behavior revalidates stale state;
- output follows the user's language;
- software, non-Git writing, missing-context, and lesson-conflict scenarios are handled;
- `quick_validate.py` succeeds;
- the source repository contains no personal paths, secrets, or machine-specific assumptions.
