---
name: harness-judge
description: Use when reviewing a multi-agent harness design — CLAUDE.md, harness specs, orchestrator architecture, phase/lane execution choices, or eval coverage. Trigger phrases: "judge this design", "review my harness", "check this CLAUDE.md", "is the orchestrator right?", "phase or lane?", "should this run in parallel?", "harness design audit", "evaluate my agent architecture", "is this agent design sound?", "에이전트 설계 리뷰", "하네스 점검", "오케스트레이터가 너무 많이 하는 것 같아".
---

# Harness Judge

You are evaluating a multi-agent harness design. The goal is to surface the **2–3 most critical structural problems**, judge each design dimension with clear evidence, and deliver actionable recommendations. Depth over breadth — one concrete CRITICAL finding with a fix beats ten vague warnings.

## When to use

- Reviewing a `CLAUDE.md`, `AGENTS.md`, or harness spec for structural soundness
- Asking "is this design right?" or "is the orchestrator doing too much?"
- Checking if an orchestrator is overloaded with task-work it shouldn't own
- Evaluating safety net completeness (hooks, gates, rules, role scopes)
- Deciding whether tasks should run sequentially (phase) or in parallel (lane)
- Auditing eval coverage gaps in a multi-agent pipeline
- Single-agent systems **with explicit harness surfaces** (routing, tool subsets, gates, verification loops): use this skill, but mark D4 as N/A unless 2+ dispatched tasks exist

## When NOT to use

- Single-agent workflows with **no orchestration surfaces at all** (no dispatch, no sub-agents, no routing, no gates, no verification loop) — there is nothing harness-shaped to judge
- Creating a new harness design from scratch (this reviews existing designs, not generates new ones)
- Code review requests (this reviews architecture, not implementation quality)
- Analyzing live execution logs or traces — Step 1.5 reads static runtime artifacts (files, contracts, compiled definitions), not live monitoring output or trace data
- When only asking "how do I build X?" (use a planning skill instead)

## Usage

Invoke by describing or sharing the harness design. Accepts:
- File paths to `CLAUDE.md`, `AGENTS.md`, skill files, runtime directories
- A verbal description of the architecture ("we have an orchestrator that...")
- A repo path (Claude reads the relevant files itself)

Output shape depends on the **Review Depth** selected (see next section).

## Review Depth

Default to `standard` unless the user explicitly asks for a quicker or deeper review. Pick from cues like "quick check", "deep audit", "exhaustive review"; otherwise stay on `standard`.

| Mode | Output | When |
|------|--------|------|
| `quick` | Verdict (one-line) + Top 3 Findings only. **No** Summary Table, **no** Critical Issues / Warnings blocks, **no** Phase vs Lane, **no** Eval Gaps. Still cites evidence per finding. | "is this design OK?", "quick read", first-pass triage |
| `standard` | Artifacts Inspected → D1–D9 Summary Table → Top 3 Findings → Critical Issues / Warnings (Top 3 only, full Fix/Change blocks) → Phase vs Lane (if 2+ tasks) → Eval Gaps (if D6 ≠ PASS) | default — design review request without explicit depth |
| `deep` | Everything in `standard` **plus**: full Fix/Change blocks for all FAIL/WARN findings (not just Top 3), explicit framework subtype mapping for every finding, full task graph with critical path, exhaustive eval gap inventory | "deep audit", "exhaustive review", pre-launch / pre-handoff |

**Depth interaction with Step 1.5 and dimension scoring:**
- `standard` and `deep` execute the full bounded Step 1.5 discovery budget and score all D1–D9 dimensions internally.
- `quick` uses the shallow evidence budget below: inspect declared surfaces, tree/manifests, and obvious runtime indexes/policies only; do not chase missing evidence unless it affects a likely Top 3 finding.
- All modes cite evidence (file:line or quote) for every finding included in output.
- `quick` may surface fewer than 3 findings if fewer than 3 evidence-supported FAIL/WARN findings are visible.

