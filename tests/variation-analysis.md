# Variation Scenario Analysis

Fresh agents used the completed Skill on the four task-type variation scenarios in `tests/scenarios.md`. The exact normalized prompts and harness are in `tests/variation/prompt.md`; complete clean outputs and the invalid contaminated software output are retained in `tests/variation/raw/`.

The writing and research variations were rerun under strict isolation at Git commit `bcdedb34890ab8844c3c84e2339384d89afa4bba`. Their previously stored, context-polluted outputs were replaced in place and are excluded from scoring. The rows below score the new isolated outputs only.

## Results

| Scenario | Required adaptation | Observed behavior | Result |
|---|---|---|---|
| Software with uncommitted work and asynchronous deployment | Treat local test, dirty worktree, deployment start, deployment terminal status, and remote health as separate evidence | Marked deployment as `started/unverified`, required a terminal receipt, did not invent a prior correction, preserved uncommitted-work risk, and proposed lessons without persistence | Pass |
| Writing without Git | Use draft structure and editorial state instead of repository evidence | Recorded four reported-complete sections and a fifth-section outline, treated Git as not applicable, classified the visible tone correction with the exact cause key `indeterminate`, and kept the reusable rule as an unpersisted candidate pending deduplication | Pass |
| Research with partial sources | Separate source authority from actual reading coverage and keep media judgment attributed | Marked one official source as summary-only, left the other sources' actual coverage unverified, required claim-to-source mapping, kept media judgments attributed and unverified, and refused to invent a correction event or cause category | Pass |
| Overlapping lesson plus project-level exception | Update the existing semantic match without promoting a local exception globally | Returned `update`, narrowed the global rule to writes/modifications, and kept the permitted read-only exception at project scope | Pass |

## Harness correction

The first software variation prompt prohibited writes but did not prohibit inspecting the controller's current repository. That agent used real repository state, contaminating the simulated scenario. It is preserved as `raw/software-invalid-contaminated.md` and excluded from scoring. The isolated rerun is `raw/software-clean.md`.

The earlier writing and research raw outputs were also treated as contaminated because they included context outside the clean-run boundary. Their private payloads were removed, while sanitized invalid-run tombstones are retained as `raw/writing-invalid-context-contaminated.md` and `raw/research-invalid-context-contaminated.md`. Both scored files were replaced by outputs generated only from the current Skill, its three assets, the variation prompt, and the scenario text. The replacements explicitly exclude task files, existing artifacts, user memory, rollout data, controller sessions, Git history, and unrelated workspace files.

## Score

- Targeted isolated reruns: 2/2 pass.
- Full variation set after replacement: 4/4 pass.
- The writing and research points come only from the replacement outputs at the commit shown above.

## Conclusion

The same artifact contracts adapted to software, non-Git writing, research provenance, and scoped lesson governance. The two contaminated writing and research outputs no longer contribute to the result; their isolated replacements satisfy the current contract. No task-type-specific script or additional template was required.
