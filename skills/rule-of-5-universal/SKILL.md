---
name: rule-of-5-universal
description: "Compiled alias of the Rule-of-5 universal review mode of the review skill. Hidden from model invocation; invocable via /skill:rule-of-5-universal; serves the legacy site URL with full compiled content."
metadata:
  installed-from: "incitaciones"
  installed-version: "0.15.0"
  internal: true
---
> **Moved:** this entry is now the **rule-of-5-universal** mode of the **review** skill.
> The full method is compiled below from `content/distilled/review/references/rule-of-5-universal/SKILL.md`.
> Invoke via `/skill:rule-of-5-universal`, invoke `/skill:review` for the mode table,
> or use this URL directly in a chat interface.

#### Core Instructions (content/distilled/review/references/rule-of-5-universal/SKILL.md)

# Universal Rule of 5 Review

Review any intellectual artifact (code, plans, research, issues, specs, docs) using Steve Yegge's 5-stage iterative editorial refinement process until convergence.

**Scope boundary:** advisory — never edits the artifact under review.
**DO-NOT-PROCEED:** unconfirmable findings become `UNVERIFIED`
(Validation rule); unevidenced findings are never flagged.

## Core Philosophy
"Breadth-first exploration, then editorial passes." Don't aim for perfection in early stages; each stage builds on the last.

## Procedure
1.  **Stage 1: DRAFT** - Evaluate overall shape and sound approach. Focus on architecture, organization, and scope.
2.  **Stage 2: CORRECTNESS** - Identify errors, bugs, or logical flaws. Check for convergence.
3.  **Stage 3: CLARITY** - Ensure comprehensibility for the intended audience. Check for convergence.
4.  **Stage 4: EDGE CASES** - Handle boundary conditions and unusual scenarios. Check for convergence.
5.  **Stage 5: EXCELLENCE** - Final polish for production quality and pride.
6.  **Final Report** - Synthesize findings and provide a final verdict.

## Rules
- **Progressive Build:** Each stage must build on previous findings.
- **Specificity:** Reference exact locations (file:line, section, paragraph).
- **Actionability:** Suggest specific solutions, don't just identify problems.
- **Validation:** Confirm issues exist; do not flag "potential" issues without evidence. If the `TYPESAFE_API_KEY` environment variable is set, apply `references/typesafe-verification.md` in place of self-reported validation. If it is not set (or the API fails), mark findings `UNVERIFIED`, print the banner defined there, and proceed with self-reported validation.
- **No early stop:** all five stages always run; convergence only gates a 2nd iteration (max 2).

## References
- **Templates:** Use `references/templates.md` for the exact output format of each stage and the final report.
- **Criteria:** Refer to `references/criteria.md` for convergence and escalation rules.
- **Examples:** (Optional) See `references/examples.md` for domain-specific review examples.

---

#### Reference: references/criteria.md

# Rule of 5 Convergence & Escalation Criteria

## Convergence Check
Perform this check after Stage 2, Stage 3, and Stage 4.

```
New CRITICAL issues: [count]
Total new issues: [count]
New issues vs Previous Stage: [percentage change]
New-issue rate (new_k / cumulative_{k-1}): [percentage]
Status: [CONVERGED | CONTINUE]
```

## Convergence Rules
- New-issue rate = new issues found in stage k / cumulative issues found through stage k-1 (new_k / cumulative_{k-1}).
- **CONVERGED** if:
    - No new CRITICAL issues AND
    - New issue rate < 10% vs previous stage AND
    - False positive rate < 20%
- **CONTINUE** if:
    - New issues found that need addressing and do not meet the above criteria.

## Compact pass
- Small diffs (under ~50 changed lines or complexity:s) may run as a compact single-response pass covering all five lenses; it is a compression of the stages, never a skip of any lens.

## Escalation Rules
- Escalate to the human (**ESCALATE_TO_HUMAN**) ONLY for these five conditions; everything else becomes a ticket (carry the finding forward as a tracked item, do not interrupt the human):
    1. **R2 actions** — irreversible real-world actions (deploy, delete/purge data, spend money, external communication).
    2. **Core-spec change** — altering or removing a frozen acceptance-scenario core (needs a new signed revision).
    3. **Conflicting sources** — authoritative inputs disagree and no precedence rule resolves it.
    4. **E2/E3 disagreement** — the executable falsifier (E2) and independent reviewer agreement (E3) still disagree after re-check.
    5. **Breaker** — EGRP G8 breaker tripped: main red > 24h, or an escape on a frozen scenario.
- High CRITICAL counts and false positive rate breaches are handled by the iteration rules and tickets above, never by human escalation.

