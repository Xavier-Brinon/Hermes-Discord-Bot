---
artifact_type: verification_matrix
task_id: gov-sources-lint
timestamp: 2026-12-18T21:06:13Z
complexity_score: 3
complexity_tier: STANDARD
---

## Matrix
| Subtask | Pass criterion | Test case | Outcome |
|---------|----------------|-----------|---------|
| Lint fixes | `org-review-lint.el` prints no bold-term, nested-emphasis or table-caption finding | lint on the doc before the split | PASS |
| Split | index and every child lint clean, file-length included | lint on all 11 Org files | PASS |
| Content kept | every word of the pre-split body is in a child or the index; only recaps, titles and the Contents heading are new | word-multiset diff, pre-split vs index + children | PASS |
| Links | every `file:` link in the index files resolves; `jorf.js` names an existing file | `test -e` per link target | PASS |
| NFC names | git records the accented paths precomposed | `git ls-files -z \| xxd` shows `c3a9`, no `cc81` | PASS |
| Rendering | every description-list term survives export; no literal `::` left in a body | ASCII export of the Unverified, 1.d and TL;DR children | PASS |
| No regression | test suite and eslint pass | `aube run test` 192/192, `aube run lint` 0 errors | PASS |
