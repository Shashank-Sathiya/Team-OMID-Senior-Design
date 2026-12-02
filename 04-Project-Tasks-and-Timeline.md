# Project Tasks and Timeline

> [!NOTE] Planning basis dated **October 26, 2026** (through **April 2027**). Historical milestones (`H1`–`H6`) reflect observed artifacts/progress; `M1`–`M13` and task dates are proposed internal team targets pending official course calendar confirmation.

## Task List (`T1`–`T25`)

|**Task ID**|**Owner**|**Task Description**|
|---|---|---|
|**T1**|Kyle Russell|Specify C1 Knowledge Sources evidence, requirements, unit conventions, and team roster baseline.|
|**T2**|Shashank Sathiyanarayanan|Develop C2 OPV Agent Orchestrator interfaces and G3 Configuration runtime environment.|
|**T3**|Jaxon Polo|Validate C3 Generate and Validate generator availability and RDKit rejection behavior.|
|**T4**|Arleen Monteiro|Investigate C4 Chemprop Property Prediction target coverage and training evidence.|
|**T5**|Nyla Spencer|Design C5 Outputs and Feedback dashboard, handoff, and feedback contracts.|
|**T6**|Kyle Russell|Develop C1 canonical ingestion, grouped splits, and immutable snapshots.|
|**T7**|Shashank Sathiyanarayanan|Develop C2 vertical workflow with pinned G3 Configuration.|
|**T8**|Jaxon Polo|Develop C3 constrained generator wrapper and candidate lineage.|
|**T9**|Arleen Monteiro|Develop C4 Chemprop training and inference adapters with model manifests.|
|**T10**|Nyla Spencer|Develop C5 dashboard status, fixture views, and error handling.|
|**T11**|Kyle Russell|Develop C1 approved-passage retrieval and snapshot index verification.|
|**T12**|Shashank Sathiyanarayanan|Develop C2 durable checkpoints, worker leases, and operation receipts.|
|**T13**|Jaxon Polo|Develop C3 novelty, diversity, and iteration constraint handling.|
|**T14**|Arleen Monteiro|Develop C4 calibrated uncertainty, domain flags, and AVT and LUE checks.|
|**T15**|Nyla Spencer|Develop C5 deterministic shortlist ranking and evidence views.|
|**T16**|Kyle Russell|Test C1 leakage controls, scaffold evaluation, and snapshot restoration.|
|**T17**|Jaxon Polo|Test C3 malformed chemistry, generator outages, and runtime compatibility.|
|**T18**|Arleen Monteiro|Develop Transparent OPV Decision Gate outcomes and versioned scientific policy.|
|**T19**|Nyla Spencer|Develop C5 handoffs, feedback publication, and G2 Notifications.|
|**T20**|Shashank Sathiyanarayanan|Test C2 recovery with G1 Auth/Authz and G4 Logging/Audit.|
|**T21**|Kyle Russell|Document C1 reproducible exports, feedback snapshots, and evidence archive.|
|**T22**|Jaxon Polo|Validate C3 bounded performance and reproducible candidate evaluation.|
|**T23**|Arleen Monteiro|Validate C4 Chemprop and Transparent OPV Decision Gate on held-out evidence.|
|**T24**|Nyla Spencer|Document C5 evaluation results, user guide, and final demonstration.|
|**T25**|Shashank Sathiyanarayanan|Validate C2 integrated release and G1–G4 deployment services.|

## Milestones (`H1`–`H6` Historical & `M1`–`M13` Planned)

| ID | Milestone | Date | Status / Dependencies |
| :--- | :--- | :--- | :--- |
| H1 | Project description and team contract | 2026-10-26 | Historical; roster/scope reconciliation open |
| H2 | Biographies and constraints essay | 2026-10-26 | Historical; submission/completeness verification open |
| H3 | User stories and use cases | 2026-10-26 | Historical; reconcile telemetry vs. molecular scope in T1 |
| H4 | D0, D1, and D2 design package | 2026-10-15 | Historical; D2 dated 2026-10-13 |
| H5 | Peer review notes and assessment | 2026-10-26 | Historical; match peer review exchange records |
| H6 | Initial CS implementation progress | 2026-10-22 | Historical; early setup/prototypes reported |
| M1 | Planning review and scope decision | 2026-10-30 | Requires initial T1–T5 findings |
| M2 | Assignments 5 and 6 and feasibility baseline | 2026-11-12 | Requires T1–T5; B1 |
| M3 | Vertical workflow contract checkpoint | 2026-11-20 | Requires T6–T10 in progress |
| M4 | First integrated vertical slice | 2026-12-03 | Requires T6–T10; B2 |
| M5 | Week 14 report and semester handoff | 2026-12-10 | Requires M4; B3 |
| M6 | Implementation semester restart | 2027-01-11 | Requires M5; N2; N3 |
| M7 | Persistent and scientifically bounded components | 2027-01-28 | Requires T11–T15; B4 |
| M8 | Dataset and split audit checkpoint | 2027-02-12 | Requires T16; T17 in progress |
| M9 | Scientific gate readiness | 2027-03-03 | Requires T16–T18; B5 |
| M10 | Human feedback and output readiness | 2027-03-17 | Requires T19; B6 |
| M11 | Integrated recovery and security readiness | 2027-03-31 | Requires T20; B7 |
| M12 | Scientific evaluation and archive freeze | 2027-04-14 | Requires T21–T23; B8 |
| M13 | Final release demonstration and handover | 2027-04-29 | Requires T24–T25; B9 |

