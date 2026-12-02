# Test Plan

Team OMID | Version 0.9.0 | 2026-10-31 | Planning status: Not Run

Team members: Kyle Russell, Shashank Sathiyanarayanan, Jaxon Polo, Arleen Monteiro, Nyla Spencer.

QA/test lead and plan owner: Nyla Spencer. Component owners review and sign their assigned cases before execution; assignments below are responsibilities, not claims that those members already authored or approved the text.

## 1 What is being tested this cycle

| **Priority and IDs** | **Components and owner** | **Cycle disposition** |
| --- | --- | --- |
| Major Must: REQ-01, NFR-02 | C1 Knowledge Sources - Kyle Russell | Evidence, provenance, canonical pair grouping and leakage audit. |
| Major Must: REQ-02, REQ-10, NFR-04 | C2 OPV Agent Orchestrator; G1/G3/G4 - Shashank Sathiyanarayanan | Creation, immutable config, status, owner/role isolation and fail-closed behavior. |
| Major Must: REQ-03 | C3 Generate and Validate - Jaxon Polo | Structural/role rejection, lineage, duplicate and generator error paths. |
| Major Must: REQ-04/05, NFR-07 | C4 Chemprop Property Prediction and Transparent OPV Decision Gate - Arleen Monteiro | Prediction contract, four outcomes, units, missing evidence; conditional real-model accuracy. |
| Major Must: REQ-07 | C5 Outputs and Feedback - Nyla Spencer | Deterministic Pareto ranking, deduplication and honest empty results. |
| Non-major Should: REQ-06/08/09/12; NFR-01/03/05/09/10 | C2/C5/G1/G3/G4 and C1 export; owner register in Testing/test_cases.json | One scoped check each; included for this cycle, no completion assumed. |
Out of scope: Could REQ-11 (G2 in-app notices), NFR-06 (full tool/API substitution campaign), NFR-08 (clean-host deployment bundle) are deferred. Basic API-shape checks needed by Must cases remain in scope. Won't: farm telemetry/PAR sensors, field diagnostics, grid control/certification, autonomous DFT/synthesis, active-model retraining, external email/chat, distributed writers and unapproved redistribution.

CON-01 to CON-06 receive advisor/rights/boundary evidence review at release, not hardware compliance certification. Physical toxicity/leaching, grid conformance and real synthesis are not software-test claims. Do not retest RDKit, SQLite, browser TLS, PyTorch or Chemprop internals; test our adapters, configuration and observable failures. Missing AVT labels, generator compatibility, unsigned scientific limits and unresolved Week 4 scope can block validation.

Baseline: Requirements_Document.md v0.9.0; Technical_Specification.md v0.9.1; Planning/Plan.md October 26 baseline; D2 edge cases. No requirement is renumbered. Base TC IDs stay intact; -B/-C and REQ-04-D are added and mapped in the Week 9 matrix.

## 2 Verification and validation strategy

Verification is owned by the component leads: compare outputs, schemas, bounds, permissions and transactions to the frozen specification using deterministic fixtures before real models. Unit checks run first because invalid chemistry, leaking splits and fabricated trust can invalidate every later result. Contract/integration checks then exercise component boundaries, persistence and dependency outages; system checks follow against one staged worker and the real dashboard. Each case starts from an isolated reset and records input hashes, expected/actual output, status and defects.

Validation uses representative researchers/reviewers and Mohsen Rezayat: can users understand a candidate rationale, find a handoff, and make a defensible molecular-screening decision? TC-NFR-09 and TC-REQ-04-D provide direct observed validation; the advisor reviews the usefulness and interpretation of every in-scope requirement against `US01-08` using the verification evidence. Record an explicit accept/reject and rationale for each requirement. This does not validate the conflicting farm-telemetry stories. Unknown accuracy limits, stakeholder approval or real spectra keep the affected validation Blocked even if fixture-based verification passes.

| **Pyramid layer** | **Approximate count** | **Coverage focus** |
| --- | --- | --- |
| Unit | 15 | Numeric/role/gate/ranking/split bounds. |
| Integration | 17 | Adapter contracts, DB/receipt/lease/auth failures. |
| System | 6 | State, privacy, export and latency paths. |
| Acceptance | 2 | Five-reviewer usability and held-out model review. |

Counts are 40 distinct case IDs, not individual looped trials. ML variables: target, split seed, model/version, domain, transmission grid/weights/thickness, uncertainty and hardware. Holdout labels stay frozen and outside training; seeds 0/1/2 repeat the same evaluation protocol. No real sensor or physical panel is connected in this cycle.

## 3 Measurable success criteria

