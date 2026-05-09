# Harness Recommendation Framework

When a dimension fails or warns, the Fix should be grounded in this framework — not just "add a verifier" in the abstract, but the specific harness intervention pattern that addresses the failure mode.

Core principle: **Agent = Model + Harness**. The model provides intelligence; the harness closes every gap the model cannot handle natively. Recommendations improve the harness, not the model.

---

## Use with `SKILL.md`

This file is a prescription reference, not an independent scoring rubric. First establish evidence and severity in `SKILL.md`; then select the matching subtype below. Do not select a subtype label first and backfill evidence.

If no existing subtype matches a finding, do not force-fit it. Use `D<N>.<STATUS>.UNLISTED — <one-line description>` where `<STATUS>` matches the finding's severity (`FAIL` or `WARN`).

---

## Harness Component Taxonomy

Four layers. Every recommendation maps to one or more of these:

| Layer | What Lives Here |
|-------|----------------|
| **Storage & State** | Filesystem workspace, Git (multi-agent coordination, rollback), AGENTS.md (cross-session memory), plan files, artifact directories |
| **Execution & Verification** | Test runners, sandboxes, build tools, acceptance checklist middleware, staged verify-fix loops |
| **Context Management** | Skills + progressive disclosure, tool-output offloading to filesystem, compaction strategy, token-limit-aware context trimming middleware, session-start environment injection middleware |
| **Orchestration & Control** | System prompts, hooks/middleware, subagent spawning, model routing, role-scoped tool allowlists, write-scope policies, bounded verify-fix loop (verify → implement → verify, with a cap on retries) |

---

## D1 — Role Architecture

### FAIL: God-agent or overloaded orchestrator

**Subtype ID**: `D1.FAIL.GOD_AGENT` — one agent doing routing + implementation + verification
**Subtype ID**: `D1.FAIL.ORCHESTRATOR_TASKWORK` — orchestrator performing task-work (writes outputs, runs diagnostics)

**Pattern**: One agent doing routing + implementation + verification, or an orchestrator that performs task-work (writes outputs, runs diagnostics, produces artifacts).

**Recommended intervention** (pick the entry point that matches your subtype):
- **For `D1.FAIL.GOD_AGENT`**:
  - **Step 1 (minimum — sufficient alone)**: Add explicit write-scope policies per role. Assign each agent a declared set of writable paths; block writes outside that set via hook or policy. This alone reduces blast radius without requiring a structural split.
  - **Step 2 (only if Step 1 alone is insufficient)**: Decompose the god-agent into agents with non-overlapping responsibilities. The exact split depends on the target system's complexity — e.g., separate routing from execution, or separate implementation from verification. Workers get lean, phase-appropriate tool subsets.

- **For `D1.FAIL.ORCHESTRATOR_TASKWORK`**:
  - **Step 1 (minimum — sufficient alone)**: Audit orchestrator tool calls in a representative session. Identify calls that produce task-work output (file writes, artifact creation, diagnostic results). Remove write-path access for those operations from the orchestrator's tool list.
  - **Step 2 (only if Step 1 alone is insufficient)**: Enforce via hook layer — add a pretool guard that blocks write-path access from the orchestrator role entirely, so the restriction cannot drift back.

**What not to do**: Splitting into two agents where both still share the same tool catalog solves nothing. The split must come with scope restriction.

### WARN: Minor orchestrator scope creep
**Subtype ID**: `D1.WARN.SCOPE_CREEP` — orchestrator reads task-work surfaces or carries state it shouldn't, but doesn't execute implementations

**Pattern**: Orchestrator's tool list or write paths include task-work surfaces, but it only reads them for routing context rather than producing outputs.

**Recommended intervention**:
1. Audit the orchestrator's tool list and write paths. Remove task-work write access; replace with read-only inspection access where needed.
2. No structural agent split is required — just tighten scope policy.
3. Document which surfaces the orchestrator may read (routing context) vs. which it must never write.

---

## D2 — Knowledge Architecture

### FAIL: Multi-SSOT conflict or business rules in prose

**Subtype ID**: `D2.FAIL.MULTI_SSOT` — two files claim canonical authority with no precedence rule
**Subtype ID**: `D2.FAIL.RULES_AS_PROSE` — domain rules exist only in system prompt prose, not versioned files