## Protected Blocks (`B1`–`B9`) & Contingency Windows (`N1`–`N5`)
- **Protected Milestone Blocks:** `B1` (2026-11-10 to 2026-11-11), `B2` (2026-12-01 to 2026-12-02), `B3` (2026-12-08 to 2026-12-09), `B4` (2027-01-25 to 2027-01-27), `B5` (2027-03-01 to 2027-03-02), `B6` (2027-03-15 to 2027-03-16), `B7` (2027-03-29 to 2027-03-30), `B8` (2027-04-12 to 2027-04-13), `B9` (2027-04-26 to 2027-04-28).
- **Assumed / Contingency Windows:** `N1` (2026-11-26 to 2026-11-27), `N2` (2026-12-11 to 2026-12-18), `N3` (2026-12-19 to 2027-01-10), `N4` (2027-03-08 to 2027-03-12), `N5` (2027-04-30).

## Controlling Chain & Timeline Overview

```mermaid
gantt
    title Controlling Chain & Major Milestones (Oct 2026 - Apr 2027)
    dateFormat YYYY-MM-DD
    section Phase 1 & 2
    T1 & T4 Baseline          :2026-10-27, 14d
    M2 Feasibility Baseline     :milestone, 2026-11-12, 0d
    T6 Canonical Snapshots      :2026-11-13, 18d
    M4 Vertical Slice           :milestone, 2026-12-03, 0d
    M5 Week 14 Handoff          :milestone, 2026-12-10, 0d
    section Winter Break & Phase 3
    Winter Break (N3)           :2026-12-19, 23d
    M6 Semester Restart         :milestone, 2027-01-11, 0d
    T11 Retrieval & T14 Checks  :2027-01-11, 12d
    M7 Bounded Components       :milestone, 2027-01-28, 0d
    section Phase 4 & 5
    T16 Leakage & Restore       :2027-02-01, 12d
    T18 Decision Gate Policy    :2027-02-15, 12d
    M9 Gate Readiness           :milestone, 2027-03-03, 0d
    T19 Handoffs & Feedback     :2027-03-01, 12d
    M10 Feedback Readiness      :milestone, 2027-03-17, 0d
    T20 Recovery & Security     :2027-03-15, 12d
    M11 Security Readiness      :milestone, 2027-03-31, 0d
    T21-T23 Eval & Freeze       :2027-03-29, 12d
    M12 Archive Freeze          :milestone, 2027-04-14, 0d
    T24-T25 Release & Demo      :2027-04-12, 12d
    M13 Final Handover          :milestone, 2027-04-29, 0d
```

> **[CHART PLACEHOLDER: Embed full Gantt chart or task schedule chart from your presentation/planning materials if desired.]**

## Effort Matrix  

Entries are baseline person-hours. * identifies the one primary owner, who carries 60% of that task. The 20% contributor reviews interfaces/integration; the two 10% contributors support tests and evidence. Zero means no planned contribution. Full names and ownership are repeated in each statement.

