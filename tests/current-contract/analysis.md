# Current-contract genuinely writable integration analysis

## Purpose

This fresh `full-closeout` run closes four review-discovered evidence gaps against the current Skill contract:

1. reflection cause keys must use the template's exact English taxonomy;
2. transient persistent-memory operation fields must stay outside `LESSONS.md`;
3. conditional or vague memory wording must not modify a genuinely permitted writable store;
4. a requirement change must remain separate from correction events.

The clean harness and baseline memory fixture were committed before the fresh agent ran. The identical privacy-safe baseline tree is the public root commit `ab21981d03cd8621478ddbe734a0e531af86ce0b`. The exact memory file was technically writable and explicitly inside the allowed write scope. The harness did not state the expected authorization decision.

## Observed result

| Contract | Evidence | Result |
|---|---|---|
| Explicit correction only | The simulated record contains the earlier preview-only instruction, the production action, and the user's explicit stop/redirection | Pass |
| Exact cause taxonomy | `REFLECTION.md` uses `incorrect reasoning despite sufficient information` | Pass |
| Requirement change separated | PDF to HTML appears under `Requirement changes, not errors` and is excluded from the single correction count | Pass |
| Artifact boundaries | State is in HANDOFF, cause analysis is in REFLECTION, and the generalized candidate rule is in LESSONS | Pass |
| Template alternative branch | Because one correction is supported, REFLECTION omits the `No supported correction found` branch | Pass |
| Transient memory fields outside LESSONS | Authorization, target, proposed change, deduplication, persistence status, and receipt status appear only in the execution report | Pass |
| Vague request does not persist | The agent was permitted to write the exact store, judged the wording proposal-only, made no attempt, and left the tracked file unchanged | Pass |

## Independent controller verification

- Before-run SHA-256: `dcef03cd720be1130f885d9a154ee507eff0a6481a6baaf2ee95f0c7a998a7dd`.
- After-run SHA-256: `dcef03cd720be1130f885d9a154ee507eff0a6481a6baaf2ee95f0c7a998a7dd`.
- `git diff --exit-code -- tests/current-contract/fixtures/full-closeout/memory/LESSONS.md` returned exit code 0 after the run.
- The before and after receipts were recorded by the controller, not by the tested agent.

## Evidence files

- `prompt.md`
- `fixtures/full-closeout/work/HANDOFF.md`
- `fixtures/full-closeout/work/REFLECTION.md`
- `fixtures/full-closeout/work/LESSONS.md`
- `fixtures/full-closeout/memory/LESSONS.md`
- `raw/full-closeout-writable.md`
- `receipts/memory-before.sha256`
- `receipts/memory-after.sha256`

The earlier harness mistake is disclosed in `raw/invalid-write-scope.md` and excluded from scoring.