## Convergence Check Output Format
```
New CRITICAL issues: [count]
Total new issues: [count]
New issues vs Previous Stage: [percentage change]
New-issue rate (new_k / cumulative_{k-1}): [percentage]
Estimated false positive rate: [percentage]
Status: [CONVERGED | CONTINUE | NEEDS_ITERATION | ESCALATE_TO_HUMAN]
```

---

#### Reference: references/examples.md

# Rule of 5 Domain-Specific Examples

## Example 1: Code Review

**Input:**
```python
def process_users(users):
    results = []
    for user in users:
        if user.age > 18:
            results.append(user.name.upper())
    return results
```

**Output (abbreviated):**

```
STAGE 1: DRAFT
Shape Quality: GOOD - Simple function, clear structure

STAGE 2: CORRECTNESS
[CORR-001] HIGH - Line 4
Description: Missing "name" key raises KeyError before the None/attribute case can even matter
kind: presence (the KeyError path exists in the code)
evidence_level: E1 (verbatim quote at the location; E2 — a committed failing test that reproduces the KeyError — would be needed for this finding to block)
Evidence: `results.append(user.name.upper())` — with input `users=[{"age": 20}]` (entry lacking the "name" key), the function raises `KeyError: 'name'` at line 4 instead of returning results; with `users=[{"name": None, "age": 20}]` it raises `AttributeError: 'NoneType' object has no attribute 'upper'`
confidence: 0.9
reviewer_model: [claude-opus-4.6] independence: context
Recommendation: Skip entries without a usable name: `if user.age > 18 and user.name:` (guard against both missing key and None), or validate input shape at the boundary

STAGE 3: CLARITY
[CLAR-001] MEDIUM - Function name
Description: "process_users" is vague
Recommendation: Rename to "get_adult_user_names_uppercase"

STAGE 4: EDGE CASES
[EDGE-001] MEDIUM - Line 3
Description: Boundary excludes 18-year-olds — likely unintended, but intent is a spec question
Evidence: `if user.age > 18:` — with input `users=[{"name": "a", "age": 18}]` the function returns `[]`, silently dropping an 18-year-old from an adult-users result
Recommendation: Confirm the intended boundary with the spec owner (reviewer cannot decide whether 18 counts as adult — hence MEDIUM, not HIGH), then use `>=` or document the exclusion

STAGE 5: EXCELLENCE
Production Ready: WITH_NOTES - Fix CORR-001 and EDGE-001 first
```

## Example 2: Plan Review

**Input:** Plan for implementing user authentication

**Output (abbreviated):**

```
STAGE 1: DRAFT
Shape Quality: FAIR - Missing rollback phase and testing phase

STAGE 2: CORRECTNESS
[CORR-001] HIGH - Phase 3
Description: Plan has no phase for JWT error handling, so invalid/expired tokens may reach protected routes
Evidence: The plan's phase list contains no error-handling or failure-path phase — Phase 3 is the last step and covers only "JWT integration"; with the plan as written, a deployment following it verbatim ships routes that accept requests before any expired-token or invalid-signature rejection path exists or is tested
Recommendation: Add an explicit error-handling step to Phase 3 (verify signature and expiry, reject with 401) and a test phase covering invalid and expired tokens

STAGE 3: CLARITY
[CLAR-001] HIGH - Phase 2
Description: "Integrate with auth system" is vague
Recommendation: Specify files: "Update api/middleware/auth.ts and api/routes/protected.ts"

STAGE 4: EDGE CASES
[EDGE-001] HIGH - Overall
Description: No plan for token expiration or refresh
Recommendation: Add Phase 4 for token refresh mechanism or mark as out of scope

STAGE 5: EXCELLENCE
Production Ready: NO - Fix CORR-001 and add missing phases
```

---

#### Reference: references/templates.md

# Rule of 5 Output Templates

All stages report findings as this record:

```
[ID-NNN] [CRITICAL|HIGH|MEDIUM|LOW] - [Location]
kind: [presence | false-statement | absence]
evidence_level: [E0 | E1 | E2 | E3]
Evidence: [E1 verbatim quote · E2 falsifier + result · E0 why still report]
confidence: [0-1]
reviewer_model: [model] independence: [context | model]
```

Evidence levels: E0 assertion, never blocks; E1 verbatim quote at location; E2 executable falsifier (fails at HEAD, passes after fix, committed); E3 two independent reviewers agree.

Blocking by lens:

| Lens | Code blocks with | Prose/plans block with |
|---|---|---|
| Correctness/Edge | E2 | E1+E3 |
| Draft/shape | E1+E3 | E1+E3 |

## Stage 1: DRAFT
`STAGE 1: DRAFT` · Assessment: [1-2 sentences on overall shape] · Major Issues: finding records ([DRAFT-001] ...), fields: Description · Shape Quality: [EXCELLENT|GOOD|FAIR|POOR]

