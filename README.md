# harness-judge

A harness review skill that forces evidence before recommendations.

`harness-judge` is a Claude Skill for reviewing multi-agent harness design. It does **not** evaluate whether an agent prompt sounds convincing. It evaluates whether the harness can survive execution.

The skill separates declared design surfaces from executable runtime surfaces, then reviews role boundaries, safety nets, phase/lane execution strategy, verification, eval coverage, context hygiene, spec/runtime alignment, and artifact ownership.

The goal is not to produce a long critique. The goal is to identify the 2–3 structural problems most likely to break the system in production, then produce evidence-based, subtype-driven, minimal fixes in the right order.

---

## Why this exists

Agent systems often look correct in documentation but fail at runtime.

A `CLAUDE.md` may describe a verifier that does not exist.  
A hook may be documented but not wired into the runtime.  
An orchestrator may claim to only route work while silently performing task-work.  
Multiple agents may write to the same artifact path.  
Evals may exist, but only cover the happy path.

`harness-judge` is designed to catch those structural failures.

It forces the review to follow this sequence:

1. Find evidence from files or runtime surfaces.
2. Name the failure mode.
3. Match the failure to a subtype.
4. Recommend the smallest sufficient harness intervention.
5. Rank only the highest-impact findings.

The core idea is simple:

> Do not let harness reviews collapse into generic advice.

---

## What it reviews

`harness-judge` reviews nine dimensions:

| Dimension | Question |
|---|---|
| D1 Role Architecture | Are roles narrow, named, and non-overlapping? |
| D2 Knowledge Architecture | Is domain knowledge explicit, versioned, and canonical? |
| D3 Safety Net Coverage | Are critical behaviors enforced by gates/hooks, not only prompts? |
| D4 Phase vs Lane | Are serial and parallel tasks correctly separated? |
| D5 Verification | Is completion independently verified against predefined criteria? |
| D6 Eval Coverage | Are evals tagged, adversarial, and separated from tuning? |
| D7 Context Hygiene | Are tools, outputs, and context managed deliberately? |
| D8 Spec vs Runtime | Do declared docs match executable runtime surfaces? |
| D9 Artifact Governance | Are artifact ownership, idempotence, and replay handled? |

---

## Key design principles

### 1. Runtime beats documentation

Documentation is not enough.

The skill explicitly distinguishes between:

- **Declared surfaces**: `CLAUDE.md`, `AGENTS.md`, skill files, architecture docs
- **Executable surfaces**: runtime agents, hook implementations, contracts, write-scope policies, packaged entrypoints

If the docs say one thing and the runtime enforces another, the runtime wins.

### 2. Evidence before labels

The reviewer must not choose a subtype first and then backfill evidence.

The required order is:

```text
evidence → failure mode → subtype → fix
```

This avoids ceremonial diagnosis, where the report looks structured but the recommendation is not grounded.

### 3. Advisory instructions are not enough

Important review requirements are encoded into the output schema, not left as prose advice.

Fixes and changes require fields such as:

- `Evidence`
- `What`
- `Where`
- `Why`
- `Order`
- `Depends on`
- `Framework`
- `Verify`

This makes recommendations harder to keep vague.

### 4. Top 3 over exhaustive criticism

The skill still scans all dimensions, but it force-ranks findings by production impact.

A concrete critical finding with a precise fix is more valuable than ten generic warnings.

---

## Recommendation model

`harness-judge` ships with a companion framework:

```text
harness-judge/
  SKILL.md
  references/
    recommendation-framework.md
```

The framework maps findings to subtype IDs and intervention patterns.

Examples:

- `D1.FAIL.GOD_AGENT`
- `D3.FAIL.PROMPT_ONLY`
- `D5.FAIL.SELF_VERIFY`
- `D6.WARN.UNTAGGED_EVALS`
- `D9.FAIL.MULTI_WRITER`

A recommendation should not say:

> Add a verifier.

It should say:

> Add an independent verification pass with non-editing write scope, checked against predefined acceptance criteria, ordered after the role-boundary fix, and verified by an observable completion gate.

---

## Review depth

`harness-judge` supports three review depths:

| Mode | Use when | Output |
|---|---|---|
| `quick` | First-pass triage | Verdict + Top 3 findings |
| `standard` | Default design review | D1–D9 summary table + Top 3 + fixes |
| `deep` | Pre-launch or handoff audit | Full findings, full fixes, phase/lane graph, eval gaps |

Quick mode uses a shallow evidence budget. If runtime behavior was not inspected, it should label uncertain findings as risks rather than confirmed failures.

---

## When to use

Use this skill when reviewing:

- `CLAUDE.md` / `AGENTS.md`
- multi-agent harness specs
- orchestrator architecture
- agent role boundaries
- phase vs lane execution strategy
- safety net coverage
- verification and eval design
- runtime/spec alignment
- artifact and state governance

Single-agent systems are in scope only when they have explicit harness surfaces such as routing, tool subsets, gates, or verification loops.

---

## When not to use

Do not use this skill for:

- normal code review
- creating a new harness from scratch
- single-agent prompts with no harness surfaces
- live trace analysis as the primary task
- generic “how do I build X?” planning questions

This skill reviews an existing or described harness design. It does not replace a planning skill.

---

## Example usage

```text
Review this harness design:

- CLAUDE.md defines an orchestrator
- AGENTS.md defines worker roles
- runtime/contracts/path-policy.yaml defines write scopes
- runtime/hooks/pretool_guard.js blocks unsafe writes
- packages/planning and packages/implementation define separate lanes

Check whether the orchestrator is doing too much, whether verification is independent, and whether the backend/frontend work should run as phase or lane.
```

---

## Example output

```text
Review depth: standard

Top 3 Findings

#1 D8: Spec/runtime drift
Evidence: "CLAUDE.md declares verifier-agent, but runtime/agents has no verifier definition."
Why #1: The harness can claim independent verification while shipping without it.
→ see: Critical Issues

#2 D5: Self-verification
Evidence: "implementation-lane marks task DONE after its own check."
Why #2: Completion can be accepted without independent evidence.
→ see: Critical Issues

#3 D9: Overlapping artifact ownership
Evidence: "planning-lane and implementation-lane both write to artifacts/handoff.md."
Why #3: Retry or parallel execution can silently overwrite state.
→ see: Warnings
```

---

## Repository layout

```text
harness-judge/
  SKILL.md
  references/
    recommendation-framework.md
  README.md
```

`SKILL.md` contains the review workflow, scoring dimensions, and report format.  
`references/recommendation-framework.md` contains subtype IDs and intervention patterns.

---

## Status

This skill was developed through iterative review against real harness design cases and zero-context external review.

Current focus:

- evidence-first diagnosis
- spec/runtime drift detection
- subtype-based recommendations
- bounded runtime discovery
- Top 3 force-ranking
- repo-backed vs conceptual recommendation modes

Quantitative with-skill / without-skill benchmark results are not included in this README. If available, they should be tracked separately in release notes or eval reports.
