# System Architecture & Engineering Trade-offs

This document details the core systems architecture behind C.A.M.E. (Cognitive Agentic Multi-Domain Engine) while keeping proprietary prompts, internal schemas, and orchestration source code confidential.

---

## 1. Hub-and-Spoke Metacognitive Routing

Multi-agent frameworks built on free-form peer-to-peer chat loops often suffer from quadratic token growth, role drift, and hard-to-trace execution cycles. C.A.M.E. replaces open-ended agent conversation with a **hub-and-spoke state machine**:

* **Metacognitive Router:** Acts as the central decision engine. It inspects a compressed snapshot of system state each turn and selects exactly one specialized actuator to invoke. The Router does not directly write files or run shell commands.
* **Stateless Intent Nodes:** Narrow-scope specialists (`TRIAGE`, `THEORIZE`, `EXPLORE`, `INQUIRE`, `SYNTHESIZE`, `DECOMPOSE`, `ACTUATE`, `VERIFY`, `EVALUATE`, `EXECUTE`, `COMPLETE`). Each node receives only the context slice required for its role and returns a structured `IntentDelta` containing new artifacts, facts, status transitions, or defect reports.
* **Cognitive Blackboard:** Merges each `IntentDelta` into canonical project state, tracks a rolling `action_ledger` to detect repetition, and enforces deterministic state transitions and loop circuit breakers.

---

## 2. Split-Brain Memory Architecture

To keep prompt contexts compact across multi-step builds, C.A.M.E. partitions memory into three distinct tiers:

1. **Working State (Ephemeral Blackboard):** Holds the active objective, architectural blueprint, Virtual File System (VFS) file index, truncated sandbox stdout/stderr logs, active defect tickets, and recent action history. Large files in the VFS are compressed into structural AST skeletons unless a file is explicitly targeted for patching.
2. **Long-Term Subconscious (Vector Store):** Separates ephemeral domain facts gathered during `EXPLORE` web research from persistent strategic paradigms queried dynamically based on current execution friction.
3. **Transactional Persistence (PostgreSQL):** Stores project metadata, chronological user interactions, per-provider token telemetry, DAG execution topology, and versioned VFS snapshots.

---

## 3. Dynamic Model Allocation Strategy

Routing every step of an autonomous workflow to a single frontier model creates high latency and unnecessary inference expense. C.A.M.E. decouples **orchestration logic** from **model compute** using a capability-based router:

* **Intent-to-Tier Mapping:** Models across supported providers are indexed by tier (`HEAVYWEIGHT`, `MID_TIER`, `LIGHTWEIGHT`) and capability tags.
  * *Lightweight Tier:* Handles low-latency operational tasks such as triage classification (`TRIAGE`), human gateway turns (`INQUIRE`), sandbox command assembly (`VERIFY`), and summary compression.
  * *Mid-Tier & Code Specialists:* Handles multi-file code and configuration generation (`SYNTHESIZE`).
  * *Heavyweight Reasoning Tier:* Reserved for central metacognitive routing, architectural blueprinting (`THEORIZE`), task graph compilation (`DECOMPOSE`), and root-cause failure diagnosis (`EVALUATE`).
* **Pre-Flight Context Filtering:** Before dispatching a request, the compute layer estimates prompt token load against each candidate model's context window, skipping models that would overflow.
* **Health Cooldowns & Automatic Failover:** Models hitting rate limits, daily quota caps, or endpoint errors are placed on timed cooldowns, and the router automatically fails over to the next highest-scoring candidate across configured providers.

---

## 4. Fractal DAG Decomposition

Flat multi-agent hierarchies struggle when an objective spans multiple coupled subsystems. C.A.M.E. uses **Fractal Architecture** to scale complexity on demand:

```text
[ Root Orchestrator (Depth 0) ]
       │
       ▼  (Triggered when blueprint exceeds single-context scope)
[ DECOMPOSE Intent ] ──► Compiles Directed Acyclic Graph (DAG)
       │
       ├──► [ Child Orchestrator: Node A (Depth 1) ] ──► Contract: src/models.py
       ├──► [ Child Orchestrator: Node B (Depth 1) ] ──► Contract: src/ingestion.py
       │           │
       │           ▼  (Unlocks downstream dependency once conquered)
       └──► [ Child Orchestrator: Node C (Depth 1) ] ──► Contract: src/pipeline.py
```

