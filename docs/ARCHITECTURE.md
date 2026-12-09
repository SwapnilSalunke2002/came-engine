# System Architecture & Design Trade-offs

This document outlines the core engineering decisions behind C.A.M.E. while keeping proprietary prompts, internal scoring logic, and orchestration source code confidential.

## 1. Hub-and-Spoke Routing vs. Free-Form Agent Chat

Multi-agent systems that rely on open-ended agent-to-agent conversation suffer from quadratic token growth, role drift, and hard-to-debug loops.

C.A.M.E. enforces a hub-and-spoke state machine:

* **Metacognitive Router:** The sole decision-maker. It never directly mutates files or runs shell commands.
* **Stateless Intent Nodes:** Narrow-scope actuators that receive only the context slice needed for their role and return a structured delta (artifacts, status, defect tickets, or retrieved facts).
* **Cognitive Blackboard:** Merges deltas into canonical state and maintains an action ledger to detect repeated failure patterns and force lateral pivots.

## 2. Split-Brain Memory Tiers

To keep context windows clean across long runs, memory is partitioned into three tiers:

1. **Working State (Ephemeral Blackboard):** Current objective, active blueprint, VFS file manifest, truncated sandbox logs, and recent action history.
2. **Long-Term Subconscious (Vector Store):** External domain facts ingested during `EXPLORE` cycles alongside strategic problem-solving paradigms retrieved dynamically based on execution friction.
3. **Transactional Persistence (PostgreSQL):** Stores project metadata, multi-turn user interactions, per-model token telemetry, DAG topology, and VFS snapshots.

## 3. Isolated Dry-Run vs. Live-Fire Execution

Executing unverified AI-generated pipelines directly against live APIs or SMTP servers is unsafe. C.A.M.E. enforces a strict two-stage boundary:

* **`VERIFY` (Air-Gapped Dry-Run):** Spins up an ephemeral Docker container with restricted network egress and dry-run environment flags. Seeds mock input state, installs dependencies, and validates end-to-end execution without real-world side effects.
* **`EXECUTE` (Live-Fire):** Invoked only when the user's objective requires real-time external data or live actuation, and only after offline verification and evaluation pass.

## 4. Semantic Auditing Beyond Exit Code 0

A process exiting with code `0` often masks silent defects such as empty aggregations, skipped pipelines, or placeholder files.

The `EVALUATE` node audits both stderr tracebacks and stdout business outputs:

* Separates **environmental faults** (missing packages or proxy restrictions), **syntactic faults** (parse errors), and **semantic faults** (incomplete or invalid business output).
* Rejects specification gaming (such as replacing real checks with no-op commands) and requires targeted repairs via `SYNTHESIZE`.

## 5. Observability & Diskless Delivery

* **Live Telemetry:** Every phase transition, provider fallback, token count, and sandbox log is persisted and pushed over WebSockets to the React workspace.
* **Mid-Flight Intervention:** Users can answer `INQUIRE` prompts, inject mid-flight constraints/objections that update active domain rules, or manually halt execution.
* **In-Memory Exports:** Final project ZIP archives are constructed in RAM directly from PostgreSQL VFS records, eliminating dependency on local container disk state.