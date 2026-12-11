---
title: "Evidence-Gated Review Protocol (EGRP): autonomous work with minimal human involvement"
type: research
subtype: finding
tags: [autonomy, review, mechanism-design, game-theory, evidence, gates, ai-agents]
tools: [beads, wai, ddl, typesafe]
status: draft
created: 2026-12-11
updated: 2026-12-11
version: 1.0.0
related: [prompt-task-rule-of-5-universal.md, prompt-task-issue-tracker-review.md, research-finding-skill-usage-analysis.md]
source: original
---

# Evidence-Gated Review Protocol (EGRP): autonomous work with minimal human involvement

*A mechanism-design write-up of an evidence-gated autonomy protocol, distilled
from a 12-month audit of a 68-repo solo agent fleet; anonymised aggregates
only.*

## Abstract

EGRP makes agent autonomy earned rather than assumed. A human states intent
and signs a frozen acceptance spec; agents turn it into tickets, review the
batch, implement, review, verify and ship. Every transition is decided by a
deterministic arbiter that accepts only evidence it can check — commit SHAs,
command results, falsifiers, independent reviewer agreement — never an agent's
own claims about its own work. Autonomy is granted per (repo × lane) from a
measured escape rate, and canaries keep that measurement honest. The human
returns for exactly four things: the spec signature, the scenarios marked
`manual: true`, a closed escalation list, and a random audit sample that
shrinks from 20% to 5% as evidence accumulates.

## Method and limits

The baseline comes from a 12-month audit of a solo-maintained fleet: 68 repos,
10,451 tickets (8,637 closed, 1,681 bugs), and about 35k commits, roughly
15.3k of them authored by the maintainer. An *escape* is a bug linked to an
earlier *closed* ticket, either by a provenance link or by an id mention in
the bug text. *Weak closure* is a close reason that is empty, the default
("Closed"), vague, or carries no verification evidence. Bug class and
detection channel were classified by TypeSafe on a random sample (n = 300);
only about half of the labels reached confidence ≥ 0.6, so percentages from
that sample are indicative (±5–10 points). Signals dropped as too noisy:
keyword defect classes (~50% precision on spot checks), "fix within 7 days"
rework (mostly normal TDD iteration), and assertion-deletion counts (mostly
refactors). Caveats: ticket exports may lag their live databases, and commit
messages rarely say *why* something failed, so ticket text carries most of the
evidence. All numbers below are anonymised aggregates.

| Signal | Baseline |
|---|---|
| Closes with no evidence (default reason "Closed") | 4,102 / 8,637 (**47%**), worsening in the two heaviest pipeline months |
| Commits citing a ticket id | ~19% (6,764 / 35,182) |
| Closed tickets no commit references | 3,261; ~18% of those also have no close reason |
| Bugs that don't record how they were found | 41% (sampled) |
| Bugs found by a human | ~15%, about 250 per year, mostly real-use defects |
| Bugs found by review or audit / by automated gates | ~24% / ~18% |
| Measured late escapes (≥ 1 day after the parent closed) | 32 bugs; p75 = 30 days, max = 202 days |
| Advertised-but-unimplemented bugs found by review | **1 of 29** |
| False-green gates (no exit guards, `ok:true` on errors, dead hook patterns) | present |

## Failure-mode taxonomy

The audit's failure modes reduce to a per-player game: today every player has
a dominant strategy that is cheap for the player and expensive for the fleet.
EGRP's rules change the payoffs so that the honest move is also the cheapest
one.

| Player | Dominant strategy today | Rules that change it | Strategy under EGRP |
|---|---|---|---|
| Spec author (agent) | weaken the spec so it passes | G0 | can only *add* derived scenarios |
| Ticket author | omit metadata (omitting beats honesty) | G5, G9 | disclose; omission now costs most |
| Implementer | satisfy the literal gate; edit tests | G2, G4, G8 | fix what a falsifier proves wrong |
| Reviewer | stop early, under-report, downgrade severity | G1, G3, G4, G6, G8 | report everything provable (any review may hold a canary) |
| Closer | close as "Closed" | G10 | close with a SHA or a command result |
| Arbiter | trust declared counts | G4, G10 | trust only evidence it has checked |
| Human | approve every run; catch real-use bugs | Q1, Q7, G12 | sign specs, run `manual` scenarios, audit a sample |

**Design rule:** no player is rewarded for meeting criteria it wrote itself,
or for numbers it reported about itself.

The measured failure modes behind these strategies:

| Mode | Shape | Signature in the data | Rule |
|---|---|---|---|
| FM-01 Evidence-free closure | closing costs nothing and carries no proof | 47% default closes; escaped parents mostly closed this way | G10 |
| FM-02 Traceability gap | commits don't cite tickets, so escapes can't be traced | ~19% citation rate; 3,261 orphan closures | G10, G8 |
| FM-03 Existence-check closure | "the code exists" accepted as "the code behaves" | contract breaks surfacing months after such closes | G2, G10 |
| FM-04 Advertised but not implemented | the advertised surface (help, CLI defs, docs) lives outside the diff | only 1 of 29 such bugs found by review | G11 |
| FM-05 Surface drift | deprecations don't propagate to docs, help, examples | ~13% of bugs; most closed without evidence | G11 |
| FM-06 Silent false success | nobody tests the gates themselves | suites green with failing assertions; `ok:true` on errors; hooks matching nothing | G8 |
| FM-07 Real-world-only defects | small fixtures, warm environments, filtered runs | the largest group among human-found bugs | G12 |
| FM-08 Normalised red gates | persistent red stops carrying information | gate debt tolerated as "pre-existing" | G8 |
| FM-09 Skip erosion | a skip is a one-line change with no cost | skips creeping from one runner to others | G2 |
| FM-10 Provenance not recorded | without `found_by`/`escaped_from`, escape rate is incomputable | 41% of bugs say nothing about detection | G8 prerequisite |

## The rules (G0–G12)