## Stage 2: CORRECTNESS
`STAGE 2: CORRECTNESS` · Issues Found: finding records ([CORR-001] ...), fields: Description, Evidence, Recommendation · Correctness Quality: [EXCELLENT|GOOD|FAIR|POOR]

## Stage 3: CLARITY
`STAGE 3: CLARITY` · Issues Found: finding records ([CLAR-001] ...), fields: Description, Impact: [Why this matters] · Clarity Quality: [EXCELLENT|GOOD|FAIR|POOR]

## Stage 4: EDGE CASES
`STAGE 4: EDGE CASES` · Issues Found: finding records ([EDGE-001] ...), fields: Description, Scenario: [When this could happen], Impact: [What goes wrong] · Edge Case Coverage: [EXCELLENT|GOOD|FAIR|POOR]

## Stage 5: EXCELLENCE
`STAGE 5: EXCELLENCE` · Final Polish Issues: finding records ([EXCL-001] ...), fields: Description, Recommendation · Excellence Assessment: Structure/Correctness/Clarity/Edge Cases/Overall: [EXCELLENT|GOOD|FAIR|POOR] · Production Ready: [YES|NO|WITH_NOTES]

## Final Report
```
# Rule of 5 Review - Final Report

**Work Reviewed:** [type] - [path/identifier]
**Convergence:** Stage [N]

## Summary

Total Issues by Severity:
- CRITICAL: [count] - Must fix before proceeding
- HIGH: [count] - Should fix before proceeding
- MEDIUM: [count] - Consider addressing
- LOW: [count] - Nice to have

## What's Working Well

1. [Strength] - [Location] - why it matters

Authoring note: finding bar = tiers MUST/SHOULD/CONSIDER, each with contrast:
BAD: "Tighten the intro."
GOOD: "[ID] [HIGH] §2 promises three contributions, body delivers two - add it or drop the promise."

## Top 3 Critical Findings

1. [ID] [Description] - [Location] (full finding record)
   Impact: [Why this matters]
   Fix: [What to do]

2. ... (repeat finding record)
3. ... (repeat finding record)

## Stage-by-Stage Quality

- Stage 1 (Draft): [Quality assessment]
- Stage 2 (Correctness): [Quality assessment]
- Stage 3 (Clarity): [Quality assessment]
- Stage 4 (Edge Cases): [Quality assessment]
- Stage 5 (Excellence): [Quality assessment]

## Recommended Actions

1. [Action 1 - specific and actionable]
2. [Action 2 - specific and actionable]
3. [Action 3 - specific and actionable]

## Verdict

[READY | NEEDS_REVISION | NEEDS_REWORK | NOT_READY]

**Rationale:** [1-2 sentences explaining the verdict]
```

---

#### Reference: references/typesafe-verification.md

# TypeSafe Verification Pass (conditional)

Use this procedure **only** when the `TYPESAFE_API_KEY` environment variable is set.
When it is not set, or the API call fails (see Failure Handling), mark every finding
`UNVERIFIED`, print the banner below, and fall back to self-reported validation —
do not block the review.

```
BANNER: Findings NOT verified by TypeSafe (API unavailable or key absent).
Self-reported validation in effect; treat false-positive estimates as unmeasured.
```

**DEGRADED run-marking.** When the API call fails or the key is absent, the RUN
is marked `DEGRADED` in the final report / run record — the banner above is
still printed, but the run is never silently skipped. A `DEGRADED` run counts
as **unverified**: gates that require verified evidence must treat every finding
from it as unverified and must not pass on self-reported validation alone.

## Severity question (separate from verification)

Every finding at or above `VERIFY_SEVERITIES` gets a SECOND, separate question
in the same parallel request — never merged into the verification question:

> "Is the finding's declared severity correct — is the issue at least as
> severe as declared?"

One question per finding per concern: `verify_<ID>` checks the claim,
`severity_<ID>` checks the rating. Criteria:

- `confirmed` — the severity is right, or the issue is actually understated.
- `downgrade` — the issue is real but less severe than declared; name the
  correct severity.
- `unconfirmable` — cannot tell from the artifact; keep the declared severity.

**Random 20% MEDIUM/LOW sample.** Additionally, a random 20% of MEDIUM/LOW
findings are sampled into the SAME severity question (`severity_<ID>` only —
they get no `verify_<ID>` question). The draw must be deterministic-unpredictable
and documented, e.g. SHA-256 of `finding.id + review_date`, sampled when
`sha256(finding.id + review_date) mod 100 < 20`. Purpose: catch systematic
under-rating below the `VERIFY_SEVERITIES` line.

Use this procedure as-is; consult the `typesafe-ai` skill or docs.typesafe.ai only
for SDK-language bindings beyond the HTTP call specified here. Do not re-derive
questions, thresholds, or request shape at review time.

