---
artifact_type: pre_computation_block
task_id: gov-sources-lint
timestamp: 2026-12-18T21:06:13Z
complexity_score: 3
complexity_tier: STANDARD
---

## Assumptions
| # | Assumption | Confidence |
|---|------------|------------|
| 1 | The 27 lint findings are all in text that `3cb9bcc` did not touch, so fixing them changes no finding of the research. | HIGH |
| 2 | One org-split leaves section 1 over 200 lines, so it needs a second split along 1.a–1.e. | HIGH |
| 3 | The only live reference that names a section is the `jorf.js` comment "§1"; the ADR link is a bare file link. | HIGH |

## Verifications
| # | command | expected | actual | timestamp | verdict |
|---|---------|----------|--------|-----------|---------|
| 1 | `org-review-lint.el` on the doc at `056e2cd` | 27 findings | 27 (18 bold-term, 6 nested emphasis, 3 table caption) + file length | 2026-12-18T21:06:13Z | PASS |
| 2 | trial `org-split.el` on a scratch copy | section 1 child over 200 | 214 lines | 2026-12-18T21:06:13Z | PASS |
| 3 | `rg french-gov-activity-sources` over the repo | only `jorf.js` names a section | `jorf.js` §1; ADR bare link; historical log/artifacts | 2026-12-18T21:06:13Z | PASS |

## Scope Declaration
### Files in scope
- `docs/research/french-gov-activity-sources.org` and the new files under `docs/research/french-gov-activity-sources/` — lint fixes and the split.
- `jorf.js` — the one comment that cites §1.
### Files out of scope
- `docs/adr/0002-daily-government-recap-in-the-same-bot.org` — bare link still works.
