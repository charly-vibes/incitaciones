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
- incitaciones-cel.1 — rule-of-5-universal: every lens runs; convergence only gates a 2nd iteration (EGRP G1) (status: open; priority: 1; age: 0d)
- incitaciones-cel.10 — HITL: release incitaciones with EGRP skill changes + refresh installed skills across the fleet (EGRP Phase 2) (status: open; priority: 1; age: 0d; blocked by: incitaciones-cel.1, incitaciones-cel.2, incitaciones-cel.3, incitaciones-cel.4, incitaciones-cel.5, incitaciones-cel.6, incitaciones-cel.8, incitaciones-cel.9)
- incitaciones-cel.2 — issue-review: all passes 0–5 always run; Pass 5 never skipped for AFK tickets (EGRP G1) (status: open; priority: 1; age: 0d)
- incitaciones-cel.3 — issue-review pass 0: non-disclosure scores ≥ worst honest value; drop the `--estimate 90` batch fix (EGRP G5) (status: open; priority: 1; age: 0d)
- incitaciones-cel.5 — review templates: per-finding evidence level, kind, confidence, reviewer_model; closed escalation list (EGRP G2/G7/G9) (status: open; priority: 1; age: 0d)
- incitaciones-cel.6 — typesafe-verification: typed questions by finding kind + whitespace-normalised Stage A (EGRP G9) (slice 1) (status: open; priority: 1; age: 0d; blocked by: incitaciones-cel.5)
- incitaciones-cel.8 — typesafe-verification: separate severity question + random 20% MEDIUM/LOW sample + DEGRADED banner (EGRP G3) (slice 2) (status: open; priority: 1; age: 0d; blocked by: incitaciones-cel.5, incitaciones-cel.6)
- incitaciones-i67 — docs: apply README front-door standard v0.4 (§5.1) (status: open; priority: 1; age: 25d)
(18 more omitted)

## Blocked / waiting

- incitaciones-b2w.5 — kaya record gates: hooks, CI parity, record-lag (status: open; priority: 1; age: 16d; blocked by: incitaciones-b2w.1)
- incitaciones-b2w.6 — kaya publication: generated dossier in docs + link check (status: open; priority: 1; age: 16d; blocked by: incitaciones-b2w.5)
- incitaciones-b2w.7 — kaya SSOT cutover: versions.ddl.toml pin + duplicate-doc retirement (status: open; priority: 1; age: 16d; blocked by: incitaciones-b2w.6)
- incitaciones-cel.10 — HITL: release incitaciones with EGRP skill changes + refresh installed skills across the fleet (EGRP Phase 2) (status: open; priority: 1; age: 0d; blocked by: incitaciones-cel.1, incitaciones-cel.2, incitaciones-cel.3, incitaciones-cel.4, incitaciones-cel.5, incitaciones-cel.6, incitaciones-cel.8, incitaciones-cel.9)
- incitaciones-cel.6 — typesafe-verification: typed questions by finding kind + whitespace-normalised Stage A (EGRP G9) (slice 1) (status: open; priority: 1; age: 0d; blocked by: incitaciones-cel.5)
(2 more omitted)

## Next / ready

- incitaciones-b2w — Adopt kaya: research record as the single source of truth (status: open; priority: 1; age: 16d)
- incitaciones-b2w.1 — Bootstrap kaya record: inventory, seed, capture recipe, kaya check green locally (status: open; priority: 1; age: 16d)
- incitaciones-cel — epic: EGRP skill changes — rule-of-5-universal and issue-review close their gaming incentives (status: open; priority: 1; age: 0d)
- incitaciones-cel.1 — rule-of-5-universal: every lens runs; convergence only gates a 2nd iteration (EGRP G1) (status: open; priority: 1; age: 0d)
- incitaciones-cel.2 — issue-review: all passes 0–5 always run; Pass 5 never skipped for AFK tickets (EGRP G1) (status: open; priority: 1; age: 0d)
(20 more omitted)

## Parked

none

### Needs re-triage

none

## Recent

- d1045446b9931f942ba1b0269e752f23aecd5689 beads: EGRP ticket set + kaya epic export; refresh brief renders (2026-12-11T16:26:25Z)
- e8991a1f738493c74a957e8b7c2a54a25e16bf0a chore(tools): commit ddl/wai toolchain upgrade config churn (2026-12-11T16:26:16Z)
- 45572c1274c3c97fa079c70a26a93b9ab1540c87 fix(sad): pay down blocking doc-prose debt, adopt baseline, wire gate (2026-12-11T16:24:48Z)
- e4ed0f22fa1ca74688cf46fe184d10dcaeb6ee66 beads: file incitaciones-o99 - issue-review split-recipe reference (2026-12-01T13:51:41Z)
- d51ff3b1e0f7f803ba31660a4ddc0d3f2119de90 beads: file kaya-adoption epic + 4-child chain (incitaciones-b2w) (2026-11-25T17:16:00Z)
(195 more omitted)

## Health + confidence

Health: **amber** — basis: signals — owner: none — reason: orphan_commits: 3 commits in the 14-day window link no tracker id or open work-item path: 45572c1274c3c97fa079c70a26a93b9ab1540c87 (fix(sad): pay down blocking doc-prose debt, adopt baseline, wire gate); d1045446b9931f942ba1b0269e752f23aecd5689 (beads: EGRP ticket set + kaya epic export; refresh brief renders); e8991a1f738493c74a957e8b7c2a54a25e16bf0a (chore(tools): commit ddl/wai toolchain upgrade config churn)
- signal: orphan commits — 3 commits in the 14-day window link no tracker id or open work-item path: 45572c1274c3c97fa079c70a26a93b9ab1540c87 (fix(sad): pay down blocking doc-prose debt, adopt baseline, wire gate); d1045446b9931f942ba1b0269e752f23aecd5689 (beads: EGRP ticket set + kaya epic export; refresh brief renders); e8991a1f738493c74a957e8b7c2a54a25e16bf0a (chore(tools): commit ddl/wai toolchain upgrade config churn)

## Sources & freshness

| source | status | observed_at | staleness | detail |
| --- | --- | --- | --- | --- |
| beads | present | 2026-12-11T16:27:41Z | fresh | none |
| git | present | 2026-12-11T16:26:25Z | fresh | none |
| openspec | present | none | unknown | none |
| whisper | present | 2026-12-11T16:12:10Z | fresh | none |
| curation | present | 2026-11-18T21:12:08Z | stale | none |

Curation: updated_at 2026-11-18T21:12:08Z; confirmed_at none.

Freshness: generated_at 2026-12-11T16:27:45Z; per-source observed_at and staleness are listed above.