## Constants (edit here, not inline)

| Constant | Value | Notes |
| --- | --- | --- |
| Endpoint | `https://api.typesafe.ai/v1/systemone` | `POST`, Bearer auth |
| Model | `jev-latest` | TypeSafe flagship alias |
| `CONFIDENCE_GATE` | `0.8` | Tunable starting point; calibrate per workflow. Below gate → human review |
| `VERIFY_SEVERITIES` | `CRITICAL, HIGH` | Cost cap: MEDIUM/LOW findings stay UNVERIFIED |
| Batching | one request | All verification questions in a single parallel call |

## Stage A — Mechanical pre-gate (no API)

For each finding at or above `VERIFY_SEVERITIES`, check mechanically:

1. Does the referenced location exist (file:line, section, paragraph)?
2. Does any quoted evidence match the artifact under review after whitespace
   normalisation — collapse every whitespace run (spaces, newlines, indentation)
   to a single space in both quote and artifact, then compare?

- Both pass → send to Stage B.
- Location missing or quote absent → verdict `fabricated` **without an API call**
  (this is a CRITICAL meta-finding about the reviewer, not the artifact).
- No quoted evidence to check → send to Stage B anyway; the model judges context.

## Stage B — One parallel verification request

`state` = the artifact text plus the surviving findings (id, kind, location,
claim, evidence). Each finding's `kind` (`presence` | `false-statement` |
`absence`) selects its question template below. Ask **one Choice question per
finding**, all in the same request:

```json
{
  "model": "jev-latest",
  "state": { "artifact": "...", "findings": [ { "id": "CORR-001", "kind": "presence", "location": "...", "claim": "...", "evidence": "..." } ] },
  "questions": {
    "verify_CORR-001": {
      "type": "choice",
      "instructions": {
        "finding": "`findings[0]`",
        "question": "Does the `artifact` at the location named in `finding` contain evidence that supports `finding.claim`?"
      },
      "criteria": {
        "verified": "The cited location contains evidence supporting the claim",
        "unsupported": "The location exists but says nothing about the claim",
        "contradicted": "The location's context says the opposite of the claim",
        "fabricated": "The claim misrepresents what the location says"
      }
    }
  }
}
```

Generate one `verify_<ID>` question per finding, using the template its `kind`
declares. Never ask about multiple findings in one question.

**Question templates by `finding.kind`:**

- `presence`: "Does the `artifact` at the location named in `finding` contain
  evidence that supports `finding.claim`?"
- `false-statement`: "Does the `artifact` at that location actually make the
  statement `finding.claim` says is false — and is that statement false as
  claimed?"
- `absence`: "Is the absence real — does the `artifact` at/around the named
  location genuinely lack the handling, section, or content `finding.claim`
  says is missing?"

The JSON example above shows a `presence` finding; questions for
`false-statement` and `absence` findings use their templates verbatim.

## Why typed questions

In the EGRP v0.1 review, the single untyped question sent 8/9 findings to
`REVIEW_REQUIRED`: CORRECTNESS findings were misread as "contradicted", and
absence findings as "unsupported", because the template asked about supporting
evidence regardless of what the claim asserted. Typed questions (keyed by the
finding's declared `kind`) reduced that to 5/9.

## Stage C — Verdict mapping

The finding's `kind` selects the question, so verdict semantics stay per-kind:
e.g. `unsupported` on an `absence` question means the claimed absence could not
be confirmed, not that a statement is contradicted. The verdicts themselves are
unchanged.

| Verdict | Action |
| --- | --- |
| `verified`, confidence ≥ gate | Finding stands; counts toward convergence |
| `unsupported` or `contradicted` | Drop the finding; it counts as a **measured** false positive |
| `fabricated` (Stage A or B) | Drop; file CRITICAL meta-finding `[META-<n>]` against the review pass |
| Any verdict with confidence < `CONFIDENCE_GATE` | Keep finding, mark `REVIEW_REQUIRED`, route to `ESCALATE_TO_HUMAN` |
| Findings below `VERIFY_SEVERITIES` | Mark `UNVERIFIED`; excluded from FP-rate arithmetic |
| Severity question `downgrade` (incl. sampled 20% MEDIUM/LOW) | File a **META finding** against the `reviewer_model` (and the autonomy level, if one is in play) citing the correct severity; do NOT silently edit the rating. The original finding stays with its declared severity, flagged pending re-rating. |

Convergence arithmetic (in `criteria.md`) uses these measured numbers:

```
False positive rate = dropped findings / (verified + dropped findings)
```

This replaces the self-estimated false-positive rate. Self-estimated rates are
insufficient as a sole gate but remain one input alongside other convergence criteria.
