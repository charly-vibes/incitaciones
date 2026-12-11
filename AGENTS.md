<!-- PODRAS:START -->
## podras

- Run `podras brief --json` first; it is the machine-readable status contract.
- Check freshness before inference: stale or missing sources are warnings, not facts.
- Beads owns issue lifecycle; focus is intent, not permission.
- Never silently change focus or unpark an item; ask the human and use the verbs.
- Never hand-edit committed renders; regenerate them with `podras brief --write`.
- Roadmap `later`/`shaping`/`deferred` items are not requirements; no-gos are hard constraints.
- Never edit `.podras/roadmap.toml`; admission, deferral and kill are human decisions.

<!-- provenance: generator=podras version=0.13.2 source=PODRAS sha=1ace28e8 -->
<!-- PODRAS:END -->

<!-- WAI:REFLECT:REF:START -->
## Accumulated Project Patterns

Project-specific conventions, gotchas, and architecture notes live in
`.wai/resources/reflections/`. Run `wai search "<topic>"` to retrieve relevant
context before starting research or creating tickets.

> **Before research or ticket creation**: always run `wai search "<topic>"` to
> check for known patterns. Do not rediscover what is already documented.


<!-- provenance: generator=wai version=0.13.0 source=WAI:REFLECT:REF sha=73879972 -->
<!-- WAI:REFLECT:REF:END -->

<!-- ah:managed:start -->
## espectacular

Run `ah check` to verify spec-test correspondence before committing.

- `ah check` — validate all deployed specs
- `ah check --changes <name>` — validate with a change overlay
- `ah init` — set up or refresh espectacular project files
- `ah doctor` — diagnose setup issues
- `ah explain <topic>` — playbook guidance for finding kinds and suggested actions
- `ah doctor --enable <adapter>` — write adapter config into .espectacular/config.toml
- `ah signals` — emit dont drift signals
<!-- ah:managed:end -->

<!-- BEADS:START -->
<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:ca08a54f -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files

## Session Completion

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

**MANDATORY WORKFLOW:**

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **PUSH TO REMOTE** - This is MANDATORY.
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed AND pushed
7. **Hand off** - Provide context for next session
<!-- END BEADS INTEGRATION -->
<!-- BEADS:END -->

<!-- OPENSPEC:START -->
# OpenSpec Instructions

These instructions are for AI assistants working in this project.

Always open `@/openspec/AGENTS.md` when the request:
- Mentions planning or proposals (words like proposal, spec, change, plan)
- Introduces new capabilities, breaking changes, architecture shifts, or big performance/security work
- Sounds ambiguous and you need the authoritative spec before coding

Use `@/openspec/AGENTS.md` to learn:
- How to create and apply change proposals
- Spec format and conventions
- Project structure and guidelines

Keep this managed block so 'openspec update' can refresh the instructions.

<!-- OPENSPEC:END -->

<!-- WAI:START --># Workflow Tools

This project uses **wai** to track the *why* behind decisions — research,
reasoning, and design choices that shaped the code. Run `wai status` first
to orient yourself.

Detected workflow tools:
- **wai** — research, reasoning, and design decisions
- **beads** — issue tracking (tasks, bugs, dependencies). CLI command: **`bd`** (not `beads`)
- **openspec** — specifications and change proposals (see `openspec/AGENTS.md`)

> **CRITICAL**: Apply TDD and Tidy First throughout — not just when writing code:
> - **Planning/task creation**: each ticket should map to a red→green→refactor cycle; refactoring tasks must be separate tickets from feature tasks.
> - **Design**: define the test shape (inputs/outputs) before designing the implementation.
> - **Implementation**: write the failing test first, then make it pass, then tidy in a separate commit.

> **When beginning research or creating a ticket**: run `wai search "<topic>"` to check for existing patterns before writing new content.

## Quick Start

1. `wai sync` — ensure agent tools are projected
2. `wai status` — see active projects, phase, and suggestions
3. `bd ready` — find available work items