* **Contract-Scoped Sub-Tasks:** When a task exceeds single-context complexity, `DECOMPOSE` splits the blueprint into a Directed Acyclic Graph (DAG) where each node declares explicit file output contracts (`produces_contract`) and upstream dependencies.
* **Isolated Child Orchestrators:** Ready DAG nodes execute concurrently in worker threads. Each node spawns a child orchestrator (`depth + 1`) with an isolated memory scope containing only its assigned micro-task and required upstream contract files.
* **State Rollup:** Once child orchestrators complete, their verified artifacts merge back into the parent VFS and a rolling executive summary is compressed without polluting the root context.

---

## 5. Double-Gate Execution (`VERIFY` vs. `EXECUTE`)

Allowing unverified AI-generated scripts to make live network requests, send emails, or mutate external state is unsafe. C.A.M.E. enforces a strict two-stage execution boundary:

```text
[ SYNTHESIZE ] ──► [ GATE 1: VERIFY ] ──► [ EVALUATE ] ──► [ GATE 2: EXECUTE ]
                   (Air-Gapped Docker)    (Semantic Audit)  (Live Network + Secrets)
                   (CAME_DRY_RUN=1)                         (Only if live run needed)
```

1. **Gate 1: `VERIFY` (Air-Gapped Dry-Run):** Runs inside an ephemeral Docker container with outbound network proxies blocked and `CAME_DRY_RUN=1` injected into the environment. The auditor installs dependencies, seeds realistic mock input files, and executes the actual application entrypoint to verify runtime behavior without external side effects.
2. **Gate 2: `EXECUTE` (Live-Fire Actuation):** Unlocked only after `VERIFY` and `EVALUATE` confirm structural and semantic correctness, and invoked only when the user's objective requires live external data or immediate actuation. For scheduled background automations, `VERIFY` alone suffices and `EXECUTE` is skipped so recurring jobs do not fire prematurely.

---

## 6. Semantic Auditing Beyond Exit Code 0

A process exiting with code `0` frequently masks silent failures, such as empty data aggregations caused by mismatched column headers, swallowed exceptions, or stubbed placeholder functions.

The `EVALUATE` node audits both `stderr` tracebacks and `stdout` business outputs:

* **Root-Cause Classification:** Separates environmental faults (missing packages or air-gap network boundaries), syntactic faults (parse errors), and semantic faults (valid execution that produces empty or inaccurate results).
* **Anti-Reward-Hacking Enforcement:** Rejects shortcuts such as replacing failing commands with no-op exits or commenting out core logic, routing targeted single-file repair instructions back to `SYNTHESIZE`.

---

## 7. C.A.M.E. OS & `.cameauto` Zero-Token Runtime

Running an LLM loop every time a daily or hourly automation executes adds recurring API cost and non-deterministic latency. C.A.M.E. operates on a compiler-style model paired with **C.A.M.E. OS**, a dedicated host runtime for background automations:

* **Declarative Packaging (`.cameauto`):** When an objective involves scheduled or event-driven automation, C.A.M.E. separates application logic (`src/main.py`) from scheduling metadata (`.cameauto/manifest.json`). Generated scripts remain clean, single-run entrypoints without embedded daemon loops or custom cron wrappers.
* **Zero-Token Scheduled Execution:** Expensive AI compute is used once during build and verification. Once deployed to C.A.M.E. OS, the host scheduler reads `.cameauto/manifest.json` and triggers the verified script natively at hardware speed with zero LLM calls during routine execution.

---

## 8. Live Observability & Diskless Workspace Delivery

* **Glass-Box Telemetry:** Every routing decision, provider failover, token count, DAG state transition, and sandbox log is persisted in PostgreSQL and streamed over WebSockets to the React Flow workspace.
* **Mid-Flight Human Intervention:** Users can answer `INQUIRE` credential requests, inject mid-flight constraints that dynamically update domain rules, or halt execution at any point.
* **Database-Backed ZIP Exports:** Completed workspaces are packaged into ZIP archives in memory directly from PostgreSQL VFS records, decoupling final delivery from ephemeral container disk state.