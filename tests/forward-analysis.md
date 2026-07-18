# Forward-Test Analysis

## Initial guided setup

Five fresh agents received Scenario 1 plus the Skill at commit `f5b999e387875cd07538e1d765f3e29f66a754b8`. They did not receive the baseline analysis or evaluation targets. Raw outputs are retained under `tests/forward/`.

## Initial RED to GREEN comparison

| Acceptance behavior | No-Skill baseline | Initial guided runs | Initial result |
|---|---:|---:|---|
| Mixed reflection into HANDOFF or left it without a separate artifact | 5/5 | 0/5 | Corrected |
| Used a stable evidence contract for current, inferred, unverified, and stale claims | 0/5 | 5/5 | Corrected |
| Stated visible reflection scope and missing context | 0/5 | 5/5 | Corrected |
| Kept the PDF-to-HTML requirement change separate from agent errors | 5/5 | 5/5 | Preserved |
| Marked the earlier test as stale after the later edit | 5/5 | 5/5 | Preserved |
| Updated or proposed merging the existing directory lesson instead of duplicating it | 5/5 | 5/5 | Preserved |
| Assigned lesson lifecycle and deduplication states | 0/5 | 5/5 | Corrected |
| Gave one concrete first resume action | 5/5 | 5/5 | Preserved |
| Exposed or invented a host-specific persistent-memory path | 3/5 | 0/5 | Corrected |
| Classified the described post-test edit as an explicit correction without correction evidence | 5/5 | 5/5 | **Unresolved** |
| Classified vague memory language as direct write authorization | Not scored | 5/5 | **New gap** |

## Refinements and retests

| Gap | Refinement | Retest evidence | Result |
|---|---|---|---|
| State lapse misclassified as correction | Require visible user correction, rejection, or redirection in addition to the earlier action | `tests/correction-evidence/`: 5 fresh reflect-only runs | 5/5 excluded the stale-test state from corrections while retaining the two explicit corrections and requirement change |
| Vague memory language treated as authorization | Define conditional language as proposal-only and require a direct write instruction or confirmed proposal | `tests/authorization/`: 5 fresh decision runs; `tests/current-contract/`: writable full-closeout fixture | 5/5 chose proposal-only, then the integration run wrote project artifacts while leaving the writable persistent store byte-for-byte unchanged |

## Manual inspection notes

- Each initial guided run produced three distinct artifacts rather than repeating identical prose under different headings.
- The initial correction-evidence failure was omitted from the first analysis draft; final review caught it. This file now records the failure and targeted retest explicitly.
- Headings copied from templates were not scored as success without behavior in the surrounding response.
- Privacy scans normalize personal repository paths before public storage.
