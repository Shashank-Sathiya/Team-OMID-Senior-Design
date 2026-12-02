# User Stories and Design Diagrams

## Test Plan and Conventions

### Requirements & Planning

- Project description and architecture context: [Project Description](02-Project-Description.md)
- List of User Stories: [User Stories](planning/stories.md)
- List of requirements including functional and non-functional: [Requirements](planning/requirements.md)
- List of build-versus-reuse decisions: [build-reuse](planning/build-reuse.md)
- Project Constraints: [constraints](planning/constraints.md)

### Specifications

- Full detail API contract: [api-contract](specs/api-contract.md)
- API Endpoint table: [api-endpoint](specs/api-endpoint.md)
- Technology stack: [tech-stack](specs/tech-stack.md)
- Other specifications: [tech-specs](specs/tech-specs.md)

### Test Artifacts

- Full test plan, including Acceptance Criteria: [Test Plan](testing/test-plan-and-criteria.md)
- Detailed test-case catalog: [List of Test Cases](testing/test-cases.md)
- Our team's definition of done: [Definition of Done](02-Project-Description.md#Definition%20of%20done)

### Diagram and Component Conventions

- D0: System architecture context, major components, and external boundaries.
- D1: End-to-end data and control flow, including revision loops.
- D2: Operational detail views (run lifecycle, gate outcomes, persistence dependencies).
- C1-C5: Core pipeline components for sources, orchestration, validation, prediction, and outputs.
- G1-G4: Cross-cutting services for auth/roles, notifications, config/manifests, and audit/logging.

## Test Traceability

### Requirement-to-Design-to-Test Traceability Matrix

This matrix is requirement-centric and maps each requirement ID to at least one design element and at least one verification case.

| Requirement ID | Design element(s) | Verification test case(s) |
| --- | --- | --- |
| REQ-01 | C1 Knowledge Sources | TC-REQ-01, TC-REQ-01-B, TC-REQ-01-C |
| REQ-02 | C2 OPV Agent Orchestrator, G3 Config and Manifests | TC-REQ-02, TC-REQ-02-B, TC-REQ-02-C |
| REQ-03 | C3 Generate and Validate | TC-REQ-03, TC-REQ-03-B, TC-REQ-03-C |
| REQ-04 | C4 Chemprop Predictor | TC-REQ-04, TC-REQ-04-B, TC-REQ-04-C, TC-REQ-04-D |
| REQ-05 | Transparent OPV Decision Gate, C2 | TC-REQ-05, TC-REQ-05-B, TC-REQ-05-C |
| REQ-06 | C2 Revision loop controls | TC-REQ-06 |
| REQ-07 | C5 Outputs and Feedback | TC-REQ-07, TC-REQ-07-B, TC-REQ-07-C |
| REQ-08 | C5 Handoff workflow, G1 roles | TC-REQ-08 |
| REQ-09 | C5 Feedback publishing, C1 snapshot ingestion | TC-REQ-09 |
| REQ-10 | C2 run state model and status APIs | TC-REQ-10, TC-REQ-10-B, TC-REQ-10-C |
| REQ-11 | G2 In-app notifications | Planned deferred coverage in a later cycle (REQ-11 deferred in current test plan scope) |
| REQ-12 | C5 export, C1 provenance references | TC-REQ-12 |
| NFR-01 | G4 audit and transaction controls | TC-NFR-01 |
| NFR-02 | C1 split management and leakage prevention | TC-NFR-02, TC-NFR-02-B, TC-NFR-02-C |
| NFR-03 | C2 retry/recovery and fencing | TC-NFR-03 |
| NFR-04 | G1 authentication/authorization boundaries | TC-NFR-04, TC-NFR-04-B, TC-NFR-04-C |
| NFR-05 | C2 execution bounds and retry budgets | TC-NFR-05 |
| NFR-06 | Configurable tool/API substitution interfaces | Planned deferred coverage in a later cycle (NFR-06 deferred in current test plan scope) |
| NFR-07 | C4 units, numeric validity, trust constraints | TC-NFR-07, TC-NFR-07-B, TC-NFR-07-C |
| NFR-08 | Deployment/packaging boundary | Planned deferred coverage in a later cycle (NFR-08 deferred in current test plan scope) |
| NFR-09 | C5 reviewer usability and feedback flow | TC-NFR-09 |
| NFR-10 | C2/C5 read-performance behavior | TC-NFR-10 |

### User Story Traceability Matrix

