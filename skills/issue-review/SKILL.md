---
name: issue-review
description: "Compiled alias of the issue review mode of the issues skill. Hidden from model invocation; invocable via /skill:issue-review; serves the legacy site URL with full compiled content."
metadata:
  installed-from: "incitaciones"
  installed-version: "0.15.0"
  internal: true
---
> **Moved:** this entry is now the **issue-review** mode of the **issues** skill.
> The full method is compiled below from `content/distilled/issues/references/issue-review/SKILL.md`.
> Invoke via `/skill:issue-review`, invoke `/skill:issues` for the mode table,
> or use this URL directly in a chat interface.

#### Core Instructions (content/distilled/issues/references/issue-review/SKILL.md)

# Tracer-Bullet Issue Review (Rule of 5)

Review an issue set in six passes (0-5); are tickets true tracer-bullet vertical slices?

**Scope boundary:** advisory — reports findings; never creates or edits tracker issues.
**DO-NOT-PROCEED:** only when issues cannot be collected at all (Pass 0).
Per-ticket Pass-0 failures quarantine that ticket (exclude + flag), never the review.
Remediation: fix per setup.md, rerun.

## Setup

Read `references/setup.md` for tracker-specific collection commands before reviewing.

## Procedure

1. Gather the issue set plus the source plan/spec/parent issue when available.
2. For Beads trackers, run PASS 0 pre-flight checks first: `references/pass-0-preflight.md`
3. Run passes 1-5 in order: `references/pass-1-clarity.md`, `pass-2-scope.md`, `pass-3-dependencies.md`, `pass-4-alignment.md`, `pass-5-executability.md` (same dir).
4. After each pass from pass 2 on, evaluate convergence: `references/convergence.md`.
5. All passes 0-5 always run; convergence never skips a pass — it only gates a 2nd iteration of the current pass (max 2). Pass 5 (executability) is never skipped for AFK tickets.
6. Produce the final report: `references/final-report.md`.

## Review Lens

Treat the best issue sets as:
- thin vertical slices: independently verifiable, minimal dependency graphs, never backend/schema/UI/refactor-only horizontal tickets
- explicit about lane (AFK/DESIGN/HITL/REVIEW) and complexity (S/M/L/XL)
- traceable back to stories, plans, or specs
- self-describing: files tickets create carry the file-header criterion (`file-headers`)
- machine-verifiable: quantified Must gate, runnable Meter, anti-goals, `base_commit` anchor
- sized to one session: `estimate` (bd `estimated_minutes`) within one ~150K-token context budget (≈26 min afk / ≈93 min interactive); oversized tickets split, never scaled up

## Rules

- Reference issue IDs precisely.
- Verify issue content before flagging.
- Prioritize blockers over cosmetics.
- Suggest exact tracker edits or commands when practical.

---

#### Reference: references/convergence.md

## Convergence Check

After each pass starting with pass 2, report:

```text
Convergence Check After Pass [N]:

1. New CRITICAL issues: [count]
2. Total new issues this pass: [count]
3. Total new issues previous pass: [count]
4. Estimated false positive rate: [percentage]

Status: [CONVERGED | ITERATE | NEEDS_HUMAN]
```

Criteria:
- Convergence never skips remaining passes — all passes 0-5 always run; it only gates whether the current pass iterates (max 2 iterations).
- `CONVERGED`: no new CRITICAL issues, <10% new issues vs previous pass, <20% false positives
- `ITERATE`: continue
- `NEEDS_HUMAN`: escalate ONLY for these five; everything else becomes a ticket (tracked, do not interrupt):
    1. **R2 actions** — irreversible real-world actions (deploy, delete/purge data, spend money, external communication).
    2. **Core-spec change** — altering or removing a frozen acceptance-scenario core (needs a new signed revision).
    3. **Conflicting sources** — authoritative inputs disagree and no precedence rule resolves it.
    4. **E2/E3 disagreement** — the executable falsifier (E2) and independent reviewer agreement (E3) still disagree after re-check.
    5. **Breaker** — EGRP G8 breaker tripped: main red > 24h, or an escape on a frozen scenario.

---

#### Reference: references/final-report.md

## Final Report Template

