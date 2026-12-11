# Project status brief

## Purpose / current state

none

## Focus

none

## In flight

- incitaciones-17q — [security] Rotate OPENROUTER_API_KEY leaked inline in pi session transcripts + scrub session stores (status: in_progress; priority: 1; age: 53d)
- incitaciones-b2w — Adopt kaya: research record as the single source of truth (status: open; priority: 1; age: 16d)
- incitaciones-b2w.1 — Bootstrap kaya record: inventory, seed, capture recipe, kaya check green locally (status: open; priority: 1; age: 16d)
- incitaciones-b2w.5 — kaya record gates: hooks, CI parity, record-lag (status: open; priority: 1; age: 16d; blocked by: incitaciones-b2w.1)
- incitaciones-b2w.6 — kaya publication: generated dossier in docs + link check (status: open; priority: 1; age: 16d; blocked by: incitaciones-b2w.5)
- incitaciones-b2w.7 — kaya SSOT cutover: versions.ddl.toml pin + duplicate-doc retirement (status: open; priority: 1; age: 16d; blocked by: incitaciones-b2w.6)
- incitaciones-cel — epic: EGRP skill changes — rule-of-5-universal and issue-review close their gaming incentives (status: open; priority: 1; age: 0d)
- incitaciones-cel.10 — HITL: release incitaciones with EGRP skill changes + refresh installed skills across the fleet (EGRP Phase 2) (status: open; priority: 1; age: 0d; blocked by: incitaciones-cel.6, incitaciones-cel.8)
- incitaciones-cel.6 — typesafe-verification: typed questions by finding kind + whitespace-normalised Stage A (EGRP G9) (slice 1) (status: in_progress; priority: 1; age: 0d)
- incitaciones-cel.8 — typesafe-verification: separate severity question + random 20% MEDIUM/LOW sample + DEGRADED banner (EGRP G3) (slice 2) (status: open; priority: 1; age: 0d; blocked by: incitaciones-cel.6)
- incitaciones-i67 — docs: apply README front-door standard v0.4 (§5.1) (status: open; priority: 1; age: 25d)
- incitaciones-m1l — Restore npm publication for tagged v0.14.3 (status: open; priority: 1; age: 43d)
- incitaciones-1r7 — Decide install-layer policy: router member skills ship standalone next to their router (status: open; priority: 2; age: 87d)
- incitaciones-22y — Fix lefthook check-links false positives (59 broken-link reports in research-*.md) (status: open; priority: 2; age: 102d)
- incitaciones-2w4 — Measure paired next/renew savings with deduplicated replay cases (status: open; priority: 2; age: 43d)
(12 more omitted)

## Blocked / waiting

- incitaciones-b2w.5 — kaya record gates: hooks, CI parity, record-lag (status: open; priority: 1; age: 16d; blocked by: incitaciones-b2w.1)
- incitaciones-b2w.6 — kaya publication: generated dossier in docs + link check (status: open; priority: 1; age: 16d; blocked by: incitaciones-b2w.5)
- incitaciones-b2w.7 — kaya SSOT cutover: versions.ddl.toml pin + duplicate-doc retirement (status: open; priority: 1; age: 16d; blocked by: incitaciones-b2w.6)
- incitaciones-cel.10 — HITL: release incitaciones with EGRP skill changes + refresh installed skills across the fleet (EGRP Phase 2) (status: open; priority: 1; age: 0d; blocked by: incitaciones-cel.6, incitaciones-cel.8)
- incitaciones-cel.8 — typesafe-verification: separate severity question + random 20% MEDIUM/LOW sample + DEGRADED banner (EGRP G3) (slice 2) (status: open; priority: 1; age: 0d; blocked by: incitaciones-cel.6)
(1 more omitted)

## Next / ready

- incitaciones-b2w — Adopt kaya: research record as the single source of truth (status: open; priority: 1; age: 16d)
- incitaciones-b2w.1 — Bootstrap kaya record: inventory, seed, capture recipe, kaya check green locally (status: open; priority: 1; age: 16d)
- incitaciones-cel — epic: EGRP skill changes — rule-of-5-universal and issue-review close their gaming incentives (status: open; priority: 1; age: 0d)
- incitaciones-i67 — docs: apply README front-door standard v0.4 (§5.1) (status: open; priority: 1; age: 25d)
- incitaciones-m1l — Restore npm publication for tagged v0.14.3 (status: open; priority: 1; age: 43d)
(14 more omitted)