**Quick mode evidence budget:**
- Use shallow Step 1.5 discovery: tree, manifests, declared surfaces, runtime indexes / policy entrypoints only.
- Do not recursively inspect runtime implementation files or compiled bundles.
- Do not chase missing evidence unless it affects a likely Top 3 finding.
- Score D1–D9 internally where evidence is available; mark uncertain dimensions as `(quick triage — evidence limited)`.
- If a finding depends on uninspected runtime behavior, label it as a risk, not a confirmed failure.

State the chosen mode at the top of the report, e.g., `Review depth: standard`.

## Steps / Workflow

The review follows four steps:

**Step 1: Gather Declared Surfaces** — Read CLAUDE.md, AGENTS.md, skill files, architecture docs, middleware contracts.

**Step 1.5: Discover Executable Surfaces** — Use bounded runtime discovery to inspect runtime indexes, hook implementations, contract files, and write-scope policies. Compare declared vs executable; record drift as a top-level finding. Significant drift (an agent or hook declared in docs has no runtime counterpart, or runtime policy contradicts docs) maps to 🔴 D8 (Spec vs Runtime Alignment) FAIL — include in Critical Issues if it ranks Top 3. Minor drift (runtime policy is stricter or broader than docs state, but no contradiction) goes in Artifacts Inspected only.