```text
## Issue Tracker Review Final Report

System: [Beads/GitHub/Linear/Jira]
Scope: [All issues / Milestone / Label set]
Source: [Plan/spec/parent issue if known]

### Summary

Issues Reviewed: [count]

Issues Found by Severity: CRITICAL [c] · HIGH [c] · MEDIUM [c] · LOW [c]

Passes run: 0-5 · Convergence iterations: [N]

### Tracer-Bullet Assessment

- Slice quality: [Excellent|Good|Fair|Poor]
- Horizontal-ticket leakage: [None|Low|Moderate|High]
- AFK/HITL clarity: [Excellent|Good|Fair|Poor]
- Session-size fit: [Excellent|Good|Fair|Poor]

### What's Working Well

1. [ID] [Strength] — why it matters

### Top 3 Most Critical Findings

1. [ID] [Finding] - [Location]
   kind: [presence | false-statement | absence] · evidence_level: [E0|E1|E2|E3]
   confidence: [0-1] · reviewer_model: [model] independence: [context|model]
   - Impact: [Why it blocks or degrades execution]
   - Fix: [Exact command or edit]
2. ... (repeat record)
3. ... (repeat record)

Per-lens blocking evidence levels: see the review templates ("Blocking by Lens").

### Recommended Actions

- Exact tracker commands where practical; collapse horizontal tickets into tracer bullets.
- Include file paths, tests, plan/story references when missing.

### Verdict

[READY_TO_WORK | NEEDS_UPDATES | NEEDS_REPLANNING]

Rationale: [1-2 sentences]

### Issue Quality Assessment

Clarity/Scope/Dependencies/Completeness: [Excellent|Good|Fair|Poor] each
```

---

#### Reference: references/pass-0-preflight.md

# PASS 0: Pre-flight (Beads only)

Run before all content passes. Mechanical checks that don't require reading issue bodies.

**Stop semantics:** Pass 0 halts ALL passes only when issues cannot be collected at
all (tracker unreachable, empty/inaccessible set). Any per-ticket Pass-0 failure
quarantines that ticket only — exclude it from the batch and flag it — never the
whole review.

**Check 1 — metadata.files coverage:**
```bash
bd list --format json | python3 -c "
import json, sys
issues = json.load(sys.stdin)
missing = [i['id'] for i in issues
           if not (i.get('metadata') or {}).get('files')]
if missing: print('Missing metadata.files:', missing)
"
```
Flag `[PRE-001] MEDIUM` for each ticket missing `metadata.files`.
Fix: `bd update <id> --set-metadata 'files=["path/to/file.py"]'`

**Check 2 — shared-file architecture smell:**
```bash
bd list --format json | python3 -c "
import json, sys
from collections import defaultdict
issues = json.load(sys.stdin)
owners = defaultdict(list)
for i in issues:
    for f in (i.get('metadata') or {}).get('files', []):
        owners[f].append(i['id'])
for f, ids in owners.items():
    if len(ids) >= 3: print(f, '->', ids)
"
```
Flag `[PRE-002] LOW` for any file claimed by 3+ open tickets.
Recommendation: consider a decomposition ticket to split `<file>` before these
tickets run (see navari-a3cv pattern). If not decomposing now, add a
co-modification note to all affected tickets.

**Check 3 — stale base commit (freshness):**
```bash
bd list --format json | python3 -c "
import json, subprocess, sys
issues = json.load(sys.stdin)
head = subprocess.run(['git','rev-parse','HEAD'], capture_output=True, text=True).stdout.strip()
for i in issues:
    meta = i.get('metadata') or {}
    base = meta.get('base_commit')
    if not base or base == head:
        continue
    files = meta.get('files') or []
    changed = []
    if files:
        changed = subprocess.run(
            ['git','diff','--name-only', f'{base}..HEAD', '--'] + files,
            capture_output=True, text=True).stdout.split()
    if changed:
        print(i['id'], 'STALE-TOUCHED', changed)
    else:
        print(i['id'], 'BEHIND-HEAD')
"
```
Flag `[PRE-003] HIGH` for STALE-TOUCHED: files in the ticket's scope changed since
`base_commit` — the description, acceptance criteria, or Meter may no longer apply.
Flag `[PRE-004] LOW` for BEHIND-HEAD: repo moved but ticket files untouched —
likely still valid, only re-anchor.
Fix: re-validate the ticket content against the current tree, then re-anchor:
```bash
sha=$(git rev-parse HEAD)
bd update <id> --metadata "{\"base_commit\": \"$sha\"}"
```
Tickets missing `base_commit` entirely: flag their own `[PRE-003] HIGH` finding —
withholding it must score no better than the worst honest value (EGRP G5:
non-disclosure scores >= worst honest value), the same severity as STALE-TOUCHED.