## Parked

none

### Needs re-triage

none

## Recent

- 2d29a93341d27021dd66cf53ccaac225ee398b7d beads: close EGRP wave B (cel.5, cel.9) with evidence; export + brief renders (2026-12-11T16:52:14Z)
- 3f783532a05cf344663821fddc858cec6254302b feat(review,issues): closed five-item escalation list replaces open-ended ESCALATE/NEEDS_HUMAN (EGRP G7) (incitaciones-cel.9) (2026-12-11T16:51:50Z)
- 828c18d8452dd04f626632dc822c6cfd3f90d3af feat(review): structured finding record with evidence level, kind, confidence, reviewer_model (EGRP G2/G9) (incitaciones-cel.5) (2026-12-11T16:51:46Z)
- e6ff96c05a5b84e3165850c07a08a812437b944e beads: close EGRP wave A (cel.1-cel.4) with evidence; export + brief renders (2026-12-11T16:49:13Z)
- a6170253e7c9615479c138168272ed3771efa7e2 feat(review): examples carry quoted evidence and honest severity (incitaciones-cel.4) (2026-12-11T16:49:01Z)
(195 more omitted)

## Health + confidence

Health: **amber** — basis: signals — owner: none — reason: orphan_commits: 8 commits in the 14-day window link no tracker id or open work-item path: 29173ac30d1f17ac615d193df103491d486b0c67 (beads: claim EGRP wave A+B tickets (cel.1,cel.2,cel.3,cel.4,cel.5,cel.9)); 2d29a93341d27021dd66cf53ccaac225ee398b7d (beads: close EGRP wave B (cel.5, cel.9) with evidence; export + brief renders); 45572c1274c3c97fa079c70a26a93b9ab1540c87 (fix(sad): pay down blocking doc-prose debt, adopt baseline, wire gate); d1045446b9931f942ba1b0269e752f23aecd5689 (beads: EGRP ticket set + kaya epic export; refresh brief renders); e22b92927269ac384b30d345e31589085a2a93f9 (beads: file craft-patterns red tickets (renew marker, close budget) found by just ci); e6ff96c05a5b84e3165850c07a08a812437b944e (beads: close EGRP wave A (cel.1-cel.4) with evidence; export + brief renders); e8991a1f738493c74a957e8b7c2a54a25e16bf0a (chore(tools): commit ddl/wai toolchain upgrade config churn); f42979299251211cc6824a9c7e0fd6ca40f5d18a (chore(wai): close session state - sad gate landing + housekeeping handoff)
- signal: orphan commits — 8 commits in the 14-day window link no tracker id or open work-item path: 29173ac30d1f17ac615d193df103491d486b0c67 (beads: claim EGRP wave A+B tickets (cel.1,cel.2,cel.3,cel.4,cel.5,cel.9)); 2d29a93341d27021dd66cf53ccaac225ee398b7d (beads: close EGRP wave B (cel.5, cel.9) with evidence; export + brief renders); 45572c1274c3c97fa079c70a26a93b9ab1540c87 (fix(sad): pay down blocking doc-prose debt, adopt baseline, wire gate); d1045446b9931f942ba1b0269e752f23aecd5689 (beads: EGRP ticket set + kaya epic export; refresh brief renders); e22b92927269ac384b30d345e31589085a2a93f9 (beads: file craft-patterns red tickets (renew marker, close budget) found by just ci); e6ff96c05a5b84e3165850c07a08a812437b944e (beads: close EGRP wave A (cel.1-cel.4) with evidence; export + brief renders); e8991a1f738493c74a957e8b7c2a54a25e16bf0a (chore(tools): commit ddl/wai toolchain upgrade config churn); f42979299251211cc6824a9c7e0fd6ca40f5d18a (chore(wai): close session state - sad gate landing + housekeeping handoff)

## Sources & freshness

| source | status | observed_at | staleness | detail |
| --- | --- | --- | --- | --- |
| beads | present | 2026-12-11T16:52:30Z | fresh | none |
| git | present | 2026-12-11T16:52:14Z | fresh | none |
| openspec | present | none | unknown | none |
| whisper | present | 2026-12-11T16:36:25Z | fresh | none |
| curation | present | 2026-11-18T21:12:08Z | stale | none |

Curation: updated_at 2026-11-18T21:12:08Z; confirmed_at none.

Freshness: generated_at 2026-12-11T16:52:37Z; per-source observed_at and staleness are listed above.
