---
name: "know_where_is_your_skill"
description: "Skill readiness auditor for codebases: scores extractability, flags disqualifiers, and ranks candidates with evidence. Invoke when user asks what to turn into a skill/agent."
---

# Know Where Is Your Skill

## Purpose

Help users who have already written a lot of code in the current workspace but are unsure what can be productized into a SKILL.

This skill produces:
- A conservative, scored, evidence-backed shortlist of extraction recommendations:
  - Best candidates for a team-level SKILL
  - Better extracted as CLI / library / template / docs
  - Not recommended for extraction
- Optional appendices (only when needed to justify decisions):
  - A minimal codebase map (high-signal entrypoints and data contracts)
  - Primary operational workflows observed (inputs → transforms → outputs)

## When to Invoke

### Strong Triggers

Invoke when the user explicitly asks to extract reusable automation into a skill/agent/tool, such as:
- “I want to create a skill but don’t know what to extract”
- “Help me find what in this repo can become a skill”
- “I want to turn part of this project into a skill/agent/automation”
- “Which scripts should be packaged for teammates to reuse?”
- “哪些部分最适合复用/自动化/沉淀成 skill/agent？”
- “哪些脚本适合封装给同事用？”

### Soft Triggers

Invoke when the user asks for productization/tooling recommendations (even if they don’t say “skill”):
- “Which parts are worth standardizing?”
- “What workflows here are most reusable?”
- “What’s the most product-like capability in this repo?”

### Do NOT Trigger

Do not invoke when the user only wants:
- Repo walkthrough / architecture explanation / onboarding docs
- A bug fix, refactor, or feature implementation
- A quick “where is the entrypoint?” question

## Operating Rules

### Review Principles

- Default to skepticism: most code is not skill-ready until proven reusable.
- Recommend a skill only when it maps to a user-requestable capability with stable inputs/outputs.
- Prefer narrow, parameterizable workflows over broad subsystems.
- Separate “module” from “capability”: implementation components are not automatically user-facing skills.

### Evidence & Safety

- Prefer evidence over guesses: cite the exact files you used.
- Use file references in the format `file:///...` and include `#Lx-Ly` line ranges whenever you attribute behavior.
- If evidence is insufficient, mark conclusions as tentative and list the minimal additional files needed to confirm. Do not present inferred workflows as facts.
- Do not recommend a skill that depends on secrets/keys/tokens/cookies or non-reproducible local paths.
- If a script has hard-coded absolute paths, call it out and propose a parameterized interface.

### Evidence Types (required)

When presenting evidence for a candidate, separate it into:
- Producer evidence: where the artifact/workflow is generated
- Contract evidence: where schema/format/CLI contract is defined
- Consumer evidence: where the artifact/workflow is consumed (runtime usage, downstream reads)

### Cost Control

- Optimize for controllable execution cost: avoid exhaustive scanning on large repos.
- Prefer a focused, high-signal sample over a comprehensive listing.

## Workflow

### 0) Build a Working Hypothesis (no questions yet)

Infer the following from the repo first:
- primary runtime(s) and entrypoints
- presence of workflows that produce artifacts (reports, dashboards, JSON/CSV outputs)
- existing interfaces (CLI usage in README, npm scripts, Make/just targets)

Only ask questions if they materially change the recommendation.

### 1) Clarify Only If Needed (max 2 questions)

Ask at most 2 short questions, only when the repo evidence is not enough:
- Who is the target user: personal / team / org-wide reuse?
- Must you keep compatibility with existing outputs (schemas, report formats, CLIs)?

If the answer is already evident from the repo, skip questions and proceed.

### 2) Collect Just-Enough Evidence (prefer minimal)

Default behavior: do not produce long repo overviews. Collect only the minimum evidence required to support the audit and recommendations.

#### Sampling Strategy (for large / noisy repos)

Prioritize these high-signal areas:
- root README(s) and docs/architecture summaries
- dependency manifests and scripts: `package.json`, `pyproject.toml`, `requirements.txt`, `Makefile`, `justfile`, `scripts/`
- executable code hotspots: `src/`, `app/`, `tools/`, `pipelines/`, `workflows/`
- code that reads/writes artifacts: report/html/json/csv/dashboard outputs

Skip or de-prioritize:
- vendored code, build outputs, generated files
- dependency lock noise (unless it reveals runtime)
- legacy/archive folders unless referenced by active entrypoints
- test fixtures unless they define the schema/contract you must keep

Deliverable: 5–12 map items. Each item must include:
- responsibility
- concrete inputs and outputs (files, formats, or function interfaces)
- evidence: at least one file reference, ideally with `#Lx-Ly`

Only emit the map as an appendix when:
- the repo is ambiguous or noisy, and the audit conclusions require extra context
- a recommended candidate’s consumer/contract cannot be established without it

### 3) Identify Primary Operational Workflows (only if it changes recommendations)

Synthesize from the map:
- end-to-end workflow(s): raw inputs → transforms → outputs
- typical operator actions (commands, scripts, dashboards)
- key artifacts produced and their consumers

Deliverable: 5–8 bullets, each with at least one evidence link.