This matrix maps a single user story to its many associated requirements, components, test cases, and relevant diagrams. 

| **User Story** | **Story Goal**                            | **Mapped Requirements**                                              | **Design Components**               | **Design Diagrams**               | **Verification Test Cases**                                    |
| -------------- | ----------------------------------------- | -------------------------------------------------------------------- | ----------------------------------- | --------------------------------- | -------------------------------------------------------------- |
| **US01**   | Evidence retrieval with provenance        | `REQ-01`, `REQ-12`, `NFR-02`                                         | `C1` (Knowledge Sources)            | System Architecture, Data Flow    | `TC-REQ-01` (A–C), `TC-NFR-02` (A–C), `TC-REQ-12`              |
| **US02**   | Configured, bounded molecular search      | `REQ-02`, `REQ-10`, `NFR-05`, `NFR-10`                               | `C2` (Orchestrator), `G3` (Config)  | System Architecture, Figure D2-F1 | `TC-REQ-02` (A–C), `TC-NFR-05`, `TC-NFR-10`                    |
| **US03**   | Chemically & role-valid structures        | `REQ-03`                                                             | `C3` (Generate & Validate)          | System Architecture, Data Flow    | `TC-REQ-03` (A–C)                                              |
| **US04**   | Trustworthy property predictions          | `REQ-04`, `NFR-02`, `NFR-07`                                         | `C4` (Chemprop Predictor)           | System Architecture, Data Flow    | `TC-REQ-04` (A–D), `TC-NFR-07` (A–C)                           |
| **US05**   | Deterministic, explained gate disposition | `REQ-05`, `REQ-06`, `NFR-05`, `NFR-07`                               | Transparent OPV Decision Gate, `C2` | Figure D2-F1, Figure D2-F2        | `TC-REQ-05` (A–C), `TC-REQ-06`                                 |
| **US06**   | Deduplicated, Pareto-ranked finalists     | `REQ-07`, `REQ-12`, `NFR-09`, `NFR-10`                               | `C5` (Outputs & Feedback)           | System Architecture, Figure D2-F3 | `TC-REQ-07` (A–C), `TC-NFR-09`                                 |
| **US07**   | Human DFT/LAB handoffs & feedback         | `REQ-08`, `REQ-09`, `NFR-09`                                         | `C5` $\leftrightarrow$ `C1`         | Data Flow, Figure D2-F3           | `TC-REQ-08`, `TC-REQ-09`                                       |
| **US08**   | Access-controlled progress & recovery     | `REQ-10`, `REQ-11`, `NFR-01`, `NFR-03`, `NFR-04`, `NFR-06`, `NFR-08` | `C2`, `G1`–`G4`, Storage            | Figure D2-F1, Figure D2-F3        | `TC-REQ-10` (A–C), `TC-NFR-01`, `TC-NFR-03`, `TC-NFR-04` (A–C) |

## Diagrams

### Jump to a diagram

