# C.A.M.E. (Cognitive Agentic Multi-Domain Engine)

> **Notice:** The core C.A.M.E. engine is proprietary and closed-source. This public repository documents the high-level architecture, systems design trade-offs, execution case studies, and visual demos without exposing internal prompts, schemas, or source code.

C.A.M.E. is a multi-agent orchestration engine built around a centralized **Metacognitive Router**, a shared **Cognitive Blackboard**, and a swarm of isolated **Intent Nodes**. Rather than relying on monolithic chat loops, C.A.M.E. treats every objective across software automation, data analysis, or research as a verifiable computational pipeline.

<!-- Drag and drop your demo .mp4 directly into the GitHub README editor to embed a native video player -->

---

## Why Standard Agent Loops Fail

Most LLM agent frameworks break down on real tasks for three structural reasons:

1. **Context Pollution:** A single agent plans, fetches data, writes artifacts, and debugs in one thread, accumulating noise until reasoning degrades.
2. **Exit-Code Blindness:** Agents treat a non-crashing run (Exit Code `0`) as success, missing empty outputs, broken logic, or placeholder stubs.
3. **Unconstrained Retries:** Without explicit state tracking, agents repeat the same failing action or ask redundant clarifying questions.

C.A.M.E. separates **routing**, **state memory**, **specialized execution**, and **empirical validation** into distinct layers.

---

## High-Level Architecture

> *Note: The diagram below is a simplified conceptual representation of the production system.*

```text
=============================================================================
         C.A.M.E. : COGNITIVE AGENTIC MULTI-DOMAIN ENGINE
=============================================================================

                              [ HUMAN SPONSOR ]
                                      |
  +-----------------------------------v-----------------------------------+
  |                        THE SPLIT-BRAIN CORE                           |
  |                                                                       |
  |  [ COGNITIVE BLACKBOARD ] <---------------> [ METACOGNITIVE ROUTER ]  |
  |  Persistent state, domain                   Central controller.       |
  |  rules, VFS index & memory.                 Audits state & routes.    |
  +-----------------------------------+-----------------------------------+
                                      | (Dispatches ONE Intent per turn)
                                      v
  +-----------------------------------------------------------------------+
  |                 THE SWARM: SPECIALIZED INTENT NODES                   |
  |                                                                       |
  |  [ TRIAGE ] ------ Evaluates strategic path (Buy vs. Build / Scope).  |
  |  [ THEORIZE ] ---- Drafts the domain-specific architectural plan.     |
  |  [ INQUIRE ] ----- Adaptive Human Gateway for missing credentials.    |
  |  [ EXPLORE ] ----- Fetches live external facts into vector memory.    |
  |  [ SYNTHESIZE ] -- Generates models, scripts, configs, & drafts.      |
  |  [ DECOMPOSE ] --- Splits complex plans into parallel DAG tasks.      |
  +-----------------------------------+-----------------------------------+
                                      | (Pipelines & Artifacts)
                                      v
  +-----------------------------------------------------------------------+
  |                  THE EMPIRICAL VALIDATION ENGINE                      |
  |                                                                       |
  |  [ VERIFY ] ------ Runs air-gapped dry-run audits in Docker.          |
  |         |                                                             |
  |         v  (On Crash, Env Fault, or Semantic Mismatch)                |
  |  [ EVALUATE ] ---- Metacognitive Judge diagnoses root cause & routes  |
  |         |          back to [SYNTHESIZE] for a surgical fix.           |
  |         |                                                             |
  |         +--------> (Self-Healing OODA Loop)                           |
  +-----------------------------------+-----------------------------------+
                                      | (Verified Output)
                                      v
                       [ EXECUTE ] / [ COMPLETE ]
                 (Live Actuation & Packaged Handover)
```

---

## Key Engineering Capabilities

* **Deterministic Metacognitive Routing:** Each turn, the Router evaluates a compressed state snapshot (Virtual File System manifest, recent action ledger, active defects, and validation logs) and dispatches exactly one specialized intent.
* **Self-Healing OODA Loop:** Newly generated artifacts are treated as untrusted until verified. `VERIFY` runs execution inside ephemeral, air-gapped Docker containers. Failures route to `EVALUATE`, which isolates environmental, syntactic, or semantic faults and directs `SYNTHESIZE` to apply targeted single-file patches.
* **Two-Phase Execution Safety:** Dry-run validation (`VERIFY`) runs offline with side-effect locks enabled before any live-network run (`EXECUTE`) is permitted.
* **Adaptive Human-in-the-Loop Gateway:** `INQUIRE` pauses execution only when high-blast-radius inputs (credentials, recipient addresses, external targets) are missing, matches the technical depth of the user, and triggers an architectural pivot if the user supplies an alternative.
* **Stateless Persistence & Live Observability:** Project artifacts, token telemetry, and DAG states persist in PostgreSQL, stream live to a React Flow dashboard over WebSockets, and export as in-memory ZIP archives directly from the database.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Orchestration** | Python, FastAPI, WebSockets, SQLAlchemy, PostgreSQL |
| **Memory & Retrieval** | ChromaDB, Ephemeral Blackboard State Machine |
| **Execution Sandbox** | Ephemeral Docker Containers (Air-Gapped Dry-Run + Live-Fire) |
| **Compute Routing** | Multi-provider LLM router with automatic model fallback and token telemetry |
| **Frontend Workspace** | React, Tailwind CSS, React Flow (DAG Graph), Monaco Editor |

---

## Documentation

* [Architecture & Systems Trade-offs](docs/ARCHITECTURE.md)
* [Multi-Domain Execution Case Studies](docs/CASE_STUDIES.md)

---

## Contact

Built by **Swapnil Salunke**.
For architecture walkthroughs, technical discussions, or private demo access:

* **LinkedIn:** [linkedin.com/in/swapnil-salunke-63729b1b8](https://www.linkedin.com/in/swapnil-salunke-63729b1b8)
* **GitHub:** [github.com/SwapnilSalunke2002](https://github.com/SwapnilSalunke2002)