---
artifact_type: simplicity_review
task_id: gov-sources-lint
timestamp: 2026-12-18T21:06:13Z
complexity_score: 3
complexity_tier: STANDARD
---

## Simplest Possible Solution
Fix each flagged element in place (bold term to description list, one emphasis marker, a caption per table), then split with org-review's own `org-split.el` and write one recap per contents entry.

## Abstinence List (not added, intentional)
- `#+org_review_skip: file-length` — for files long on purpose; this doc is long only because it grew.
- Converting unflagged bold leads or prose references to links — rewording beyond the lint.
- Renaming the split's accented file names to ASCII — the tool's own names, NFC in git.

## Line-Count Budget
| Target | Actual | Delta |
|--------|--------|-------|
|      0 |      1 |    +1 |

Source budget covers code only: 1 comment line in `jorf.js`. Docs excluded.

## Simplify Triggers (detected)
- None.