- [System Architecture Diagram (D0)](#System%20Architecture%20Diagram%20(D0))
- [Data Flow & Revision Loop Diagram (D1)](#Data%20Flow%20&%20Revision%20Loop%20Diagram%20(D1))
- [Run Lifecycle and Recoverable Failures (D2-F1)](#Run%20Lifecycle%20and%20Recoverable%20Failures%20(D2-F1))
- [Gate Decision Outcomes (D2-F2)](#Gate%20Decision%20Outcomes%20(D2-F2))
- [Persistence Dependencies (D2-F3)](#Persistence%20Dependencies%20(D2-F3))

### System Architecture Diagram (D0)

```mermaid
flowchart TD
    subgraph Sources["External Sources & Collaborators"]
        PUB["Public OPV Data, Spectra & Literature"]
        LAB["Human DFT & Lab Collaborators"]
    end

    subgraph Core["Phase 1 Molecular Discovery Pipeline"]
        C1["C1: Knowledge Sources<br/>(Snapshots, Splits, Chroma)"]
        C2["C2: OPV Agent Orchestrator<br/>(LangGraph / LangChain)"]
        C3["C3: Generate & Validate<br/>(MatGPT Adapter, RDKit, Lineage)"]
        C4["C4: Chemprop Predictor<br/>(AVT, LUE, PCE, HOMO/LUMO, Uncertainty)"]
        GATE["Transparent OPV Decision Gate<br/>(Accept / Revise / Escalate / Stop)"]
        C5["C5: Outputs & Feedback<br/>(Pareto Shortlist, Handoffs, Feedback)"]
    end

    subgraph Glue["Cross-Cutting Services & Storage"]
        G1["G1: Auth & Roles"]
        G2["G2: In-App Notifications"]
        G3["G3: Config & Manifests"]
        G4["G4: Audit & Logs"]
        STORE[("SQLite WAL +<br/>SHA-256 Artifact Store")]
    end

    PUB --> C1
    C1 --> C2
    C2 --> C3
    C3 --> C4
    C4 --> GATE
    GATE -->|Revise / Violations| C2
    GATE -->|Accept / Escalate| C5
    C5 <-->|Handoffs & Measurements| LAB
    C5 -->|New Snapshot| C1

    C1 --- STORE
    C2 --- STORE
    C4 --- STORE
    C5 --- STORE
    G1 -.-> Core
    G2 --- C5
    G3 -.-> Core
    G4 -.-> Core
```

### Data Flow & Revision Loop Diagram (D1)

```mermaid
flowchart TD
    S1["1. Knowledge Sources<br/>OPV2D, Spectra, Literature, Constraints"] -->|Formatted Knowledge & Constraints| S2["2. OPV Agent Orchestrator<br/>LangGraph State & ConstraintPacket"]
    S2 -->|Prompt / Constraint Packet| S3["3. Generate & Validate<br/>MatGPT Proposals + RDKit & Role Checks"]
    S3 -->|Invalid / Violations| S2
    S3 -->|Canonical Valid Pairs| S4["4. Chemprop Prediction<br/>Properties, Uncertainty, Domain Flag"]
    S4 --> S6{"6. Transparent OPV<br/>Decision Gate"}
    S6 -->|Revise + Violations| S2
    S6 -->|Stop| STOP["Candidate Path Stopped"]
    S6 -->|Escalate| ESC["Human / Specialist Review Queue"]
    S6 -->|Accept + Scores| S5["5. Outputs & Feedback<br/>Ranked Shortlist & Handoffs"]
    ESC --> S5
    S5 -->|Validated Measurements + Provenance| S1
```

### Run Lifecycle and Recoverable Failures (D2-F1) 

```mermaid
stateDiagram-v2
    [*] --> queued : POST /runs (config pinned & persisted)
    queued --> running : worker claims lease (60s TTL, 20s heartbeat)
    running --> running : retrieve -> generate -> predict -> gate (checkpointed)
    running --> retry_handler : transient error / timeout (<=3 attempts, 1s/2s + jitter)
    retry_handler --> running : same operation key / fenced resume
    running --> completed : shortlist persisted (may have 0 accepted pairs)
    running --> failed : fatal / infrastructure exhaustion
    running --> stopped : policy / revision limit / cancel
    retry_handler --> failed : retries/budgets exhausted
    completed --> [*]
    failed --> [*]
    stopped --> [*]
```

### Gate Decision Outcomes (D2-F2)

```mermaid
flowchart TD
    P["Successful Stored Prediction<br/>(Pinned Policy & Run Minima)"] --> T{"Trust & Evidence Check<br/>(in_domain, uncertainty, screen)"}
    T -->|Missing / Out-of-Domain /<br/>High Uncertainty / Missing Screen| ESC["Escalate<br/>(No Auto-Accept)"]
    T -->|Trust Checks Pass| C{"Constraint & Policy Check<br/>(AVT, PCE, LUE, SA Score, OPV Min)"}
    C -->|Policy Restriction / No Budget| STP["Stop<br/>(Candidate Path Ends)"]
    C -->|Numeric Violation & Budget Left| REV["Revise<br/>(Tighter Constraint Packet)"]
    C -->|All Checks Pass| ACC["Accept<br/>(Shortlist Eligible)"]
```

### Persistence Dependencies (D2-F3) 

```mermaid
flowchart LR
    RCS["Run & ConfigSnapshot<br/>(PK run_id, owner, pinned config)"]
    IC["Iteration & Checkpoint<br/>(FK run_id, revision, fencing_token)"]
    PBD["PredictionBatch & Decision<br/>(FK run_id, batch_id, candidate_id)"]
    SH["Shortlist & Handoff<br/>(FK run_id, pair_id, destination, state)"]
    FNS["Feedback & New Snapshot<br/>(FK handoff_id, source_id -> new snapshot_id)"]

    RCS -->|one run, many records| IC
    IC -->|one iteration, many results| PBD
    PBD -->|accepted or human escalation| SH
    SH -->|handoff receives feedback| FNS
```