When context reaches ~40%: stop and tell the user — responses degrade past
this point. Recommend `wai close` then `/clear` to resume cleanly.
Do NOT skip `wai close` — it enables resume detection.

## Available Pipelines

| Pipeline | When to Use | Start |
|----------|-------------|-------|
| epic-orchestrator | Executing one ready child issue of an epic via subagent orchestration instead of inline implementation | `wai pipeline start epic-orchestrator --topic=<topic>` |

> Pipeline steps may have gates that enforce artifact creation, review coverage, and oracle checks before advancement. Run `wai pipeline gates <name>` for details.
> **Before any edit**: run `wai pipeline current --json`; if a run is active for this project, resume it (`wai pipeline next`) rather than starting ad-hoc work.

## Autonomous Work Policy

Proceed without routine confirmation when the next step is clear.
Do not ask to continue, fix, or commit — just do it.

**Stop and ask** only when:
- Conflicting requirements or ambiguous intent
- Destructive actions (data loss, force-push, drop table)
- Credentials, secrets, or external services not yet authorized
- Unresolved test failures after two attempts
- Push, deploy, or release — always get explicit authorization
- Context approaching 40% — recommend `wai close` then `/clear`

## Detailed Instructions

Full workflow reference — session lifecycle, capturing work, command cheat
sheets, cross-tool sync, and PARA structure — lives in **`.wai/AGENTS.md`**.
Read it at the start of your first session or when you need detailed guidance.

Keep this managed block so `wai init` can refresh the instructions.


<!-- provenance: generator=wai version=0.13.0 source=WAI sha=e91619f1 -->
<!-- WAI:END -->

<!-- DONT:START -->
<!-- dont: managed block -->
See .dont/ for grounded-claim workflow.
<!-- DONT:END -->

# Incitaciones - AI Prompts Repository

## Installing Skills

### Via npm / npx (recommended)

```bash
# Install as a pi package (native skills, best UX):
pi install npm:incitaciones

# Or install across all tools (pi, Claude Code, Amp, Gemini CLI, etc.):
npx incitaciones install

# Install only the essentials bundle:
npx incitaciones install --bundle essentials

# List available skills:
npx incitaciones list

# Show skill details:
npx incitaciones info commit
```