| **Metric** | **Target threshold** | **Measurement** | **Week 9 ID** |
| --- | --- | --- | --- |
| Retrieval/config | 1-50 passages; query1-2000; valid limits1-100 pairs/1-10 iterations; 0 invalid queued runs. | Boundary fixtures and DB/queue diffs. | REQ-01/02 |
| Chemistry/schema | 0 invalid/role-invalid inputs to C4; exactly1 ordered result/input; 6 value keys; 0 batches on total outage. | C4 spy, schema/cardinality and batch counts. | REQ-03/04 |
| Gate/ranking/status | 0 unsafe Accepts; exact 4-outcome oracle; D,A,C,B ranks; 0 GET domain mutations; premature shortlist409. | Decision/rank fixture comparison and record hashes. | REQ-05/07/10 |
| Scientific accuracy | LUE absolute oracle error<=1e-9; zero unsafe numeric acceptance. Real target MAE/RMSE/R2 and uncertainty coverage satisfy signed limits; missing limits => Blocked. | Holdout >=30 labeled pairs/target, seeds0/1/2; report mean, SD, n and domain slice; no invented MAE target. | NFR-07; REQ-04 |
| Integrity/security | 0 pair overlap; 100% denied unauthorized role/owner requests; 0 secret canaries; 100% mandatory audit linkage. | Split intersections, role matrix, artifact/log scan, transaction rollback. | NFR-02/04/01 |
| Reliability | <=1 valid commit/replay/crash; receipt retention>=24h; lease60s, heartbeat20s. | Virtual-clock/fencing tests plus DB counts. | NFR-03 |
| Performance | Generation/prediction120s; run1800s; <=3 attempts, delays1/2s+jitter0..250ms; read p95<=2s. | Fake clock; real staging timer for 3x30 reads/endpoint at1 active run/100 items. | NFR-05/10; REQ-06 |
| Usability/feedback | >=4/5 users complete three tasks<=120s; 100% allowed handoff states; <=100 measurements; 0 invalid publication/forbidden export. | Timed trial and payload/access fixtures; no assistance counted as success. | NFR-09; REQ-08/09/12 |
| Constraint review | 6/6 CON dispositions have dated advisor/rights evidence before pilot; no hardware compliance claim from software alone. | Review budget, film, material, cipher, grid and rights records. | CON-01 to 06 |
## 4 Test Cases

[Test Cases can be found here.](test-cases.md)

## 5 Test environment


| **Environment** | **Hardware software and data** | **Network and control** |
| --- | --- | --- |
| Development | Candidate base: Ubuntu24.04.3 LTS/CPython3.12.14 (observed documentation-host values, not verified app compatibility). Isolated SQLite, F fixtures, fake model/identity adapters; seed0. | Local-only fault injection; snapshot/clear DB and private files per case. No real tokens or dataset uploads. |
| Staging | One worker, CPU reference host with recorded CPU/RAM (planning target >=4 cores/16GiB); optional GPU/driver recorded if used. Exact RDKit/Chemprop/Torch/LangGraph/LangChain/Chroma/Streamlit/browser builds and artifact hashes frozen before tests. | HTTPS; latency baseline0% injected loss and no added delay; separate dependency outage/120s timeout trials. Keep private artifacts off public network. |
| Pilot | Same frozen release, real approved data/policy and five representative reviewers on recorded device/browser builds. No panels, sensors or DFT execution. | Record real link conditions and browser viewport; no fault injection. Advisor observes usefulness and limitations. |
Reproducibility gate: Testing/environment-lock.template.json lists mandatory exact OS image digest, kernel/arch, CPU/RAM, Python/package-lock/browser version+binary hash, Git/model/data/policy hashes, identity config and GPU-or-CPU mode. These are UNFROZEN; runtime packages/browser are not installed or verified on the authoring host. Each owner must fill and approve the lock before execution; never use a floating latest version. No version is invented here.
## 6 Pass and fail criteria

### Test Cases

- **Case Pass:** every numbered action completes and every expected bound/output matches Part 3 and the evidence oracle. 
- **Fail:** an observed mismatch, unexpected exception, forbidden disclosure, unsafe Accept, extra commit or threshold miss. 
- **Blocked:** missing prerequisite, signed limit, compatible runtime or usable labels; missing evidence is never Pass. 
- **Not Run:** no execution attempted. A fixture oracle comparison uses absolute 1e-9 tolerance only for arithmetic; IDs, schema, outcome, ordering and counts require exact equality.

### Test Cycles

- All 31 major case IDs and all 9 selected Should IDs Pass
- All 19 in-scope requirements have advisor/user validation dispositions; 
- no Blocked/Not Run items; 
- zero open critical/high defects. 
	- Critical means data loss, unauthorized disclosure or unsafe Accept; 
	- High means any Must contract failure. 
	- A formally approved deferral creates a new dated baseline; it does not turn a failed case into Pass. 
	- Overall status now is Not Run, not release-ready.

## 7 Milestones and test activities

| **Week 8 milestone target** | **Test activity and layer** | **Owner** | **Evidence** |
| --- | --- | --- | --- |
| M1 Oct30 / M2 Nov12 2026 | Reconcile baseline; approve fixture limits, ownership and execution lock before units. M1 remains unconfirmed. | Nyla + advisor | Signed matrix; version/fixture hashes. |
| M3 Nov20 / M4 Dec03 | Units and early contract integration T1-T10, risk-first chemistry/leakage/auth checks. | Kyle/Jaxon/Arleen; Shashank integration | Unit reports; invalid corpus; boundary traces. |
| M5 Dec10 / M6 Jan11 2027 | Archive plan/actuals; restart with same hashes and availability review. | Nyla/Shashank | Frozen evidence bundle and restart record. |
| M7 Jan28 / M8 Feb12 / M9 Mar03 | Sprint units/integration T11-T18; persistence, recovery, split and gate checks before scientific review. | Component owners | Audit, transaction and gate-oracle results. |
| M10 Mar17 / M11 Mar31 | C5 integration then system tests before review; security/fault/latency rehearsal. | Nyla / Shashank | Lifecycle, fault and timing evidence. |
| M12 Apr14 / M13 Apr29 | Held-out accuracy, five-user acceptance and regression before final demo; protect Apr26-28. | Arleen/Nyla + advisor | Metrics/trials, acceptance signatures, defect log. |


### Peer reproducibility review
Nyla exchanges TC-REQ-02-B and TC-REQ-05-C with another team before M4; record observed execution questions and revisions. 
Team identity/review date are pending; no exchange is claimed complete. 

Appendix/source index: Test_Plan.md, Requirements_Document.md, Technical_Specification.md, Planning/Plan.md and Testing/README.md; Appendix.md links these for the Final Design Report. All milestone dates remain proposed team targets, not verified course deadlines.