**Pattern**: Two files claim canonical authority with no precedence rule, or domain rules exist only in system prompt prose rather than versioned files.

**Recommended intervention** (pick the entry point that matches your subtype):
- **For `D2.FAIL.MULTI_SSOT`**:
  1. Designate one file as the explicit canonical source per knowledge domain. Document the precedence chain: `CANONICAL.md > domain-pack > normalized-brief > projections`.
  2. Overlays must be explicitly named as overlays with `projection_of:` or equivalent — they cannot silently redefine semantics.
  3. The canonical file should be read-on-demand (Storage layer), not embedded in the prompt at startup.
- **For `D2.FAIL.RULES_AS_PROSE`**:
  1. Extract business rules from prose into a versioned knowledge file (e.g., `domain-rules.md` or `rules.yaml`).
  2. Reference the file from the agent's system prompt rather than inlining the rules.
  3. Add a smoke check: if the rules file is absent at runtime, the agent must escalate rather than invent.

**Signal of health**: "What did the agent know about X at time T?" is answerable from a file, not from a memory trace.

### WARN: Implicit knowledge precedence
**Subtype ID**: `D2.WARN.IMPLICIT_PRECEDENCE` — multiple files could be authoritative; no explicit rule states which wins

**Pattern**: Two or more files (CANONICAL.md, AGENTS.md, bundle.yaml) cover the same knowledge domain without a documented precedence order.

**Recommended intervention**:
1. Add a one-line precedence declaration at the top of the higher-authority file: "This file takes precedence over X and Y for [domain]."
2. No file content needs to change — only the declaration.
3. If both files are equally authoritative for different subdomain slices, document the split explicitly.

---

## D3 — Safety Nets

### FAIL: Critical behaviors enforced by prompt only

**Subtype ID**: `D3.FAIL.PROMPT_ONLY` — safety-critical behaviors enforced only by CLAUDE.md/prompt, no code-level enforcement
**Subtype ID**: `D3.FAIL.NO_GATE` — no acceptance_criteria required on dispatch

**Pattern**: No code-level enforcement. Rules exist in CLAUDE.md or agent.md but nothing stops the agent from violating them at execution time.

**Recommended intervention** (pick the entry point that matches your subtype):

- **For `D3.FAIL.PROMPT_ONLY`**:
  - **Step 1 (minimum — sufficient alone)**: Add a Gate — require `acceptance_criteria` on every dispatch message. Reject dispatches that lack a verifiable completion definition. Define what "done" looks like before dispatch, not after.
  - **Step 2 (only if Step 1 alone is insufficient)**: Add a Hook — pretool guards that inspect incoming tool calls and block scope violations before they execute. Hooks cannot be bypassed by the model, unlike rules or gates.

- **For `D3.FAIL.NO_GATE`**:
  - **Step 1 (minimum — sufficient alone)**: Add `acceptance_criteria` to dispatch messages. Add completion gate middleware (checks required artifacts before agent exit) to intercept agent completion signal and only allow exit if all checks pass.
  - **Step 2 (only if Step 1 alone is insufficient)**: Add explicit tool allowlists per agent (Role layer) to enforce scope at the capability level, not just at the completion boundary.

The sequence matters: Gate (Step 1) is faster to add and improves correctness. Hook (Step 2) is stronger enforcement that cannot be bypassed at runtime.

### WARN: Incomplete safety layer coverage
**Subtype ID**: `D3.WARN.MISSING_LAYERS` — 2–3 of the four safety layers present; no critical policy relies solely on Rule, but a layer is absent

**Pattern**: The design has Rule + Role layers but is missing Gate or Hook, or has Hook but no Role scoping.

**Recommended intervention**:
1. Identify the missing layer. Do not add all layers in one pass.
2. Gate layer (lightest addition): require `acceptance_criteria` on all dispatch messages — reject dispatches that lack a verifiable completion definition.
3. Role layer (if missing): add an explicit tool allowlist per agent. Even a short list (5–10 tools) is better than none.
4. Hook layer: if adding hooks, start with a pretool guard on the highest-risk operation only.

---

## D4 — Phase vs Lane

### WARN: Sequential pipeline with parallelizable steps

**Subtype ID**: `D4.WARN.MISSED_PARALLEL` — steps that could run in parallel are serialized with no rationale

**Pattern**: Steps that have no dependency on each other run in serial, adding unnecessary latency.