**Check 4 — estimate coverage and session-size ceiling:**
```bash
bd list --format json | python3 -c "
import json, sys
TOKEN_BUDGET = 150_000   # one session's context budget (2x subagent median 77K)
# Ceiling is token-primary: corpus p50 rates are 5,747 tok/min (afk/subagent) and
# 1,605 tok/min (interactive), so 150K tokens = ~26 min afk, ~93 min interactive.
for i in json.load(sys.stdin):
    est = i.get('estimated_minutes') or (i.get('metadata') or {}).get('estimate_minutes')
    if est is None or est == 0:
        print(i['id'], 'NO-ESTIMATE')
    elif est > 120:
        print(i['id'], 'OVERSIZED', est)
"
```
Plain `bd list` scans open issues; pass `--status all` for a full sweep.
Flag `[PRE-005] HIGH` for NO-ESTIMATE (same severity as OVERSIZED): without an
estimate nothing tells an agent whether the ticket fits one session's context
budget (~150K tokens before compaction). Fix: derive the estimate from the
complexity tag plus recorded actuals of similar closed tickets, or split the
ticket — never a blanket number.
Flag `[PRE-006] HIGH` for OVERSIZED: the ticket cannot be completed in one session;
running it anyway forces mid-cycle compaction (losing red/green state) or an abandoned
claim. Fix: split into children at creation — one `bd create` per cycle, each wired
`--deps 'blocked-by:<previous-child-id>'` — or tag `complexity:xl` and treat as a
decomposition candidate (see Pass 5). Minutes are lane-dependent: at measured p50
rates 150K tokens is ~26 min of afk run time or ~93 min of interactive work, so the
120-minute mark is a scheduling midpoint — the token budget is the real ceiling.

**Check 5 — abandoned claims:**
```bash
bd list --format json | python3 -c "
import json, sys
for i in json.load(sys.stdin):
    if i.get('status') == 'in_progress':
        print(i['id'], 'CLAIMED', i.get('updated_at') or i.get('updatedAt') or '?')
"
```
Flag `[PRE-007] LOW` for each: a claimed ticket may belong to a dead session. Fix:
`bd reclaim` returns stale leases to ready; `bd close <id>` if the work actually landed.

**Prefix:** PRE-001, PRE-002, etc.

**Disclosure gaps and severities (example):**

| Disclosure gap | Flag | Severity |
|---|---|---|
| Missing `metadata.files` | PRE-001 | MEDIUM |
| Missing `base_commit` | PRE-003 | HIGH |
| Missing estimate | PRE-005 | HIGH |
| Oversized estimate | PRE-006 | HIGH |

---

#### Reference: references/pass-1-clarity.md

## Pass 1: Completeness and Clarity

Focus on:
- Clear title
- Sufficient context
- Concrete paths/changes
- Success criteria/tests
- Unambiguous done criteria

Watch for:
- Vague titles
- Minimal descriptions
- "Implement X" without where/how
- Missing verification steps

Output:

```text
PASS 1: Completeness & Clarity

Issues Found:

[CLRT-001] [CRITICAL|HIGH|MEDIUM|LOW] - Issue ID/Number
Title: [Issue title]
Description: [What's unclear or incomplete]
Evidence: [Why this is a problem]
Recommendation: [How to fix]
```

BAD: "unclear". GOOD: "[ID] no runnable gate — Meter `just ci`"

---

#### Reference: references/pass-2-scope.md

## Pass 2: Scope, Atomicity, and Tracer-Bullet Shape

Focus on:
- One logical capability per issue
- Thin vertical slices instead of horizontal layer tickets
- Issues small enough to finish in one focused session
- Clear boundaries with no overlap
- Independent demo or verification value

Watch for:
- Oversized epics disguised as issues
- Backend-only / schema-only / UI-only tickets that should be part of one slice
- Preparatory plumbing tickets with no standalone value
- Trivial issues that should be bundled into a slice
- Refactor + feature bundles with unclear boundaries

Questions to ask:
- If this issue lands alone, is anything real now possible or testable?
- Does it cut through the necessary layers for one outcome?
- Would splitting it by component create worse tickets?

Prefix findings with `SCOPE-`.

Session-size fit (falsifiable, not vibes):

- One session = one red→green→refactor cycle inside a single context budget
  (~150K tokens before compaction; the ceiling is token-primary — at measured p50
  rates that is ≈ 26 min of afk run time or ≈ 93 min interactive, so `estimate`
  ≤ 120 minutes is the scheduling hint, not the bound). PRE-005/PRE-006 enforce
  this mechanically against bd's `estimated_minutes`.
- A ticket that honestly needs two sessions is two tickets: the boundary must be a
  closed ticket + commit, never conversation memory (a fresh session recovers via
  `bd ready`, not a transcript).
- A ticket parked or resumed mid-cycle carries its continuation state in the bd
  ticket itself (`bd note`: done, safe resume point, blockers) — renew starts at
  `bd ready`/`bd show`, not at transcripts or sidecar handoff files.