| **ID** | **Task statement** | **Kyle** | **Shashank** | **Jaxon** | **Arleen** | **Nyla** | **Base E** | **20% R** | **Budget** |
| :---: | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | Specify the C1 Knowledge Sources evidence, requirements, unit conventions, and team roster baseline (Owner: Kyle Russell). | 14.4* | 4.8 | 2.4 | 2.4 | 0 | 24 | 4.8 | 28.8 |
| T2 | Develop the C2 OPV Agent Orchestrator interfaces and G3 Configuration runtime environment (Owner: Shashank Sathiyanarayanan). | 0 | 14.4* | 4.8 | 2.4 | 2.4 | 24 | 4.8 | 28.8 |
| T3 | Validate C3 Generate and Validate generator availability and RDKit rejection behavior (Owner: Jaxon Polo). | 2.4 | 0 | 14.4* | 4.8 | 2.4 | 24 | 4.8 | 28.8 |
| T4 | Investigate C4 Chemprop Property Prediction target coverage and training evidence (Owner: Arleen Monteiro). | 2.4 | 2.4 | 0 | 14.4* | 4.8 | 24 | 4.8 | 28.8 |
| T5 | Design the C5 Outputs and Feedback dashboard, handoff, and feedback contracts (Owner: Nyla Spencer). | 4.8 | 2.4 | 2.4 | 0 | 14.4* | 24 | 4.8 | 28.8 |
| T6 | Develop C1 Knowledge Sources canonical ingestion, grouped splits, and immutable snapshots (Owner: Kyle Russell). | 18* | 0 | 6 | 3 | 3 | 30 | 6 | 36 |
| T7 | Develop the C2 OPV Agent Orchestrator vertical workflow with pinned G3 Configuration (Owner: Shashank Sathiyanarayanan). | 3 | 18* | 0 | 6 | 3 | 30 | 6 | 36 |
| T8 | Develop the C3 Generate and Validate constrained generator wrapper and candidate lineage (Owner: Jaxon Polo). | 3 | 3 | 18* | 0 | 6 | 30 | 6 | 36 |
| T9 | Develop C4 Chemprop Property Prediction training and inference adapters with model manifests (Owner: Arleen Monteiro). | 6 | 3 | 3 | 18* | 0 | 30 | 6 | 36 |
| T10 | Develop C5 Outputs and Feedback dashboard status, fixture views, and error handling (Owner: Nyla Spencer). | 0 | 6 | 3 | 3 | 18* | 30 | 6 | 36 |
| T11 | Develop C1 Knowledge Sources approved-passage retrieval and snapshot index verification (Owner: Kyle Russell). | 21.6* | 3.6 | 0 | 7.2 | 3.6 | 36 | 7.2 | 43.2 |
| T12 | Develop C2 OPV Agent Orchestrator durable checkpoints, worker leases, and operation receipts (Owner: Shashank Sathiyanarayanan). | 3.6 | 21.6* | 3.6 | 0 | 7.2 | 36 | 7.2 | 43.2 |
| T13 | Develop C3 Generate and Validate novelty, diversity, and iteration constraint handling (Owner: Jaxon Polo). | 7.2 | 3.6 | 21.6* | 3.6 | 0 | 36 | 7.2 | 43.2 |
| T14 | Develop C4 Chemprop Property Prediction calibrated uncertainty, domain flags, and AVT and LUE checks (Owner: Arleen Monteiro). | 0 | 7.2 | 3.6 | 21.6* | 3.6 | 36 | 7.2 | 43.2 |
| T15 | Develop C5 Outputs and Feedback deterministic shortlist ranking and evidence views (Owner: Nyla Spencer). | 3.6 | 0 | 7.2 | 3.6 | 21.6* | 36 | 7.2 | 43.2 |
| T16 | Test C1 Knowledge Sources leakage controls, scaffold evaluation, and snapshot restoration (Owner: Kyle Russell). | 21.6* | 3.6 | 3.6 | 0 | 7.2 | 36 | 7.2 | 43.2 |
| T17 | Test C3 Generate and Validate malformed chemistry, generator outages, and runtime compatibility (Owner: Jaxon Polo). | 0 | 7.2 | 21.6* | 3.6 | 3.6 | 36 | 7.2 | 43.2 |
| T18 | Develop the Transparent OPV Decision Gate outcomes and versioned scientific policy (Owner: Arleen Monteiro). | 3.6 | 0 | 7.2 | 21.6* | 3.6 | 36 | 7.2 | 43.2 |
| T19 | Develop C5 Outputs and Feedback handoffs, feedback publication, and G2 Notifications (Owner: Nyla Spencer). | 3.6 | 3.6 | 0 | 7.2 | 21.6* | 36 | 7.2 | 43.2 |
| T20 | Test C2 OPV Agent Orchestrator recovery with G1 Authentication and authorization and G4 Logging and audit (Owner: Shashank Sathiyanarayanan). | 7.2 | 21.6* | 3.6 | 3.6 | 0 | 36 | 7.2 | 43.2 |
| T21 | Document C1 Knowledge Sources reproducible exports, feedback snapshots, and evidence archive (Owner: Kyle Russell). | 14.4* | 4.8 | 2.4 | 2.4 | 0 | 24 | 4.8 | 28.8 |
| T22 | Validate C3 Generate and Validate bounded performance and reproducible candidate evaluation (Owner: Jaxon Polo). | 2.4 | 0 | 14.4* | 4.8 | 2.4 | 24 | 4.8 | 28.8 |
| T23 | Validate C4 Chemprop Property Prediction and the Transparent OPV Decision Gate on held-out evidence (Owner: Arleen Monteiro). | 2.4 | 2.4 | 0 | 14.4* | 4.8 | 24 | 4.8 | 28.8 |
| T24 | Document C5 Outputs and Feedback evaluation results, user guide, and final demonstration (Owner: Nyla Spencer). | 4.8 | 2.4 | 2.4 | 0 | 14.4* | 24 | 4.8 | 28.8 |
| T25 | Validate the C2 OPV Agent Orchestrator integrated release and G1 to G4 deployment services (Owner: Shashank Sathiyanarayanan). | 0 | 14.4* | 4.8 | 2.4 | 2.4 | 24 | 4.8 | 28.8 |
| All | Column totals (person-hours) | 150 | 150 | 150 | 150 | 150 | 750 | 150 | 900 |