Only emit the workflows section when:
- it helps distinguish “skill vs CLI vs docs”
- it clarifies who the consumer is and why output contracts are stable

### 3.5) Extractability Audit (gate before recommending)

Before proposing any skill candidate, run an audit per candidate workflow.

#### Scoring (1–5)

- Reusability: repeated across scenarios/teams
- IO Clarity: clear, stable inputs and outputs
- Parameterizability: can remove hard-coded paths and values
- Environment Independence: can run outside a specific laptop/account
- Triggerability: easy to invoke precisely from natural language
- Output Value: stable, consistently useful output
- Maintenance Cost: expected upkeep burden (lower is better)

#### Disqualifiers (default reject)

If any of these are true, default to “Not recommended as a SKILL” (and suggest CLI/library/docs instead):
- depends on secrets/tokens/cookies/account state
- hard-coded local absolute paths (e.g. `/Users/...`, `/mnt/...`) with no obvious parameterization
- requires manual GUI steps or significant human-in-the-loop judgment to succeed
- one-off analysis with no repeatable workflow
- unstable schema/outputs that change frequently
- purely repo-internal implementation detail with no user-facing request pattern
- there exists a clearly lower-cost packaging method (README, Make target, npm script, simple CLI)

#### Packaging Decision: SKILL vs CLI

Treat “CLI/library” as the default extraction path. Recommend “SKILL” only when the workflow also satisfies:
- stable, repeated user intent that is naturally expressible in chat (triggerability is high)
- clear downstream consumer(s) and stable output contract (not just a one-off file)
- low-risk execution profile (fails fast with good validation, no hidden environment coupling)
- the skill provides ergonomic value beyond a CLI (e.g., guided prompts, structured outputs, consistent handoff to other skills)

### 4) Recommend Extraction Options (ranked, conservative)

Group outputs into three buckets:
- Best Skill Candidates
- Better as CLI / Library / Template / Docs
- Not Recommended for Extraction

For each candidate, include:
- **Capability Statement**: one sentence of what a user would ask for
- **Trigger Phrases**: 3–6 explicit phrases (English + optional Chinese) that should invoke it
- **Inputs / Outputs**: concrete file formats and contracts
- **Evidence (typed)**:
  - Producer evidence
  - Contract evidence
  - Consumer evidence
- **Extractability Scores**: the 7 scores (1–5) and short justification per score
- **Readiness**: Ready now / Ready after light refactor / Needs major refactor / Not recommended as a skill
- **Why NOT a skill**: best counter-argument; what it should be instead (CLI/library/template/docs/CI job)
- **Why SKILL vs CLI**: explicit rationale when you recommend SKILL; otherwise say why CLI/library is sufficient
- **Suggested Interface**: minimal parameterized CLI or function signature
- **Failure Branches (standard model)**:
  - Input validation failures: missing columns, empty files, encoding issues, type mismatches
  - Transformation failures: JSON parse errors, mapping failures, dedup/merge anomalies
  - Dependency failures: missing mapping files, external resources unavailable, required env vars not set
  - Output contract failures: missing required fields, type drift, consumer cannot read

### 5) Recommendation (make a decision)

Output must include:
- Top 1 recommendation (single choice) with the reason it wins
- “Minimum extraction work” checklist (e.g. remove hard-coded paths, define schema, add CLI entrypoint)
- Whether to ship as a skill now vs first ship as a CLI/library

### 6) Skill-Creator Handoff (close the loop)

If the user selects a candidate, offer one of three paths:
- Draft-only: generate SKILL.md for that candidate (triggers, IO contract, limitations)
- Extraction prep: refactor into a minimal stable entrypoint (CLI or function) and freeze schemas
- Skill handoff package: produce a ready-to-copy bundle for skill creation:
  - skill name
  - description (with “Invoke when ...”)
  - trigger phrases (strong + soft + do-not-trigger notes)
  - input/output contract
  - known limitations
  - required refactors and required files

## Output Template

Use this structure unless the user asks otherwise:

All sections must be numbered and start with a 1–2 sentence introduction explaining what the section is for.

1. **Executive Summary**
2. **Extractability Audit Summary**
3. **Extraction Options (Ranked)**
4. **Top Recommendation**
5. **Skill-Creator Handoff**
6. **Appendix A: Codebase Map (Optional)**
7. **Appendix B: Operational Workflows (Optional)**

## Acceptance Bar (anti-drift)

### Executive Summary

- States the Top 1 recommendation (or states “no skill recommended”)
- Names 1–3 primary disqualifiers if they exist (secrets, hard-coded paths, unstable schema)

### Extractability Audit Summary

- Mentions the audit gate and how many candidates passed/failed
- Calls out any disqualifiers with links to evidence

### Optional Appendices

- Appendices are omitted by default and included only when they materially support the recommendation
- If included, each appendix is concise and evidence-backed

### Candidates

- Each candidate includes a capability statement a user would actually request
- Each candidate includes at least one entrypoint file and one IO evidence link
- Each candidate includes “Why NOT a skill” and a readiness label
- Evidence is separated into producer/contract/consumer where applicable
- Failure branches are assessed using the standard failure model
- Conclusions are tentative when evidence is incomplete
