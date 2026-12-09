# Multi-Domain Execution Case Studies

The runs below illustrate how C.A.M.E. applies the same centralized router and validation loop across distinct domains.

---

## Case Study 1: Nightly Retail Operations Automation

**Objective:** Build a silent nightly automation for a small coffee shop that aggregates leftover pastry and coffee bean inventory from a local POS CSV export and emails a daily summary to the store manager.

**Observed Workflow:**
1. **Domain Profiling & Triage:** Phase 0 classified the task under *Retail Operations Automation* and adapted communication style for a non-technical business owner. `TRIAGE` approved a lightweight custom build.
2. **Blueprinting & Adaptive Inquiry:** `THEORIZE` mapped a minimal single-run Python package with a declarative schedule manifest (no custom daemon loops). `INQUIRE` paused execution to collect only the external inputs required at runtime (sender credentials, recipient email, and CSV path), pivoting cleanly when simpler authentication was supplied.
3. **Synthesis & Dry-Run Verification:** `SYNTHESIZE` generated the inventory parser, email composer, environment configuration, and schedule manifest. `VERIFY` ran the entrypoint inside an air-gapped Python 3.11 Docker container with `CAME_DRY_RUN=1` to confirm parsing and email formatting logic without triggering external SMTP traffic.
4. **Handover:** `COMPLETE` produced a plain-English `CAME_HANDOVER.md` setup guide and packaged the workspace for database-backed ZIP download.

---

## Case Study 2: Computational Research Pipeline (Rock-Cut Architecture Analysis)

**Objective:** Research the structural engineering and acoustic properties of historical rock-cut cave complexes in Maharashtra compared to later monuments such as Shaniwar Wada, producing a structured computational research pipeline and LaTeX output.

**Observed Workflow:**
1. **Computational Framing:** Rather than generating a pure text essay from memory, `THEORIZE` architected a modular Python research pipeline covering external data acquisition (Wikipedia, Crossref, arXiv), acoustic simulation (`pyroomacoustics`), structural modeling (`scipy.sparse`), plotting (`matplotlib`, `plotly`), and LaTeX assembly.
2. **Air-Gapped Failure Recovery:** During offline `VERIFY`, outbound HTTP requests hit the container's air-gapped network boundary (`ProxyError`). `EVALUATE` diagnosed the missing offline resilience and routed back to `SYNTHESIZE` to add deterministic local cache fallbacks and dry-run guards.
3. **Live-Fire Self-Healing:** When `EXECUTE` ran with live network access, the pipeline hit an HTTP `403` from Wikipedia (missing `User-Agent` header) and an `AttributeError` in exception handling (`urllib.error.ProxyError`). The Router captured the traceback, dispatched a targeted patch to `SYNTHESIZE` for `src/data_fetch/fetcher.py`, re-verified offline, and completed live execution with exit code `0`, generating visual artifacts (`acoustic.png`, `comparative.png`, `structural.html`) and `output/manuscript.tex`.