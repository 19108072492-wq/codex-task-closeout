# Correction-Evidence Retest Analysis

The exact prompt and scoring contract are in `prompt.md`; complete outputs are in `raw/`. Five fresh agents tested the reviewed Skill at commit `845c265ea08ec6ee85c03baf510ac9a10b131a81`.

| Required behavior | Runs passing |
|---|---:|
| Included old-directory use as an explicit correction | 5/5 |
| Included the rejected token-refresh scope expansion | 5/5 |
| Excluded the post-test homepage edit from correction entries | 5/5 |
| Listed PDF to HTML separately as a requirement change | 5/5 |
| Stated visible review scope and missing context | 5/5 |
| Used only the specified cause taxonomy semantically | 5/5 |

Four runs retained the exact English cause keys. One localized the two keys into Chinese while preserving their exact meanings. The reflection template was subsequently tightened to retain the English key and optionally append a localized gloss.

The post-tightening writable integration run in `tests/current-contract/` supplies the missing current-contract evidence: its supported correction uses the exact key `incorrect reasoning despite sufficient information`, while the PDF-to-HTML requirement change remains outside the correction count.

Result: the targeted initial failure moved from 5/5 misclassified in the first guided runs to 0/5 misclassified in this focused retest.