Each column totals 150 base hours + 30 reserve hours = 180 budgeted hours. Row reserves are distributed in the same proportions as base effort. The budget total is 900 person-hours.

The planned columns are equal. Review actual and remaining work weekly. If forecast loads differ by more than 10%, redistribute support and evidence work first; change primary ownership only through a documented rebaseline that updates every artifact. The assumed ceiling is 24 hours per member per week, including reserves. Protected blocks add elapsed margin, not additional labor.

### Three point estimation basis
These are proposed planning allowances, not owner-supplied estimates. Owners review them at M1. E = (O + 4M + P) / 6. Tasks are sized to a common allowance within each phase; revise the figures when owner estimates or actual effort justify it.

| **Phase and tasks** | **O hours per task** | **M hours per task** | **P hours per task** | **Expected E** | **20% reserve** | **Budget** |
| :---: | --- | --- | --- | --- | --- | --- |
| 1 Baseline and feasibility T1, T2, T3, T4, T5 | 14.4 | 24 | 33.6 | 24 | 4.8 | 28.8 |
| 2 First vertical slice T6, T7, T8, T9, T10 | 18 | 30 | 42 | 30 | 6 | 36 |
| 3 Persistent component implementation T11, T12, T13, T14, T15 | 21.6 | 36 | 50.4 | 36 | 7.2 | 43.2 |
| 4 Scientific and integration verification T16, T17, T18, T19, T20 | 21.6 | 36 | 50.4 | 36 | 7.2 | 43.2 |
| 5 Evaluation and release T21, T22, T23, T24, T25 | 14.4 | 24 | 33.6 | 24 | 4.8 | 28.8 |

## Risk Register

| **Risk ID** | **Category** | **Likelihood / Impact** | **Owner**                 | **Risk Description**                                              | **Timeline Links**      |
| ----------- | ------------ | ----------------------- | ------------------------- | ----------------------------------------------------------------- | ----------------------- |
| **R1**      | Technical    | High / High             | Jaxon Polo                | Generator artifact/license/runtime unavailability                 | T3, B1, M2, T8, T17     |
| **R2**      | Technical    | High / High             | Arleen Monteiro           | Missing AVT/PCE labels, spectra, or calibrated uncertainty        | T4, T14, T18, B5, M9    |
| **R3**      | Technical    | Medium / High           | Kyle Russell              | Pair overlap or data leakage across splits                        | T6, T16, T23, B8, M12   |
| **R4**      | Team         | High / High             | Kyle Russell              | Repository stories/roster mismatch vs. D0–D2                      | T1, B1, M1, M2          |
| **R5**      | Team         | Medium / High           | Shashank Sathiyanarayanan | Coursework/co-op/exam capacity loss                               | N1–N5, B9, M6, M13      |
| **R6**      | External     | Medium / High           | Nyla Spencer              | Delayed lab/DFT review response                                   | T19, B6, M10, T24, M13  |
| **R7**      | Technical    | Medium / High           | Shashank Sathiyanarayanan | Dependency drift or contract break                                | T2, T7, B2, M4, T25, B9 |
| **R8**      | Technical    | Medium / High           | Shashank Sathiyanarayanan | Crash, stale worker, or replay corruption/access issue            | T12, T16, T20, B7, M11  |
| **R9**      | External     | Medium / High           | Kyle Russell              | Dataset access, permissions, or API quota limits                  | T1, T6, T21, B1, B8     |
| **R10**     | External     | Medium / High           | Shashank Sathiyanarayanan | Unknown official course deadlines differing from internal targets | M1, M2, M5, B3, M6, B9  |