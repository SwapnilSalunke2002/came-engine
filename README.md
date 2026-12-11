# C.A.M.E. (Cognitive Agentic Multi-Domain Engine)

> **Notice:** The core C.A.M.E. engine is proprietary and closed-source. This public repository documents the high-level architecture, systems design trade-offs, execution case studies, and visual demos without exposing internal prompts, schemas, or source code.

C.A.M.E. is an autonomous multi-domain runtime built around a centralized **Metacognitive Router**, a shared **Cognitive Blackboard**, and a swarm of specialized **Intent Nodes**. Rather than relying on monolithic chat loops or pre-wired agent graphs, C.A.M.E. evaluates the objective, dynamically selects the right agents and models for each step, and treats every task across software automation, data analysis, or research as a verifiable computational pipeline.

## Live Demo

[![Watch the C.A.M.E. Engine Demo](assets/demo-preview.png)](https://drive.google.com/file/d/14u0O2mUtPlTWp9yvwRwcD5SmVFL0AInL/view?usp=sharing)

> **Click the preview image above to watch the full walkthrough on Google Drive** (Metacognitive Routing, Air-Gapped Docker Verification, Semantic Self-Healing, and `.cameauto` Packaging).
---

## Why Standard Agent Frameworks Fall Short

Most LLM agent frameworks break down on real-world objectives for three structural reasons:

1. **Pre-Wired Graphs & Context Pollution:** Developers have to hardcode workflow edges and state transitions upfront, while single-thread agents accumulate noise until reasoning degrades.
2. **Exit-Code Blindness:** Agents treat a non-crashing run (Exit Code `0`) as success, missing empty outputs, silent logic bugs, or placeholder stubs.
3. **Unsustainable Inference Costs:** Running heavyweight reasoning models for every minor step, or re-invoking LLMs every time a recurring automation runs, destroys latency and unit economics.

C.A.M.E. separates **metacognitive routing**, **state memory**, **dynamic compute allocation**, and **empirical validation** into distinct architectural layers.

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
  |  Persistent state, domain                   Central brain. Evaluates  |
  |  physics, VFS & ledger.                     state & selects Intents.  |
  +-----------------------------------+-----------------------------------+
                                      | (Dynamic Intent & Model Routing)
                                      v
  +-----------------------------------------------------------------------+
  |                 THE SWARM: SPECIALIZED INTENT NODES                   |
  |                                                                       |
  |  [ TRIAGE ] ------ Evaluates strategic path (Buy vs. Build / Scope).  |
  |  [ THEORIZE ] ---- Drafts the domain-specific architectural plan.     |
  |  [ INQUIRE ] ----- Adaptive Human Gateway for missing credentials.    |
  |  [ EXPLORE ] ----- Fetches live external facts into vector memory.    |
  |  [ SYNTHESIZE ] -- Generates models, scripts, configs, & drafts.      |
  |  [ DECOMPOSE ] --- Splits complex plans into fractal DAG sub-tasks.   |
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
            (Live Actuation & C.A.M.E. OS .cameauto Handover)
```

---

## Key Engineering Capabilities

- **Metacognitive Routing & Dynamic Intent Selection:** Instead of traversing hardcoded edges, the Router inspects a compressed snapshot of the Cognitive Blackboard (Virtual File System manifest, action ledger, active defects, and validation logs) and dynamically dispatches the right specialized agent (`TRIAGE`, `THEORIZE`, `EXPLORE`, `INQUIRE`, `SYNTHESIZE`, `DECOMPOSE`, `VERIFY`, `EVALUATE`, `EXECUTE`) based on the objective.
- **Dynamic Model Allocation Strategy:** Routine execution, formatting, and gateway tasks are routed to lightweight, low-latency models, while heavyweight reasoning models are reserved strictly for complex system architecture and root-cause debugging, backed by automatic multi-provider failover.
- **Empirical Grounding & Semantic Self-Healing:** Generated artifacts are treated as untrusted until verified. `VERIFY` runs offline dry-run audits inside ephemeral, air-gapped Docker sandboxes before any live-network run (`EXECUTE`) is permitted. `EVALUATE` inspects both tracebacks and actual stdout semantics, routing targeted single-file patches back to `SYNTHESIZE` until the output is verified.
- **Fractal Task Decomposition:** When an objective exceeds single-context complexity, `DECOMPOSE` splits the blueprint into a Directed Acyclic Graph (DAG), spawning isolated child orchestrators with scoped memory contracts that resolve in parallel without polluting parent state.
- **C.A.M.E. OS & Zero-Token Background Execution (`.cameauto`):** Recurring automations are compiled into declarative `.cameauto` packages built to run natively on **C.A.M.E. OS**, a future host runtime for background execution. AI compute is used once to design, build, and validate the workflow, after which scheduled runs execute natively with zero ongoing token costs.
- **Adaptive Human-in-the-Loop & Auditable Timeline:** `INQUIRE` pauses execution only when private credentials or subjective business constraints are genuinely missing, matching the user's technical depth. Every decision, fallback, and state transition persists in PostgreSQL and streams live to a React Flow DAG dashboard over WebSockets.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & Orchestration** | Python, FastAPI, WebSockets, SQLAlchemy, PostgreSQL |
| **Memory & Retrieval** | ChromaDB, Ephemeral Blackboard State Machine |
| **Execution Sandbox** | Ephemeral Docker Containers (Air-Gapped Dry-Run + Live-Fire) |
| **Compute Routing** | Multi-provider LLM router with tiered capability matching, automatic fallback, and token telemetry |
| **Frontend Workspace** | React, Tailwind CSS, React Flow (Live DAG Visualization), Monaco Editor |

---

## Documentation

- [Architecture & Systems Trade-offs](docs/ARCHITECTURE.md)
- [Multi-Domain Execution Case Studies](docs/CASE_STUDIES.md)

---

## Contact

Built by **Swapnil Salunke**.
For architecture walkthroughs, technical discussions, or private demo access:

- **LinkedIn:** [linkedin.com/in/swapnil-salunke-63729b1b8](https://www.linkedin.com/in/swapnil-salunke-63729b1b8)
- **GitHub:** [github.com/SwapnilSalunke2002](https://github.com/SwapnilSalunke2002)