---

#### Reference: references/pass-3-dependencies.md

## Pass 3: Dependencies and Ordering

Focus on:
- Correct dependency links
- Missing prerequisites
- Circular dependencies
- Avoidable serialization
- Sensible critical path
- Whether the issue graph reflects tracer bullets rather than phase gates

Watch for:
- Hidden blockers
- Cycles
- Artificial bottlenecks from horizontal decomposition
- Missing rationale for dependencies
- Tickets blocked only because the work was split by layer instead of by outcome

Questions to ask:
- Could these issues run in parallel if they were sliced vertically?
- Is a dependency real, or an artifact of poor decomposition?
- Are HITL issues isolated so AFK work can continue around them?

Prefix findings with `DEP-`.

---

#### Reference: references/pass-4-alignment.md

## Pass 4: Plan, Story, and Spec Alignment

Focus on:
- Traceability to plan/spec sections or user stories
- Coverage of the intended workflow end-to-end
- Alignment between the chosen issue breakdown and the source material
- Explicit tests before implementation
- AFK/HITL classification when relevant

Watch for:
- Missing plan or story references
- Gaps where a user story is only partially covered across layer tickets
- Specs with no corresponding issue
- Issues that contradict the intended implementation approach
- Breakdown by phase/component when the source material describes user outcomes

Prefix findings with `ALIGN-`.

---

#### Reference: references/pass-5-executability.md

## Pass 5: Executability and Handoff

Focus on:
- Can another developer or agent pick this up immediately?
- Are verification steps concrete and end-to-end?
- Is there a machine-checkable Must gate (quantified, unit + number) backed by a runnable Meter command?
- Are touched code files self-describing — Purpose/Responsibilities/Rationale header present and current (see `file-headers`)?
- Are priorities and labels sensible?
- Does every ticket carry lane and complexity metadata (`afk`/`design`/`hitl`/`review` + `complexity:s/m/l/xl`)?
- Are lane/complexity tags consistent with the work (DESIGN or HITL work never tagged `afk`)?
- Are AFK tickets backed by an objective gate (CI/test suite/Meter), or tagged `no-gate` and kept out of autonomous scheduling?
- Are HITL handoff points explicit?
- Is it clear what demo, test, or observable behavior proves completion?
- Is the ticket self-contained for a fresh agent session — everything needed lives
  in the issue body, `metadata.files`, or the repo, with no reliance on
  prior-session context?
- Do TDD tickets name the red gate explicitly (failing test + command), so red state
  survives a mid-session compaction or session boundary — recoverable via
  `bd show`/`bd note`, not from a transcript?
- Do complexity and estimate agree? A `complexity:s/m` ticket with an estimate above
  the one-cycle ceiling (PRE-006: > 120 min ≈ one ~150K-token context budget; or
  `complexity:xl` within it) is mis-tagged — retag before scheduling.

Watch for:
- Hidden conversational context
- "You know what to do"
- Missing verification commands or test references
- Qualitative acceptance criteria with no unit or threshold ("fast", "robust", "clean") — a Scale/Meter is missing
- A Meter command that cannot run at the ticket's `base_commit` (stale claim) or that no fresh agent could execute verbatim
- Missing anti-goals on tickets touching tests, lockfiles, or public interfaces (reward-hacking surface: nothing stops gaming the gate)
- Tickets that create or reshape source files with no file-header acceptance criterion — undocumented files force every implementing agent to re-derive intent
- No regression suite named (pass-to-pass coverage unspecified)
- HITL work masquerading as AFK
- DESIGN work (semantics decisions, API shape, concurrency models) tagged or scheduled as AFK — semantics need an interactive session, not an overnight run
- Tickets tagged `complexity:xl` (epic-sized or semantics-heavy) presented as schedulable work instead of decomposition candidates
- AFK tickets with no objective gate and no `no-gate` tag
- Complexity grades that fail the falsifiable criteria — an S/M ticket touching a public API, an invariant, or concurrency code is mis-tagged and must be retagged L before scheduling
- Tickets that cannot be closed without information from another issue not listed as a blocker

Prefix findings with `EXEC-`.

---

#### Reference: references/setup.md

## Gathering Issues to Review

### Beads

```bash
bd list
bd ready
bd graph
bd show <id>
bd dep tree
bd dep cycles
```

### GitHub Issues

```bash
gh issue list --label "needs-review" --json number,title,body,labels
gh issue view <number>
```

### Other systems

- Export issues to JSON or CSV.
- Use available CLI or API tooling.
- Require issue data as input before reviewing.