Pubished as [`incitaciones` on npm](https://www.npmjs.com/package/incitaciones).
The CLI is at `scripts/cli.mjs` (entry point specified in `package.json`'s `bin` field).

### From git (install.sh)

To install prompts as skills for Claude Code, Amp, Gemini CLI, and other tools:

```bash
./install.sh --global              # Install all skills globally
./install.sh --global --bundle essentials  # Just the core set
./install.sh --list                # Show available prompts and bundles
./install.sh --help                # All options
```

Do NOT manually extract prompts or write custom install scripts. Always use `install.sh` or the npx CLI.

### CI/CD Publishing

On push of a `v*` tag, GitHub Actions automatically publishes to npm:

- Workflow: `.github/workflows/npm-publish.yml`
- Secret: `NPM_TOKEN` (granular access token with publish bypass)
- Trigger: `git push --tags` after `npm version patch|minor|major`

**Release with `just release [patch|minor|major]`** — it runs the CI gate, bumps
the version, regenerates the skills/ catalog (its stamps come from
`package.json`), commits, creates the tag, pushes the tag **explicitly**
(`git push origin vX.Y.Z`), and verifies the tag on the remote plus the new
version on npm before exiting. Never rely on `git push` alone:
`push.followTags=true` hides the tag push, and global `fetch.pruneTags=true`
prunes any local tag not yet on the remote at the next `git pull` — which has
deleted release tags in the past (incitaciones-rts). This repo sets local
overrides for both.
- Also updates the pi-package resources via `scripts/generate-pi-resources.mjs`

## Purpose

A meta repository for collecting and organizing reusable prompts for CLI LLM tools (Claude Code, Gemini, Aider, Cursor, etc.).

**What it does:**
- Stores effective prompts with metadata
- Documents research and experiments
- Provides real-world examples
- Tracks what works and why

## Structure

```
incitaciones/
├── README.md              # Quick start + meta prompt for LLMs
├── AGENTS.md              # This file
├── CHANGELOG.md           # Version history
├── CONTRIBUTING.md        # Guidelines
├── justfile               # Commands
└── content/               # Everything goes here
    ├── manifest.json      # Prompt registry (see below)
    ├── prompt-*.md        # Prompts
    ├── research-*.md      # Research
    ├── example-*.md       # Examples
    ├── template-*.md      # Templates
    └── references-*.md    # Link collections
```

## Distilled Formats

Prompts are stored in two forms: the **source** (`content/prompt-*.md`) and the **distilled** (`content/distilled/{name}.md` or `content/distilled/{name}/SKILL.md`). The distilled form is what the agent actually sees at runtime.

### Single-File Skills
The standard format. A single Markdown file containing only instructions, templates, and rules.
- **Path:** `content/distilled/{name}.md`

### Multi-File Skills (Progressive Disclosure)
For complex skills that would exceed 500 lines or 5,000 tokens. Uses a core `SKILL.md` and a `references/` directory.
- **Structure:**
  - `content/distilled/{name}/SKILL.md` - Core procedure and rules.
  - `content/distilled/{name}/references/` - On-demand templates, examples, and criteria.
- **Trigger Protocol:** The `SKILL.md` must explicitly instruct the agent to read specific files in `references/` when needed.

### Router Skills
For families of overlapping skills that share a task verb but differ by object (review code/plan/spec). A thin router SKILL.md holds a mode table + selection rules; each former skill's content lives verbatim under `references/{member}/` (multi-file members keep their own nested `references/`). Routers register member sources via a plural `sources` array in the manifest. See `content/prompt-system-skill-router-architecture.md` — including when NOT to route. Rationale and measurements: the 2026-09 consolidation cut always-on prompt cost ~47% (beads incitaciones-oyz).

### Compat Pointers
When a skill is consolidated away, high-traffic old names ship as **compiled pointer** skills with `disable_model_invocation: true` in the manifest (hidden from the system prompt, still invocable via `/skill:name`), living in `content/distilled/pointers/`. Each pointer entry declares `pointer_for: "<router>/<member>"` in the manifest.

Pointers are **permanent build artifacts, never deleted** (incitaciones-06i; supersedes the earlier one-release-then-remove policy): every distribution surface (site, npm/pi package, `skills/` catalog, flat installs) compiles the pointer as a provenance banner + the full member content via `scripts/lib/compile.mjs`, so legacy URLs and old `/skill:name` invocations always resolve to real content. The source-of-truth method content lives in the router member directory only. The single-level `pointer_for` field is validated by `just sync-manifest` (`scripts/compile-pointers.mjs --validate`).

**Exception (2026-11-18, incitaciones-alo):** the zero-usage pointer aliases `park` and `create-handoff` were retired by explicit human decision on measured evidence (park: 0 invocations all-time; create-handoff: 3, none in 90d — audit in incitaciones-of8). Their compiled pointer files are preserved under `content/archive/`; the underlying modes remain in the `session` router. Permanence stays the default for high-traffic pointers (close, next, renew, create-issues, issue-review, rule-of-5-universal) — any further retirement requires the same HITL evidence bar.

## Manifest (`content/manifest.json`)

The manifest is the authoritative registry of all prompts. It is consumed by `install.sh` and the site generator.

- **`version`** — date of the last content change (`YYYY-MM-DD`). Update this whenever a prompt is added, removed, or meaningfully edited.
- **`schema_version`** — bump only when the manifest format itself changes.
- **`prompts`** — one entry per prompt with `name`, `type`, `source`, `distilled`, `tags`, and `bundles`. Routers add a plural `sources` array (all member source files) and may set `disable_model_invocation: true` to hide the installed skill from the system prompt while keeping `/skill:name` working.
- **`bundles`** — named groups of prompt names; `"all"` uses `["*"]` as a wildcard.

- **`just sync-manifest`** is the authoritative manifest workflow. The committed `skills/` catalog (skills.sh format) is a **generated artifact** of the manifest — regenerate with `just generate-skills-dir`; pre-push validates freshness via `just validate-skills-dir`. Never hand-edit `skills/`.

`content/manifest.json` is the authoritative manifest. The site copy (`_site/manifest.json`) is generated during `site/build.sh` and GitHub Pages CI deployment, so contributors should update only `content/manifest.json`. Use `just sync-manifest` to validate all referenced files exist and bump the version date.

## File Naming

All files in `content/` use prefixed slugs:

**Prompts:**
- `prompt-task-{name}.md` - Task-specific prompts
- `prompt-system-{name}.md` - System/agent configurations
- `prompt-workflow-{name}.md` - Multi-step workflows
- `prompt-tool-{tool}-{name}.md` - Tool-specific prompts

**Research:**
- `research-paper-{title}.md` - Paper summaries
- `research-experiment-{topic}.md` - Experiments
- `research-finding-{topic}.md` - Insights

**Examples:**
- `example-{description}.md` - Real usage examples

**Templates:**
- `template-{type}.md` - Templates for new content

**References:**
- `references-{category}.md` - Link collections

## File Structure

Every file has frontmatter and standard sections:

```markdown
---
title: Short Title
type: prompt|research|example
tags: [tag1, tag2]
tools: [claude-code, aider]
status: draft|tested|verified
created: 2026-01-12
updated: 2026-01-12
version: 1.0.0
related: [other-file.md]
source: original|adapted-from-URL|research-based
---

# Content here

## Sections as needed
```

## Essential Commands

```bash
# Create new content
just new prompt "Task Name"
just new research "Topic"

# Find content
just find refactoring
just list drafts
just list verified

# Maintenance
just validate
just stats
just sync-manifest  # validate manifest files and update version
```

## Workflow

1. **Create** - `just new prompt "Name"`
2. **Edit** - Fill in the source prompt and the distilled runtime form (single file or multi-file directory)
3. **Register** - Add the prompt to `content/manifest.json` (pointing `distilled` to the file or `SKILL.md`)
4. **Validate** - Run `just validate-distilled` and `just sync-manifest`
5. **Test** - Try it with real AI tools
6. **Update status** - draft → tested → verified
7. **Link** - Add related files where they materially help navigation
8. **Commit** - Update CHANGELOG.md and commit (see Git Guidelines below)

## Git Commit Guidelines

**CRITICAL: This repository requires a deliberate, reviewed, and logical commit process.**

All changes, whether made by a human or an AI assistant, must be carefully reviewed before being committed. Commits should be granular, with descriptive messages that explain the "what" and the "why" of the change.

**IMPORTANT: Never use `git add -A` or `git add .`**

Always explicitly add files one by one:
```bash
git add path/to/file1.md
git add path/to/file2.md
git add CHANGELOG.md
```

This forces deliberate review of each changed file before committing.

The canonical and complete commit process is documented in the contribution guide.

**➡️ See [CONTRIBUTING.md](CONTRIBUTING.md#commit-guidelines) for the full guidelines.**

**🤖 For AI assistants:** Use the deliberate commits workflow to ensure proper review and commit structure:
**➡️ See [content/prompt-workflow-deliberate-commits.md](content/prompt-workflow-deliberate-commits.md)**

## Relating Content

Files reference each other in the `related` field:

```yaml
---
related:
  - prompt-task-testing.md
  - research-finding-refactoring.md
  - example-auth-refactoring.md
---
```

No folders needed - the flat structure and metadata make relationships clear.

## Why This Structure?

- **One folder** - Easy to find everything
- **Slugified names** - Filenames show type and topic
- **Rich metadata** - Search by any field
- **Related field** - Explicit connections
- **Simple tools** - Just a few commands

## Quality Standards

1. All files have complete metadata
2. Prompts include tested examples
3. Research cites sources
4. Examples show real usage
5. Related files are linked when they materially improve navigation

See CONTRIBUTING.md for full guidelines.

## Git & Workflow Discipline

- **Never use `git add -A`** — always stage specific files with explicit paths
- **Per-ticket pipeline**: always follow `TDD → ro5u → fix → commit → next ticket`

<!-- BEGIN BEADS INTEGRATION v:1 profile:minimal hash:7510c1e2 -->
## Beads Issue Tracker

This project uses **bd (beads)** for issue tracking. Run `bd prime` to see full workflow context and commands.

### Quick Reference

```bash
bd ready              # Find available work
bd show <id>          # View issue details
bd update <id> --claim  # Claim work
bd close <id>         # Complete work
```

### Rules

- Use `bd` for ALL task tracking — do NOT use TodoWrite, TaskCreate, or markdown TODO lists
- Run `bd prime` for detailed command reference and session close protocol
- Use `bd remember` for persistent knowledge — do NOT use MEMORY.md files

**Architecture in one line:** issues live in a local Dolt DB; sync uses `refs/dolt/data` on your git remote; `.beads/issues.jsonl` is a passive export. See https://github.com/gastownhall/beads/blob/main/docs/SYNC_CONCEPTS.md for details and anti-patterns.

## Session Completion

**When ending a work session**, you MUST complete ALL steps below. Work is NOT complete until `git push` succeeds.

**MANDATORY WORKFLOW:**

1. **File issues for remaining work** - Create issues for anything that needs follow-up
2. **Run quality gates** (if code changed) - Tests, linters, builds
3. **Update issue status** - Close finished work, update in-progress items
4. **PUSH TO REMOTE** - This is MANDATORY:
   ```bash
   git pull --rebase
   git push
   git status  # MUST show "up to date with origin"
   ```
5. **Clean up** - Clear stashes, prune remote branches
6. **Verify** - All changes committed AND pushed
7. **Hand off** - Provide context for next session

**CRITICAL RULES:**
- Work is NOT complete until `git push` succeeds
- NEVER stop before pushing - that leaves work stranded locally
- NEVER say "ready to push when you are" - YOU must push
- If push fails, resolve and retry until it succeeds
<!-- END BEADS INTEGRATION -->
<!-- DDL:START -->

## dulce-de-leche (ddl v0.8.0)

Orchestrator for the charly-vibes tool ecosystem. Run `ddl init` to
install and configure all tools. Run `ddl status` for a health overview.

Commands:
- init     Bootstrap the toolset
- install  Install a single tool
- status   Show health overview
- doctor   Run diagnostics
- version  Show versions
- upgrade  Update tools
- migrate  Migrate configs
- scope    Show active .ddl/

<!-- DDL:END -->
<!-- SESSION-PROTOCOL:START -->

## Session-close protocol (every harness, every session)

A work session is NOT complete when the edits are done — it is complete
when the tracker and git reflect it. Close out with this ritual:

1. File issues for remaining work: `bd create <title>` (bd owns issue
   lifecycle; do not leave follow-ups in chat or TODO comments).
2. Run the quality gates: `just ci` (tests/linters/build; red -> green
   before you commit).
3. Close finished work with evidence: `bd close <id> -r "<what shipped,
   how verified>"`.
4. Export the tracker (git is the sync mechanism; the global gitignore
   excludes `.beads/`, hence the forced add):
   `bd export -o .beads/issues.jsonl && git add -f .beads/issues.jsonl && git commit`
5. `git pull --rebase` then `git push`. Work is NOT complete until the
   push succeeds; never say "ready to push when you are" — push.
6. `wai close` so the next session can resume cleanly.

<!-- SESSION-PROTOCOL:END -->
<!-- BEADS-SEMANTICS:START -->

## Beads storage semantics

- The live bd database is per-machine — it is never committed.
- `.beads/issues.jsonl` is the committed export, an output of `bd export`.
- Git is the sync mechanism: commit and pull/push the export like any
  tracked file. There is no dolt remote and no `bd dolt push`/`bd dolt pull`.

<!-- BEADS-SEMANTICS:END -->