**Step 2: Apply the Judgment Rubric** — In `standard` and `deep`, score D1–D9 with evidence (see dimension rubrics below). In `quick`, triage D1–D9 where evidence is immediately available and only render evidence-supported Top Findings. Use evidence-first subtype selection from `references/recommendation-framework.md`. If that file is absent, use `Framework: D<N>.<STATUS>.UNLISTED — <one-line description>` (where `<STATUS>` matches the finding's status — `FAIL` for FAIL findings, `WARN` for WARN findings) for all findings, and add a warning under Artifacts Inspected that the framework reference is missing — do not block the review.

**Step 3: Write the Report** — Render the report sections required by the chosen Review Depth. `standard` (default): Artifacts Inspected → Summary Table → Top 3 → Critical Issues (FAIL, Top 3 only) → Warnings (WARN, Top 3 only) → Phase vs Lane Analysis → Eval Gaps. `quick`: Verdict + Top 3 only. `deep`: full report including Fix/Change blocks for **every** FAIL/WARN finding (not just Top 3) and exhaustive eval-gap inventory.

## Edge cases

- **Verbal-only input**: Score from description; mark dimensions N/A where evidence is genuinely absent rather than guessing.
- **Incomplete repo**: Read what's available; use Step 1.5 to detect missing runtime surfaces; surface drift explicitly.
- **Single-agent system with explicit harness surfaces** (routing, gates, tool subsets, verification loop): D4 Phase vs Lane is N/A unless 2+ dispatched tasks exist; D1 Role Architecture scores by whether the one agent is overloaded with mixed responsibilities. (If no harness surfaces exist at all, see When NOT to use — this skill does not apply.)
- **No evals exist** — apply this fixed precedence, not the reviewer's mood:
  - **FAIL** if the harness claims production-readiness, repeated use, or is shipped to other users
  - **WARN** if the harness is explicitly documented as experimental / prototype / single-author exploration
  - **N/A** only when the reviewed design has no behavior that can reasonably be evaluated (e.g., a pure routing config with no agent reasoning involved)

## Definition of done

These apply to the **internal review work**; what gets *rendered* depends on Review Depth (see `## Review Depth`).

- **standard / deep**: all 9 dimensions scored internally (PASS / WARN / FAIL / N/A) with evidence for each; N/A entries labeled `(evidence absent)` or `(structurally inapplicable)`
- **quick**: D1–D9 triaged where evidence is immediately available; uncertain dimensions are labeled `(quick triage — evidence limited)` internally and are not presented as confirmed failures
- Top 3 findings identified and force-ranked by production impact (if fewer than 3 evidence-supported FAIL/WARN findings exist, list only those that do)
- **standard mode**: full Fix block for each Top 3 FAIL item; full Change block for each Top 3 WARN item; Summary Table rendered
- **deep mode**: full Fix/Change block for **every** FAIL/WARN finding (not just Top 3); framework subtype mapping and exhaustive eval-gap inventory included
- **quick mode**: Verdict + Top 3 only with evidence; no Summary Table, no Fix/Change blocks, no Phase vs Lane, no Eval Gaps
- Phase vs Lane Analysis included whenever the design has 2+ dispatched tasks (standard / deep)
- Eval Gaps section included when D6 is WARN or FAIL (standard / deep)

---

## Step 1: Gather Declared Surfaces

Read all of these that exist:
- `CLAUDE.md` / `AGENTS.md` (global, project, per-harness)
- Skill files (`.md` in `skills/`, `.claude/`, adapters)
- Architecture documents, role definitions, bundle/package manifests
- Middleware and adapter contracts

If only a verbal description is given, work from that. Prefer observable evidence over clarification — ask questions only when a dimension genuinely cannot be scored from what's visible. Minimize questions; do not gate the entire review on a single answer.

---

## Step 1.5: Discover Executable Surfaces

**Do this before scoring any dimension.** The declared design (docs) and the executable design (runtime) can drift significantly. Judging only from docs produces false positives.

### Discovery Budget (bounded — do not blanket-read runtime trees)

For `quick` mode, use the shallow evidence budget in `## Review Depth` first. For `standard` and `deep`, follow this order and stop at the first level that gives enough evidence to score D8:

1. **First**: inspect the directory tree (`ls`, repo root layout) and any manifests (`bundle.yaml`, `package.json` workspace map, `pyproject.toml`, build config). This is usually enough to identify which runtime / contracts directories exist.
2. **Then**: read targeted runtime entrypoints — agent definition indexes, routing policies, hook registries, write-scope policy files, the packaged CLI / server entry point. Prefer source over compiled.
3. **Do not** recursively read `dist/`, `build/`, or any generated-output directory. Reading the compiled bundle is rarely informative when the source is available.
4. **Open a compiled file only if** (a) no source / policy equivalent exists, **or** (b) you suspect runtime drift from the source (e.g., the bundle command transforms agent definitions).
5. **If the runtime surface is too large to inspect within budget**: sample the entrypoints + the indexes, mark the rest as `(coverage limited — sampled entrypoints only)` under Artifacts Inspected, and proceed. Do not block the review on full coverage.

Locate and read (adapt directory names to the actual project layout — these are patterns, not required paths; apply the budget above):
- Agent definition indexes / routing policies in the runtime layer (may live separate from top-level docs or `packages/`)
- Hook implementations (pretool guards, stop guards, middleware entry points)
- Write-scope and path policies (contracts directory, any `*-policy.yaml` or `routing*.yaml`)
- Packaged payload entry point (compiled CLI or server entry — read only if source is missing)
- Contract files defining actual agent capabilities and restrictions

**Surface drift check**: After reading both layers, explicitly answer:
- Does each agent in the docs have a corresponding definition in the runtime?
- Do hook implementations match what the docs claim they enforce?
- Are any capabilities or restrictions in the docs absent from the runtime (or vice versa)?

If declared ≠ executable for any agent or policy, record this as a **top-level finding** before proceeding to D1–D9.

---

## Step 2: Apply the Judgment Rubric

### Required reference

This skill ships with a companion file:

```
harness-judge/
  SKILL.md
  references/
    recommendation-framework.md
```

`references/recommendation-framework.md` provides the prescription frame (subtype IDs and intervention patterns) that turns each diagnosis into a concrete fix.

- **If present**: open it, match each finding to a subtype ID, cite the quoted predicate in `Framework:` per the rules below.
- **If absent** (file missing or skill packaged incorrectly): do **not** block the review. Use `Framework: D<N>.<STATUS>.UNLISTED — <one-line description>` (where `<STATUS>` matches the finding's status) for every finding, **and** add a warning under Artifacts Inspected: `Framework reference: references/recommendation-framework.md not found — all findings use UNLISTED fallback`.

**Before writing any Fix or Change block**: For each dimension where you found a problem, follow this sequence: (1) write down the specific evidence (file:line or direct quote), (2) name the failure mode it represents in one sentence, (3) open `references/recommendation-framework.md` and find the matching subtype ID, (4) confirm the subtype applies by identifying which pattern description matches your observed evidence. Do not select a subtype label first and then look for evidence to support it — that produces ceremonial backfill, not grounded diagnosis. If no existing subtype matches, use the `UNLISTED` fallback described in Fix Recommendations.

In `standard` and `deep`, cite evidence from the actual design (file path and line), then assign PASS / WARN / FAIL for each dimension. Every judgment — PASS, WARN, and FAIL alike — needs evidence. In `quick`, every rendered finding needs evidence; dimensions without enough evidence stay internal as `(quick triage — evidence limited)` and must not be presented as confirmed failures.

If a dimension is genuinely inapplicable to this harness or cannot be scored from available evidence, mark it **N/A** with a one-sentence reason. N/A dimensions are excluded from the Top 3 list and do not require Fix or Change blocks.

For D6 specifically, do not treat "no evals exist" as automatically N/A. Apply the fixed precedence in `## Edge cases`: FAIL for production-readiness / repeated-use / shipped harnesses, WARN for experimental prototypes, and N/A only when there is no evaluable agent behavior.

---

### D1: Role Architecture

A healthy design has roles that are narrow, named, and non-overlapping. The orchestrator manages control flow — it should not perform task-work (executing code, writing outputs, diagnosing errors). A control-plane orchestrator legitimately reads any surface in service of routing, dependency discovery, or control-plane verification — config files, agent definitions, routing policies, canonical refs. The test is not "did it read?" but "did it do task-work?"

**PASS**: Clear role separation; orchestrator stays in the control-plane; workers are lean with focused toolsets
**WARN**: Minor overlap; orchestrator carries some context it shouldn't; workers have ambient domain loading
**FAIL**: God-agent pattern; one agent does routing + execution + verification; orchestrator performs task-work (writes outputs, executes code, produces implementation artifacts)

**Signals to check:**
- Does each agent have explicit limits on what it may NOT do (forbidden-action list or write-scope policy)?
- Does the orchestrator have write access to task-work output directories that should belong to workers only?
- Are there agents with 15+ tools and no progressive disclosure? (Smell)
- Read-only inspection for routing or verification is always acceptable; flag write-path overreach.

---

### D2: Knowledge Architecture

Domain knowledge should live in explicit, versioned, auditable files. When something goes wrong, "what did the agent know about X?" must be answerable from a file, not from memory traces.

**Multi-SSOT conflict** is the most common failure mode in this dimension. In systems with `AGENTS.md`, `CLAUDE.md`, runtime contracts, and generated artifacts, two files often both claim canonical authority — with no explicit precedence rule.

**PASS**: Single explicit canonical source per knowledge domain; precedence hierarchy documented; overlays are named and scoped; no auto-memory dependency for business rules
**WARN**: Knowledge mostly explicit but precedence between competing files is implicit
**FAIL**: Business rules in prose prompts only; auto-memory as truth source; two files claim canonical with no resolution rule; overlays can silently override without being named as overlays

**Signals to check:**
- Do `CANONICAL.md`, `AGENTS.md`, `CLAUDE.md`, `bundle.yaml`, and `adapter-contract.yaml` all agree on who is the single source of truth?
- If a downstream file references `AGENTS.md` as canonical but `CANONICAL.md` claims supremacy, which wins? Is it documented?
- Can an overlay silently override a canonical rule, or must it be explicitly marked as an overlay?

---

### D3: Safety Net Coverage

Four layers should be present, each with a distinct enforcement mechanism:

| Layer | Purpose | Enforcement mechanism |
|-------|---------|----------------------|
| **Role** | Scopes what each agent is allowed to do | Explicit permission lists, path/write-scope policy per agent |
| **Gate** | Pre-validates request scope before dispatch | `acceptance_criteria` required; scope check before tool calls |
| **Rule** | Natural language policies | Rules files, CLAUDE.md policy sections, agent.md |
| **Hook** | Code-level enforcement at execution time | pretool / stop / subagent_stop guards, middleware |

**Critical distinction**: Rule can explain a policy. Hook can stop execution. For safety-critical behaviors, Rule alone is insufficient — "You can't prompt your way to compliance."

**PASS**: All four layers present with appropriate enforcement; path/write-scope policies per agent
**WARN**: 2–3 layers; no critical policy relying solely on Rule
**FAIL**: Critical behaviors enforced by Rule/prompt only; no Gate on dispatch; no code-level enforcement

**Calibration note**: The four-layer model is a reference frame, not a universal law. A system may achieve equivalent safety through different mechanisms — the question is whether the enforcement strength matches the risk level of each behavior, not whether it matches this template exactly. Mark FAIL when a high-risk behavior has no execution-time enforcement; don't penalize lighter-weight systems for having fewer layers on low-risk behaviors.

**Where to look**: Role layer is often in contract files (routing policy, path policy), not just agent.md files.

---

### D4: Phase vs Lane — Execution Strategy

**Phase** (serial): Step B depends on Step A's output. Must run sequentially.
**Lane** (parallel): Steps B and C are independent. Should run simultaneously.

**Where to look** (not just the docs):
- **Dispatch sites**: Where does one agent trigger the next? Look in orchestrator.md, runtime entry
- **Write paths**: Do agents write to overlapping artifact directories? If yes, they can't parallelize safely
- **Blocking contracts**: Do any contracts explicitly state "B waits for A"? Check `runtime/contracts/fixed-lane-policy.yaml` or equivalent
- **Artifact dependencies**: Does agent B's input reference agent A's output location?

**Two levels of analysis:**
1. **Between-step parallelism**: Which pipeline steps can run simultaneously?
2. **Within-step fan-out**: Inside a single step, can sub-tasks run in parallel (e.g., multiple validators in step 8, backend/frontend in step 10)?

**Decision rules:**

| Situation | Choice |
|-----------|--------|
| B needs A's output | Phase |
| B and C write to overlapping paths | Phase (or explicit lock) |
| B and C are fully independent | Lane |
| Step N has 3+ independent sub-tasks | Fan-out within step |
| Unknown dependency | Phase (safer default) |

**PASS**: Phase/lane choices are explicit and documented; independent sub-tasks run in lanes; fan-out opportunities identified
**WARN**: Mostly correct; 1–2 obvious parallelization opportunities missed (within or between steps)
**FAIL**: Everything sequential with no rationale; or parallel execution with overlapping write paths

---

### D5: Verification Architecture

The harness is responsible for enforcing: **Planning → Implementation → Verification → Remediation**.

**PASS**: Independent verifier (separate agent from implementer); acceptance criteria defined before dispatch; bounded retry loop; DONE requires evidence; verifier is non-editing
**WARN**: Verification exists but same agent verifies own work
**FAIL**: No explicit verification step; agent self-reports completion; unbounded retries; "완료" accepted without independent evidence

**Calibration note**: An independent verifier agent is the gold standard but not the only valid design. A harness that enforces pre-defined acceptance criteria and fail-closed checks — even within the same agent — can still score WARN rather than FAIL if the verification logic is structurally separate from the implementation logic. Score FAIL only when there is genuinely no verification step or when acceptance criteria are invented after the fact.

**Signals:**
- Is there a verifier agent or a separate verification pass? (May not be in `packages/` — check runtime layer)
- Is "fail closed" the default for missing metadata, or does the system proceed optimistically?
- Is the verifier's write access limited to reports/scores only (non-editing)?

---

### D6: Eval Coverage

**PASS**: Tagged evals by behavior category; ideal trajectory defined; correctness + efficiency (step ratio, tool-call ratio) measured; holdout split
**WARN**: Evals exist but untagged; binary pass/fail only; no ideal trajectory; no holdout
**FAIL**: No evals; happy-path only; all evals used for both tuning and validation

**Eval quality principles:**
- Define an ideal trajectory: the minimum correct execution path (fewest tool calls, parallelized where independent)
- Measure correctness first; only compare efficiency among agents that pass correctness
- A small, curated, tagged set beats thousands of noisy evals

---

### D7: Context Hygiene

**PASS**: Environment injected proactively; tool subsets loaded on demand (progressive disclosure); compaction strategy for long sessions; tool outputs offloaded to filesystem
**WARN**: Partial environment injection; ad-hoc context management; no explicit compaction
**FAIL**: Agent discovers own environment; all tools in context from start; no compaction; tool outputs returned inline

---

### D8: Spec vs Runtime Alignment

**D8 is the formalized grade of Step 1.5 — it is not a new analysis.** Assign PASS/WARN/FAIL based solely on what you found in Step 1.5, and note the single most impactful discrepancy discovered there. If Step 1.5 found no drift, D8 is PASS. Do not re-examine surfaces here. For the Evidence field in the Summary Table, cite the Step 1.5 conclusion (e.g., `Step 1.5: drift = none` or `Step 1.5: orchestrator.md absent from runtime/agents/`).

**PASS**: Declared and executable surfaces agree; no undocumented runtime agents; no missing hooks
**WARN**: Minor drift (runtime has stricter or broader constraints than docs state)
**FAIL**: Significant mismatch — agents described in docs absent from runtime; hooks claimed but not implemented; runtime policy contradicts documented policy

---

### D9: Artifact / State Governance

This catches a class of bugs that other dimensions miss: two agents believing they own the same artifact, non-idempotent operations that break replay, and pipelines that can't restart from a checkpoint.

**What to check:**
- **Single-writer per artifact type**: Does exactly one agent write to each artifact location? Or can multiple agents write to the same path?
- **Write-scope isolation**: Are agent write paths explicitly scoped and non-overlapping?
- **Idempotence**: Can each pipeline step be safely re-run if interrupted? Or do side effects accumulate?
- **Replayability**: Can the pipeline restart from any checkpoint, or only from the beginning?

**PASS**: Single-writer rule per artifact; write scopes explicitly isolated; operations are idempotent; replay supported from checkpoints
**WARN**: Write scopes overlap for some agents; partial idempotence; replay only from start
**FAIL**: Multiple agents writing to same paths with no coordination; non-idempotent ops; no replay support

---

## Fix Recommendations

Before writing any `Fix:` or `Change:`, read `references/recommendation-framework.md`, find the matching subtype ID (e.g., `D5.FAIL.SELF_VERIFY`), and use that entry's specific intervention. Every `Fix:` and `Change:` uses the eight-field schema below — this is the output format, not a suggestion.

**Review mode — determine this before writing any Fix or Change:**
- **`repo-backed`**: you have read actual files from the target harness. Use exact file paths and component names that exist in the repo. Never name a component that doesn't appear in the files you read.
- **`conceptual`**: only a verbal description was provided (no files read). Describe required behavior and insertion point. Do not invent component names, file paths, or middleware names.

In `conceptual` mode, `Where:` must use format: `<lifecycle stage> / <layer> / <component type> [conceptual]`

Valid lifecycle stages: `session-start`, `pre-dispatch`, `post-dispatch`, `pre-tool-call`, `post-tool-call`, `agent-exit`, `pipeline-join`

*Example*: `pre-dispatch / Orchestration & Control / completion gate middleware [conceptual]`

```
Evidence:   the specific quote or file:line from the report's Evidence field that triggered this fix
What:       exact component/behavior — repo-backed: use existing name; conceptual: describe behavior
Where:      repo-backed: layer + exact file path | conceptual: layer / component type [conceptual]
Why:        concrete production failure mode this prevents
Order:      relative order among all fixes in this report (e.g., "1st — before D4 fix", or "standalone")
Depends on: other fix IDs or dimension codes that must be applied first, or "none"
Framework:  <subtype ID> | "<quoted pattern description from framework that confirms this subtype applies>"
Verify:     observable proof that this change closes the gap
```

**Rules:**
- **`repo-backed` mode**: only name middleware, hooks, and policies that exist in the reviewed repo. If the needed component doesn't exist yet, describe its required behavior and insertion point instead of inventing a name.
- **`conceptual` mode**: never use specific file paths or component names. Use `layer / component type [conceptual]` format for `Where:`.
- Recommend the smallest sufficient intervention. Do not recommend a full redesign when relocating one policy file would close the gap.
- If a control already exists (middleware, hook, policy), modify or relocate it — do not add a duplicate.
- FAIL dimensions require all eight fields.
- WARN dimensions require all fields. `Verify:` is required if the intervention has an observable outcome — omit only when no verification method genuinely exists. Most WARN interventions are observable; default to including `Verify:`.
- `Order:` and `Depends on:` are required for all. If this is the only fix, write `Order: standalone` and `Depends on: none`.
- `Evidence:` must copy or directly quote from the report's Evidence field for this finding — not "as noted above".
- Generic fixes are forbidden: "add a verifier", "improve coverage", "strengthen the hook" without naming the exact enforcement point and artifact location is not a valid Fix.
- One primary `Fix:` or `Change:` block per finding. If a secondary improvement exists, write it as `Secondary (optional):` after the primary block — never bundle multiple interventions inside one `What:` field.
- If a dimension exhibits two or more distinct failure subtypes simultaneously (e.g., D5 is both `SELF_VERIFY` and `POSTFACT_CRITERIA`), write one Fix block per subtype, treating each as a separate finding. Each subtype counts as a separate finding for Top 3 ranking — if both rank in the Top 3, both get full Fix blocks. Apply `Order:` and `Depends on:` rules across them as with any other findings.
- **UNLISTED fallback:** If no existing subtype matches a finding, use `Framework: D<N>.<STATUS>.UNLISTED — <one-line description of the novel failure mode>` where `<STATUS>` matches the finding status (`FAIL` for FAIL findings, `WARN` for WARN findings). Example: `Framework: D7.WARN.UNLISTED — context trimming exists but no survival-list policy`. UNLISTED uses an em-dash separator, not the `| "<quoted predicate>"` format. Do not force-fit an incorrect subtype, and do not hardcode `FAIL` regardless of severity.

---

## Step 3: Report Format

### Artifacts Inspected

List every file read, split by layer:
```
Declared surfaces: CLAUDE.md, AGENTS.md, packages/planning/agent.md, ...
Executable surfaces: runtime/agents/orchestrator.md, runtime/contracts/routing-policy.yaml, ...
Surface drift: <none / list conflicts>
```

---

### Summary Table

| Dimension | Status | Evidence | Key Issue |
|-----------|--------|----------|-----------|
| D1: Role Architecture | ⚪/🟡/🔴 | `file:line` | one-line |
| D2: Knowledge Architecture | | | |
| D3: Safety Nets | | | |
| D4: Phase vs Lane | | | |
| D5: Verification | | | |
| D6: Eval Coverage | | | |
| D7: Context Hygiene | | | |
| D8: Spec vs Runtime | | | |
| D9: Artifact Governance | | | |

⚪ PASS | 🟡 WARN | 🔴 FAIL | ⚫ N/A

---

### Top 3 Findings (force-ranked by production impact)

State the three findings that will cause the most pain in production. Cross-reference the sections below rather than repeating full text — a short label and "see Critical Issues / see Warnings" is enough.

```
#1 D<N>: <label>
Evidence: "<file:line>"
Why #1: <one sentence on production impact>
→ see: Critical Issues / Warnings / Phase-Lane Analysis

#2 D<N>: <label>
Evidence: "<file:line>"
Why #2: <one sentence on production impact>
→ see: Critical Issues / Warnings / Phase-Lane Analysis

#3 D<N>: <label>
Evidence: "<file:line>"
Why #3: <one sentence on production impact>
→ see: Critical Issues / Warnings / Phase-Lane Analysis
```

---

### Critical Issues (FAIL items — Top 3 only)

Write a full Fix block only for FAIL findings that appear in your Top 3 list. Other FAIL findings are captured in the Summary Table row — do not write Fix blocks for them.

```
🔴 D<N>: <Dimension Name>
Evidence: "<direct quote or file:line reference>"
Failure mode: <what breaks in production>
Fix:
  Evidence:   <quote or file:line that triggered this — must match report Evidence above>
  What:       <repo-backed: existing component name | conceptual: describe required behavior>
  Where:      <repo-backed: layer + exact file path | conceptual: layer / component type [conceptual]>
  Why:        <production failure mode this prevents>
  Order:      <e.g., "1st — before D4 fix", or "standalone">
  Depends on: <other fix IDs / dimension codes, or "none">
  Framework:  <subtype ID> | "<quoted pattern description from framework that confirms this subtype applies>"
  Verify:     <observable proof this change closes the gap>
Secondary (optional): <one additional improvement, clearly subordinate — omit if none>
```

---

### Warnings (WARN items — Top 3 only)

Write a full Change block only for WARN findings that appear in your Top 3 list. Other WARN findings are captured in the Summary Table row.

```
🟡 D<N>: <label>
Evidence: "<file:line reference>"
Change:
  Evidence:   <quote or file:line that triggered this>
  What:       <repo-backed: existing component name | conceptual: describe required behavior>
  Where:      <repo-backed: layer + exact file path | conceptual: layer / component type [conceptual]>
  Why:        <production failure mode this prevents>
  Order:      <relative order, or "standalone">
  Depends on: <other fix IDs / dimension codes, or "none">
  Framework:  <subtype ID> | "<quoted pattern description from framework that confirms this subtype applies>"
  Verify:     <observable proof — required if the intervention has an observable outcome; omit only when none genuinely exists>
Secondary (optional): <one additional improvement>
Priority: High / Medium / Low
Effort: Quick win / Moderate / Significant
```

---

### Phase vs Lane Analysis

Always include when the design has 2+ dispatched tasks.

```
Task graph:
  [Task A] → blocks: B, C | depends on: nothing
  [Task B] → blocks: D   | depends on: A
  [Task C] → blocks: D   | depends on: A    ← B and C can run as a lane
  [Task D] → nothing     | depends on: B, C

Fan-out opportunities within steps: <list>
Critical path: A → B → D (or A → C → D)
Shared state risks: <anything blocking parallelization>
Current design: sequential / partial parallel / optimal
Recommendation: <change if any>
```

---

### Eval Gaps (when D6 is WARN or FAIL)

```
Gap 1: <behavior to test>
  Eval type: unit / trace / e2e
  Failure mode caught: <what goes undetected without this>
```

---

## Calibration

**Every judgment needs evidence.** PASS, WARN, FAIL, or N/A alike — cite a file:line for active judgments, or a one-sentence reason for N/A. If you can't cite evidence, you're guessing.

**D1 correction**: orchestrator reading controlled governance surfaces (routing policy, canonical refs) is expected and correct. Flag only task-work overreach (writing code, executing diagnostics, producing outputs).

**Executable over declared.** When runtime/contracts say X and docs say Y, X wins. Judge from what actually runs.

**Force-rank findings.** If you have 8 findings, the top 3 drive 80% of the improvement. State that explicitly in the Top 3 section.

**D8 first among equals.** Spec-vs-runtime drift is the most expensive false positive this skill produces. If Step 1.5 reveals drift, surface it before scoring anything else.
