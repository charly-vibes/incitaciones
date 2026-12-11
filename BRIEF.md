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
- incitaciones-i67 — docs: apply README front-door standard v0.4 (§5.1) (status: open; priority: 1; age: 25d)
- incitaciones-m1l — Restore npm publication for tagged v0.14.3 (status: open; priority: 1; age: 43d)
- incitaciones-1r7 — Decide install-layer policy: router member skills ship standalone next to their router (status: open; priority: 2; age: 87d)
- incitaciones-22y — Fix lefthook check-links false positives (59 broken-link reports in research-*.md) (status: open; priority: 2; age: 102d)
- incitaciones-2w4 — Measure paired next/renew savings with deduplicated replay cases (status: open; priority: 2; age: 43d)
- incitaciones-96j — renew skill (session/references/renew) missing remediation-routing craft pattern (status: open; priority: 2; age: 0d)
- incitaciones-ajp — Monitor router trigger behavior in live sessions; tune descriptions on evidence (status: open; priority: 2; age: 87d)
- incitaciones-anf — just validate / pre-commit hook flakes: random file reported missing a frontmatter field it has (status: open; priority: 2; age: 63d)
(8 more omitted)

## Blocked / waiting

- incitaciones-b2w.5 — kaya record gates: hooks, CI parity, record-lag (status: open; priority: 1; age: 16d; blocked by: incitaciones-b2w.1)
- incitaciones-b2w.6 — kaya publication: generated dossier in docs + link check (status: open; priority: 1; age: 16d; blocked by: incitaciones-b2w.5)
- incitaciones-b2w.7 — kaya SSOT cutover: versions.ddl.toml pin + duplicate-doc retirement (status: open; priority: 1; age: 16d; blocked by: incitaciones-b2w.6)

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

- 79761d8a83302c1fb44717a9e40bf3159edc1224 chore(skills): regen catalog with installed-version npm:0.16.0 (incitaciones-cel.10) (2026-12-11T17:14:57Z)
- 4145b1d7666af002c348c384e0088d6abd9d5782 0.16.0 (2026-12-11T17:14:41Z)
- 7d30abe863015ab5b079b42bb44809a265c56939 docs(changelog): finalize 0.16.0 — EGRP skill changes (incitaciones-cel.10) (2026-12-11T17:14:37Z)
- ecca0afb49182cc2119b381370a48dbdf4669ddf chore(skills): regenerate skills catalog + pi resources from EGRP distilled changes (2026-12-11T16:59:21Z)
- 660d6dcee6985f59d3b1456f22d48b53ab07104f beads: close incitaciones-cel.7 with evidence; export + brief renders (2026-12-11T16:59:06Z)
(195 more omitted)

## Health + confidence

Health: **amber** — basis: signals — owner: none — reason: orphan_commits: 10 commits in the 14-day window link no tracker id or open work-item path: 29173ac30d1f17ac615d193df103491d486b0c67 (beads: claim EGRP wave A+B tickets (cel.1,cel.2,cel.3,cel.4,cel.5,cel.9)); 2d29a93341d27021dd66cf53ccaac225ee398b7d (beads: close EGRP wave B (cel.5, cel.9) with evidence; export + brief renders); 4145b1d7666af002c348c384e0088d6abd9d5782 (0.16.0); 45572c1274c3c97fa079c70a26a93b9ab1540c87 (fix(sad): pay down blocking doc-prose debt, adopt baseline, wire gate); d1045446b9931f942ba1b0269e752f23aecd5689 (beads: EGRP ticket set + kaya epic export; refresh brief renders); e22b92927269ac384b30d345e31589085a2a93f9 (beads: file craft-patterns red tickets (renew marker, close budget) found by just ci); e6ff96c05a5b84e3165850c07a08a812437b944e (beads: close EGRP wave A (cel.1-cel.4) with evidence; export + brief renders); e8991a1f738493c74a957e8b7c2a54a25e16bf0a (chore(tools): commit ddl/wai toolchain upgrade config churn); ecca0afb49182cc2119b381370a48dbdf4669ddf (chore(skills): regenerate skills catalog + pi resources from EGRP distilled changes); f42979299251211cc6824a9c7e0fd6ca40f5d18a (chore(wai): close session state - sad gate landing + housekeeping handoff)
- signal: orphan commits — 10 commits in the 14-day window link no tracker id or open work-item path: 29173ac30d1f17ac615d193df103491d486b0c67 (beads: claim EGRP wave A+B tickets (cel.1,cel.2,cel.3,cel.4,cel.5,cel.9)); 2d29a93341d27021dd66cf53ccaac225ee398b7d (beads: close EGRP wave B (cel.5, cel.9) with evidence; export + brief renders); 4145b1d7666af002c348c384e0088d6abd9d5782 (0.16.0); 45572c1274c3c97fa079c70a26a93b9ab1540c87 (fix(sad): pay down blocking doc-prose debt, adopt baseline, wire gate); d1045446b9931f942ba1b0269e752f23aecd5689 (beads: EGRP ticket set + kaya epic export; refresh brief renders); e22b92927269ac384b30d345e31589085a2a93f9 (beads: file craft-patterns red tickets (renew marker, close budget) found by just ci); e6ff96c05a5b84e3165850c07a08a812437b944e (beads: close EGRP wave A (cel.1-cel.4) with evidence; export + brief renders); e8991a1f738493c74a957e8b7c2a54a25e16bf0a (chore(tools): commit ddl/wai toolchain upgrade config churn); ecca0afb49182cc2119b381370a48dbdf4669ddf (chore(skills): regenerate skills catalog + pi resources from EGRP distilled changes); f42979299251211cc6824a9c7e0fd6ca40f5d18a (chore(wai): close session state - sad gate landing + housekeeping handoff)

## Sources & freshness

| source | status | observed_at | staleness | detail |
| --- | --- | --- | --- | --- |
| beads | present | 2026-12-11T17:24:35Z | fresh | none |
| git | present | 2026-12-11T17:14:57Z | fresh | none |
| openspec | present | none | unknown | none |
| whisper | present | 2026-12-11T16:36:25Z | fresh | none |
| curation | present | 2026-11-18T21:12:08Z | stale | none |

Curation: updated_at 2026-11-18T21:12:08Z; confirmed_at none.

Freshness: generated_at 2026-12-11T17:24:35Z; per-source observed_at and staleness are listed above.