**Recommended intervention**:
1. Define an **ideal trajectory baseline** — the minimum-step execution path with maximum parallelization. This becomes both the recommendation target and a performance eval baseline.
2. Declare non-overlapping write scopes for agents that will run in parallel. Two agents writing to the same artifact path cannot safely parallelize; scope isolation is a prerequisite.
3. Add a join gate between the parallel lane and the next serial phase: the downstream step starts only when all parallel branches have completed and their outputs pass a shape check.
4. Track `step ratio` (observed steps / ideal steps) as an efficiency metric. A ratio > 1.5 on known-parallelizable pipelines is a signal to investigate.

**What not to do**: Parallelizing without write-scope isolation causes silent file conflicts. The scope declaration must come first.

---

### FAIL: Fully sequential pipeline or unsafe parallel execution

**Subtype ID**: `D4.FAIL.ALL_SEQUENTIAL` — entire pipeline runs serial with no documented dependency justification
**Subtype ID**: `D4.FAIL.OVERLAPPING_WRITES` — agents execute in parallel while writing to the same artifact paths

**Recommended intervention** (pick the entry point that matches your subtype):
- **For `D4.FAIL.ALL_SEQUENTIAL`**:
  1. Build a dependency graph: for each step, list what its input depends on and what its output produces. Steps with no input/output dependency between them can run as a lane.
  2. Document the lanes explicitly — which steps run in parallel and what the join condition is.
  3. Add a join gate after each lane: the next serial step starts only when all parallel branches have completed and their outputs pass a shape check.
- **For `D4.FAIL.OVERLAPPING_WRITES`**:
  1. Audit artifact write paths per agent. Identify which paths are written by more than one agent.
  2. Assign single-writer ownership per artifact type. Encode this in write-scope policy.
  3. Do not run agents in parallel until write-scope isolation is documented and enforced — parallelizing without isolation causes silent file conflicts.

---

## D5 — Verification Architecture

### FAIL: Self-verification or no verification

**Subtype ID**: `D5.FAIL.SELF_VERIFY` — implementer judges own output
**Subtype ID**: `D5.FAIL.NO_VERIFY` — no verification step exists at all
**Subtype ID**: `D5.FAIL.POSTFACT_CRITERIA` — acceptance criteria defined after implementation, not before

**Pattern**: The implementer judges its own output, or completion is declared without any verification pass.

**Recommended intervention** (pick the entry point that matches your subtype):
- **For `D5.FAIL.SELF_VERIFY`**: Add an independent verifier with non-editing write scope (reports and scores only, no task-work paths). The verifier checks against pre-defined acceptance criteria — not the implementer's self-assessment. Allocate higher reasoning/context budget for planning and verification phases, standard budget for implementation — this ensures the verification pass gets sufficient reasoning capacity.
- **For `D5.FAIL.NO_VERIFY`**: Add any structured verification pass — even a harness-enforced checklist run after implementation is better than nothing. A bounded verify-fix loop (verify → implement → verify, with a cap on retries) at N attempts prevents unbounded retries.
- **For `D5.FAIL.POSTFACT_CRITERIA`**: Define acceptance criteria before dispatch, not after. Criteria invented post-implementation are not independent verification. Add completion gate middleware (checks required artifacts before agent exit) to intercept agent completion signal, run a checklist of required artifacts, and only allow exit if all checks pass.

**Calibration**: An independent agent is the gold standard but not the only valid design. A harness that enforces pre-defined criteria with fail-closed checks — even within the same agent — is better than no verification. Score FAIL only when there is genuinely no verification step.

### WARN: Same-agent verification
**Subtype ID**: `D5.WARN.SAME_AGENT_VERIFY` — verification exists but the implementing agent runs its own check

**Pattern**: The agent verifies its own output. The check may catch some errors, but is blind to the implementer's own reasoning errors.

**Recommended intervention**:
1. Separate the verification logic into a distinct pass: different system prompt state, post-completion hook, or a separate context window.
2. A new agent is not required — a harness-enforced checklist run after the implementation context is closed is sufficient.
3. Define acceptance criteria before implementation begins so the verification pass checks against an independent standard.

---

## D6 — Eval Coverage

### FAIL: No evals or happy-path only

