# Project Description

## Goal and Scope
Team OMID is developing software to discover and screen **donor–acceptor molecular pairs** for **transparent organic photovoltaics (OPVs)** in agricultural energy generation (agrivoltaics). The pipeline seeks pairs that maximize **Average Visible Transmittance (AVT)** and **Light Utilization Efficiency (LUE)** while protecting **Power Conversion Efficiency (PCE)**, then hands finalists to human **DFT** and **laboratory** review.

Phase 1 targets a single-host deployment with one workflow worker, SQLite (WAL mode) for transactional state, and private content-addressed files (SHA-256) for artifacts. Hardware telemetry/PAR sensors, field diagnostics, grid control/certification, autonomous DFT/synthesis, and automatic active-model retraining are outside Phase 1 scope.

## Core Components and Support Services

- **C1 Knowledge Sources:** Versioned `KnowledgeSnapshot` records, `Molecule` and ordered `Pair` entities, `Measurement` and `SpectrumCurve` data, grouped train/val/test splits (`SnapshotPair`), and approved `LiteraturePassage` retrieval.
- **C2 OPV Agent Orchestrator:** Pins immutable configuration (`ConfigSnapshot`), manages workflow execution via LangGraph/LangChain, handles leases/fencing/checkpoints/idempotency receipts, and routes revision loops.
- **C3 Generate and Validate:** Proposes donor/acceptor candidates (MatGPT adapter), validates/canonicalizes SMILES and roles via RDKit, applies novelty/diversity filters, records violations, and preserves parent lineage.
- **C4 Chemprop Property Prediction:** Evaluates valid pairs using Chemprop (multicomponent mode) to output `opv_likeness`, `donor_homo_eV`, `acceptor_lumo_eV`, `pce_percent`, `avt_fraction`, and `lue_percent`, along with uncertainty estimates and `in_domain` flags.
- **Transparent OPV Decision Gate:** Applies deterministic, versioned rules (`Accept`, `Revise`, `Escalate`, `Stop`) without LLM override; missing trust or required screening escalates rather than accepting.
- **C5 Outputs and Feedback:** Produces deduplicated Pareto-ranked shortlists (`ShortlistItem`), tracks human `DFT`/`LAB` handoffs, validates incoming `Feedback` (up to 100 measurements / 1 MiB per payload), and publishes new immutable snapshots without mutating historical runs.
- **G1–G4 Support Services:** `G1` Authentication & Authorization, `G2` In-App Notifications, `G3` Configuration & Manifests, and `G4` Logging & Audit.

## Key Units and Conventions

- `avt_fraction`: `[0, 1]` (e.g., `0.70` = 70% weighted visible transmission).
- `pce_percent` and `lue_percent`: percentage points (`0–100`), where `lue_percent = avt_fraction * pce_percent` (e.g., `0.70 * 8.0 = 5.6`).
- `donor_homo_eV` and `acceptor_lumo_eV`: electronvolts relative to vacuum.

## Technology Stack Summary

- **Orchestration & Workflow:** Python, LangChain (`1.4.3` candidate), LangGraph (`1.2.14` candidate).
- **Knowledge & Retrieval:** OPV2D / OPV-DB (`v1.1.0` proposed), Chroma (`1.5.9` candidate).
- **Generation & Cheminformatics:** MatGPT (CycleChemist reference), RDKit (`2026.03.6` candidate) + SA Score, NumPy, pandas.
- **Prediction & Ranking:** Chemprop (`2.3.1` multicomponent candidate), `pymoo` (`0.6.2` candidate).
- **UI & Storage:** Streamlit (`1.65.0` candidate), Plotly, Pydantic, SQLite (WAL), SHA-256 content-addressed storage.
- **Deferred / Reference-Only:** ChemCrow (`0.3.24` design pattern reference only); OPVC, MOE², P³, Graphormer, and DimeNet++ deferred to Phase 2 if needed.

See [tech-stack](specs/tech-stack.md) for more details.

## Requirements & Traceability Snapshot (v0.9.0)

- **Functional (`REQ-01` to `REQ-12`):** Bounded passage retrieval, immutable run creation (`202 Accepted`), RDKit/role validation before C4, ordered prediction batches, deterministic 4-outcome gate, bounded revision loops, Pareto shortlist ranking, human DFT/LAB handoffs, validated feedback snapshot publication, async run status (`GET` never advances workflow), deduplicated in-app notifications, and provenance-checked exports.
- **Non-Functional (`NFR-01` to `NFR-10`):** Audit atomicity, zero pair overlap across splits (plus separate scaffold audit), 24-hour idempotency + 60s lease / 20s heartbeat fencing, auth/ownership + fail-closed security, compute/retry limits (1–100 pairs, 1–10 iterations, 120s gen/pred deadlines, 1800s run budget, <=3 retries with 1s/2s backoff + 0–250 ms jitter), API stability, scientific unit/trust invariants, single-host restore reproducibility, reviewer usability (`>=4/5` within 120s), and read `p95 <= 2s`.
- **Constraints (`CON-01` to `CON-06`):** Mapped to software boundaries; open items tracked in `OQ-01` through `OQ-08`.

## Definition of done
### Feature checklist

- [ ] owner-reviewed cases and data; 
- [ ] applicable tests Pass with reproducible evidence; 
- [ ] independent code/design review; 
- [ ] requirements/spec/user docs updated; 
- [ ] no critical/high defect;
- [ ] responsible stakeholder/QA sign-off. 

### Project checklist

- [ ] 40 cases pass and all19 scoped requirements validated
- [ ] approved locks/limits and scope
- [ ] privacy/CON evidence reviewed
- [ ] zero unresolved major defect
- [ ] advisor and QA accept the release and known limitations
- [ ] full sources/evidence committed