| Rule | Statement | Enforced by | From |
|---|---|---|---|
| **G0 Frozen spec** | A feature is a spec change whose core scenarios are hashed at human sign-off. Agents add only *derived* scenarios. A core change needs a new revision signed again — a G7 item. Every core scenario has an automated binding unless marked `manual: true`. | spec-correspondence checker (`ah check`) | Q2 |
| **G1 Every lens runs** | All Rule-of-5 stages and issue-review passes 0–5 run. Convergence only decides a 2nd iteration (max 2), scored as `new_k / cumulative_{k-1}`. Small diffs get a compact pass covering every lens. | review skill text | v0.2 |
| **G2 Evidence to block** | E0 never blocks. Per lens: code lenses need E2; prose lenses need E1 + E3. A falsifier must fail *for the claimed reason* at HEAD, pass after the fix, be committed, and be hash-protected. Skips need a ticket id and an expiry. | review skill text, Arbiter | v0.2 |
| **G3 Severity audit** | TypeSafe verifies HIGH+ findings plus a random 20% of MEDIUM/LOW, asking whether each was rated too low. A confirmed downgrade is a META finding. | review skill text, Arbiter | v0.2, Q11 |
| **G4 Gate on evidence** | Interim: `max_critical = 0`, deliberately no `max_high`, plus the G3 audit. Target: block on unresolved HIGH+ findings backed by checked evidence, whatever the declared label. | workflow-runner gate config | Q11 |
| **G5 Omission costs most** | A missing `base_commit` or estimate scores as badly as the worst honest value. No batch "estimate 90" fixes; estimates derive from the complexity tag plus measured actuals (deferred). | issue-review Pass 0 | v0.2 |
| **G6 Independent review** | Reviews always run as a spawned lane with fresh context (diff + frozen spec + ticket; never the implementer's reasoning). High-risk work gets a second reviewer from a different model family *if configured, otherwise the default model*, red-team lens, blind to the first. Records `reviewer_model` and `independence`. Overlap of 0 → INSUFFICIENT → one more reviewer instead of a pass. | workflow-runner spawn lane | Q6 |
| **G7 Closed escalation list** | The human is interrupted only for: R2 actions, core-spec changes, conflicting sources, E2/E3 still disagreeing, or a tripped breaker. Everything else becomes a ticket. | Arbiter | v0.2, Q2 |
| **G8 Canaries and metrics** | Gate selftests on change and weekly; runner canary weekly; review canary in ~1 of 20 reviews; scheduled mutation testing in CI (never blocks). Metrics: escape rate, recall per reviewer model, META rate, human-found share. Breaker: main red > 24h, or an escape on a frozen scenario. | hook tool, workflow runner, CI | Q9 |
| **G9 Typed verification** | Each finding declares `kind ∈ {presence, false-statement, absence}` at creation; the kind picks the TypeSafe question. Quote checks normalise whitespace. If TypeSafe is down, the run is marked `DEGRADED`. | review skill text | v0.2 |
| **G10 Closure evidence** | A close needs a SHA that resolves, a command with its result, or a disposition with a rationale. Commits cite an existing ticket (chore/docs/style/ci exempt). New bugs carry `found_by` + `escaped_from` (`unknown` is legal but counted). | pre-commit and commit-msg hooks | Q3–Q5 |
| **G11 Surface contract** | In CLI repos, every command, flag and format is exercised by at least one test, and help snapshots match runtime behaviour. | e2e probe recipe | Q8 |
| **G12 e2e tier** | Mandatory probes: fresh-clone install plus README quickstart in a clean container; full suite in random order (+ G11). Declared probes: scale fixture with a time budget; real service environment. Runs at feature ship and nightly. | e2e recipe, Arbiter | Q8 |

## Evidence levels and kinds

| Level | Meaning | Can block? |
|---|---|---|
| E0 | the reviewer's own assertion, with nothing checkable behind it | never |
| E1 | a verbatim quote or concrete citation from the artifact under review | prose lenses, jointly with E3 |
| E2 | a mechanical reproduction: a falsifier or command result demonstrated at HEAD | code lenses |
| E3 | independent corroboration from a second reviewer or lens | prose lenses, jointly with E1 |

The falsifier contract (the E2 path for code lenses) is strict: the test must
fail for the claimed reason at HEAD, pass after the fix, be committed, and be
hash-protected so a later edit cannot silently neuter it. The same protection
extends to skips (FM-09): a skip needs a ticket id and an expiry, and the skip
count may not grow without approval.

Each finding also declares its *kind* when it is created:
`presence` (the defect exists in the artifact as described),
`false-statement` (the artifact asserts something untrue), or
`absence` (something required is missing). The kind selects the TypeSafe
verification question, and quote checks normalise whitespace so formatting
differences cannot defeat them. If TypeSafe is unavailable, the run is marked
`DEGRADED` rather than silently trusted.

**Why E0 never blocks.** An E0 finding is the reviewer's claim about its own
perception — exactly the class of evidence the audit showed to be cheapest to
fabricate and most expensive to trust: self-declared severity was already how
review gates were being gamed. Gating on E0 would reward confident assertion,
let a reviewer manufacture blockage at zero cost, and produce blocks nothing
can re-check. Only checkable evidence (a quote someone can find, a command
someone can rerun, a second judgment someone can reproduce) makes a block
auditable, so only that may stop the line.

## Autonomy levels

Levels are earned per (repo × lane) from measured escapes, not granted by
default. Promotion and demotion are automatic; the human can only *lower* a
level (the monotone rule). Audit sampling is random and unpredictable, so a
good stretch before a sample cannot be staged.

| Level | Audit sample | Lanes shipping without the human | Promote when | Demote when |
|---|---|---|---|---|
| L0 (start) | 20% | execution lane only | 20 tickets with full closure, citation and provenance evidence, 0 escapes | n/a |
| L1 | 10% | + design, red test first | 50 tickets with escape rate < 3% | frozen-scenario escape, or main red > 24h |
| L2 | 5% | + broader design work | — | escape rate > 2% over the last 50 |

What the human still does — the complete list:

1. **State intent and sign** each feature's acceptance spec (G0); re-sign only
   if a core scenario must change.
2. **Run the scenarios marked `manual: true`** at feature ship (look and feel,
   judgement calls).
3. **Answer G7 items** in an async digest.
4. **Grade the audit sample** good or escaped: 20% of shipped tickets at L0,
   falling to 5% at L2.
5. Optionally **lower** a level or tune thresholds. The human never approves
   individual runs.

## The closed escalation list

The human is interrupted for exactly these five things; everything else
becomes a ticket with provenance fields (`found_by`, `escaped_from`):

1. **R2 actions** — irreversible or externally visible actions.
2. **Core-spec change** — adding, changing, or removing a frozen scenario;
   needs a new signature.
3. **Conflicting sources** — authoritative inputs disagree and no tie-break
   rule applies.
4. **E2/E3 disagreement** — mechanical evidence and independent corroboration
   still disagree after re-checking.
5. **Breaker** — main red for more than 24 hours, or an escape on a frozen
   scenario.

## Risks and deferred items

- **Same-model correlation (G6).** Without a second model family,
  capture–recapture between reviewer passes is only a lower bound on real
  recall. Mitigations while same-model: a different lens (adversarial
  red-team prompt) and blindness to the first reviewer's findings; configure
  other families where possible. An overlap of 0 is INSUFFICIENT, not a pass.
- **TypeSafe cost and availability.** G3, G9 and the canary verdicts depend on
  it. When it is down, runs fall back to `DEGRADED` — visible, not silent.
- **Fake evidence.** A command-result string can be fabricated by an agent.
  Counter-pressure: SHAs are verified mechanically, and the G8 audit and
  canary programmes sample the rest. This is deterrence by measurement, not
  impossibility.
- **Threshold tuning.** Every number (20/10/5% audit, 3%/2% escape rates,
  20/50-ticket windows, 1-in-20 review canaries) is a starting value; re-check
  against a quarterly re-run of the audit scripts.
- **Deferred:** native close-reason validation in the upstream ticket tracker
  (currently enforced by hooks); estimates derived from measured actuals
  (G5); the mechanical fix-class applier for issue-review.

## References

- [Universal Rule of 5 Review](prompt-task-rule-of-5-universal.md) — the
  review skill whose lenses G1, G2 and G3 gate, and the basis of the per-lens
  evidence requirements.
- [Iterative Issue Tracker Review](prompt-task-issue-tracker-review.md) — the
  backlog review that G1, G5 and G9 turn into a gate between spec and ready.
- [Skill usage analysis](research-finding-skill-usage-analysis.md) —
  invocation data showing these two review skills are among the most-used in
  practice, which is why they are the enforcement points of choice.