**Subtype ID**: `D6.FAIL.NO_EVALS` — no evals exist
**Subtype ID**: `D6.FAIL.HAPPY_PATH_ONLY` — evals only test sunny path, no adversarial cases
**Subtype ID**: `D6.FAIL.HOLDOUT_MISSING` — same evals used for tuning and validation

**Pattern**: No evals exist, or all evals test the sunny path with no adversarial cases, or evals are used for both tuning and validation (no holdout).

**Recommended intervention** (pick the entry point that matches your subtype):
- **For `D6.FAIL.NO_EVALS`**: Source evals from three places: production trace errors (highest signal), external benchmarks adapted to the specific agent, hand-written unit cases for isolated behaviors. Start small — 10–20 well-sourced evals beats 1,000 noisy ones.
- **For `D6.FAIL.HAPPY_PATH_ONLY`**: Add adversarial cases. Tag each eval by behavioral category. Seven example categories worth covering: `tool_use`, `file_operations`, `retrieval`, `memory`, `conversation`, `summarization`, `unit_tests` *(these are examples, not a required taxonomy)*. Grouped analysis by tag reveals which harness components need work. Define an **ideal trajectory** per eval: the minimum correct execution path (fewest tool calls, maximized parallelization). Track four efficiency metrics: **step ratio** (observed/ideal steps), **tool call ratio** (actual/necessary invocations), **latency ratio**, **solve rate** (expected steps per second) *(example metrics — adapt to the agent's actual tool-call vocabulary)*.
- **For `D6.FAIL.HOLDOUT_MISSING`**: Split into optimization set (iterate against) and holdout set (never optimize against directly). Agents are "famous cheaters" — they will overfit visible evals.

**What not to do**: More evals ≠ better agents. A small, curated, tagged set beats a noisy large one. Curate and prune intentionally.

### WARN: Untagged evals
**Subtype ID**: `D6.WARN.UNTAGGED_EVALS` — evals exist but are not categorized by behavioral area; no ideal trajectory defined

**Pattern**: Evals exist but are a flat list with no behavioral grouping, making it impossible to identify which harness component needs improvement.

**Recommended intervention**:
1. Tag each existing eval by behavioral category (examples: tool_use, file_operations, retrieval, memory, conversation, summarization, unit_tests — or use categories specific to the agent's domain). This is a taxonomy, not a requirement to use exactly these labels.
2. Define one ideal trajectory per eval: the minimum correct tool-call sequence with maximum parallelization.
3. No new evals are needed for this step — tagging existing ones is sufficient.

---

## D7 — Context Hygiene

### FAIL: All tools loaded, no compaction

**Subtype ID**: `D7.FAIL.ALL_TOOLS_LOADED` — full tool catalog in context from start of every session
**Subtype ID**: `D7.FAIL.NO_COMPACTION` — no compaction strategy for long sessions

**Pattern**: The full tool catalog is in context from the start of every session. Tool outputs are returned inline. No compaction strategy for long sessions.

**Recommended intervention** (pick the entry point that matches your subtype):
- **For `D7.FAIL.ALL_TOOLS_LOADED`**:
  - **Step 1 (minimum — sufficient alone)**: Offload large tool outputs to the filesystem. When a tool response exceeds a token threshold, store the full content to a file and return only a summary + file path in context. This is the highest-impact, lowest-disruption change — it doesn't require restructuring the tool list.
  - **Step 2 (only if Step 1 alone is insufficient)**: Implement phase-appropriate tool subset loading. An agent in a planning phase should not have write tools in context; an agent in a verification phase should not have scaffold tools. This requires defining explicit phase boundaries and tool subsets per phase.

- **For `D7.FAIL.NO_COMPACTION`**:
  - **Step 1 (minimum — sufficient alone)**: Define a survival list — which context items are task-critical and must not be compressed (e.g., initial requirements, acceptance criteria). Apply trimming only to context outside that list.
  - **Step 2 (only if Step 1 alone is insufficient)**: Add session-start environment injection. Proactively inject directory structure, available CLIs, and workspace layout at session start so agents don't waste early turns on environment discovery.

### WARN: Partial context management
**Subtype ID**: `D7.WARN.PARTIAL_HYGIENE` — some context injection or compaction exists, but it is ad-hoc with no explicit strategy

**Pattern**: The agent injects some environment context or compacts occasionally, but there is no defined policy for what gets compressed, when, or what must survive compaction.

**Recommended intervention**:
1. Identify the highest-cost gap first (usually: tool outputs returned inline rather than offloaded to filesystem).
2. Fix the highest-cost gap only — do not attempt a full compaction strategy in one pass.
3. Define what must survive compaction (task-critical context from early turns) before implementing any trimming logic.

---

## D8 — Spec vs Runtime Alignment

### FAIL: Docs describe one thing, runtime enforces another

**Subtype ID**: `D8.FAIL.DOC_RUNTIME_DRIFT` — agents described in docs have no runtime definition, or hooks claimed but not implemented

**Pattern**: Agents described in docs have no runtime definition, or hooks are documented but not implemented, or capability lists in agent.md contradict the runtime contracts.

**Recommended intervention**:
- **Step 1 (minimum — sufficient alone)**: Audit the runtime directory against declared surfaces. For each agent described in docs, confirm a corresponding runtime definition exists. Document every gap found. Treat the runtime as authoritative — fix docs to match runtime, not the other way.
- **Step 2 (only if Step 1 alone is insufficient)**: Add a workspace-init smoke check that fails hard (not silently) if any declared agent lacks a runtime definition. Add a CI check that compares agent.md files against runtime policy files (path-policy.yaml, routing-policy.yaml) to prevent future drift from accumulating.

### WARN: Minor spec-runtime drift
**Subtype ID**: `D8.WARN.MINOR_DRIFT` — runtime has stricter or broader constraints than docs state; no agent is fully undocumented

**Pattern**: Some capability or restriction exists in the runtime that docs don't mention, or docs describe a behavior the runtime no longer enforces.

**Recommended intervention**:
1. Update docs to match the runtime — not the other way around. Changing runtime behavior to match stale docs risks breaking live behavior.
2. Add a comment or note in the diverging file explaining why the runtime differs from the original design intent.
3. Add a CI or workspace-init check that compares declared surfaces against runtime definitions to prevent future drift.

---

## D9 — Artifact Governance

### FAIL: Multiple writers to same path, non-idempotent operations

**Subtype ID**: `D9.FAIL.MULTI_WRITER` — two or more agents can write to the same artifact path
**Subtype ID**: `D9.FAIL.NON_IDEMPOTENT` — operations are not safe to replay

**Pattern**: Two agents can write to the same artifact location. Operations are not safe to replay. Pipeline cannot restart from a checkpoint.

**Recommended intervention** (pick the entry point that matches your subtype):
- **For `D9.FAIL.MULTI_WRITER`**:
  1. Define single-writer ownership per artifact type. Encode this in write-scope policies (Storage + Orchestration layers). No two agents should have overlapping `write_paths`.
  2. The verifier's write scope should be limited to `reports/` and `scores/` — it must never write to task-work artifact paths, or artifact ownership becomes ambiguous.
- **For `D9.FAIL.NON_IDEMPOTENT`**:
  1. Make operations idempotent where possible: writing a file is idempotent if the agent checks for existence and skips if the content would be identical. Running a test is idempotent if it produces deterministic output.
  2. Add checkpoint markers to the pipeline state file. Each completed step appends its artifact hash. On restart, completed steps are skipped; in-progress steps re-run from their last checkpoint.

### WARN: Partial write-scope overlap
**Subtype ID**: `D9.WARN.SCOPE_OVERLAP` — some agents have overlapping write paths, but it is not actively causing conflicts

**Pattern**: Multiple agents could write to the same artifact directory, but in practice they don't because of implicit timing or process separation.

**Recommended intervention**:
1. Enumerate overlapping paths explicitly — don't rely on implicit timing being safe.
2. Assign single-writer ownership for each artifact type and document it in write-scope policy.
3. Do not parallelize any steps that share write paths until ownership is documented and enforced.

---

## Recommendation Quality Standard

A good Fix recommendation should answer three questions:
1. **What**: The specific harness component or pattern to add/change
2. **Where**: The layer it belongs to (hook, middleware, contract, knowledge file) and ideally the specific file
3. **Why it matters**: The production failure mode it prevents

A weak recommendation says "add a verifier agent." A strong one says "add a verifier agent with `write_task_work_surfaces: false` in its path policy, define acceptance criteria in acceptance-checklist.yaml before dispatch, and add completion gate middleware (checks required artifacts before agent exit) to intercept exit signals — together these prevent the implementer self-approval pattern."
