---
artifact_type: change_boundary
task_id: gov-sources-lint
timestamp: 2026-12-18T21:06:13Z
complexity_score: 3
complexity_tier: STANDARD
---

## File Touch List
| Path | Why | Expected change type |
|------|-----|----------------------|
| `docs/research/french-gov-activity-sources.org` | Lint fixes, then becomes the split index with a recap per entry | modify |
| `docs/research/french-gov-activity-sources/1-journal-officiel-lois-et-décrets-jorf.org` | Index of section 1, split again: over 200 lines alone | create |
| `docs/research/french-gov-activity-sources/1-journal-officiel-lois-et-décrets-jorf/1-a-dila-open-data-dumps-jorf-and-jorfsimple.org` | Section 1.a, moved whole | create |
| `docs/research/french-gov-activity-sources/1-journal-officiel-lois-et-décrets-jorf/1-b-légifrance-api-via-piste.org` | Section 1.b, moved whole | create |
| `docs/research/french-gov-activity-sources/1-journal-officiel-lois-et-décrets-jorf/1-c-publication-days-and-volumes.org` | Section 1.c, moved whole | create |
| `docs/research/french-gov-activity-sources/1-journal-officiel-lois-et-décrets-jorf/1-d-recommendation-for-v1-dila-jorfsimple-night-increment.org` | Section 1.d, moved whole | create |
| `docs/research/french-gov-activity-sources/1-journal-officiel-lois-et-décrets-jorf/1-e-légifrance-website.org` | Section 1.e, moved whole | create |
| `docs/research/french-gov-activity-sources/2-conseil-des-ministres-compte-rendu.org` | Section 2, moved whole | create |
| `docs/research/french-gov-activity-sources/3-later-phase-brief.org` | Section 3, moved whole | create |
| `docs/research/french-gov-activity-sources/tl-dr-recommendation.org` | TL;DR section, moved whole | create |
| `docs/research/french-gov-activity-sources/unverified-could-not-confirm.org` | Unverified section, moved whole | create |
| `jorf.js` | Comment that cites §1 now names the section 1 index | modify |
| `SESSION_LOG.md` | Pre-/Post-Flight journal entry | modify |
| `METRICS.md` | Regenerated adherence rollup | modify |
| `.artifacts/gov-sources-lint/pre_computation_block.md` | Skill artifact | create |
| `.artifacts/gov-sources-lint/simplicity_review.md` | Skill artifact | create |
| `.artifacts/gov-sources-lint/change_boundary.md` | Skill artifact | create |
| `.artifacts/gov-sources-lint/verification_matrix.md` | Skill artifact | create |
| `.artifacts/gov-sources-lint/adherence_report.md` | Review Gate report | create |

## Out-of-Bound List
- `docs/adr/0002-daily-government-recap-in-the-same-bot.org` — its bare file link still reaches the index; no change needed.
- `SESSION_LOG.md` line 1489 and `.artifacts/jorf-night-file`, `.artifacts/veille-adr` — historical records that name the old path; they stay as written.
- Research wording — the doc's findings stand as dated on 2026-10-15; nothing is reworded beyond each lint fix.

## Creation Order
1. Lint fixes in `docs/research/french-gov-activity-sources.org` — before the split, so each fix lands once.
2. `docs/research/french-gov-activity-sources/*.org` — org-split of the fixed doc.
3. `docs/research/french-gov-activity-sources/1-journal-officiel-lois-et-décrets-jorf/*.org` — second split of section 1, still over 200 lines.

## Orthogonal Issues (noticed, skipped)
- Prose cross-references ("see 1.e", "§3.c", "see Unverified") now point to sections in other files; they are prose, not links, and still name a section the index lists — why not now: turning them into links rewords the research.
- `git diff --name-only` quotes non-ASCII paths unless `core.quotepath=false`, so `scope-adherence.sh` sees the accented child paths as bleed; this run passes `core.quotepath=false` through the environment — why not now: a tooling fix, its own ticket.
- Unflagged bold leads stay in lists the lint does not flag (Night/Evening, 1.c volumes, the Élysée RSS item) — why not now: lint-clean already, and converting them is rewording. The exception is the Unverified list, converted whole so it stays one description list.

## Orphan Tracking
- None: no code symbol changes.
