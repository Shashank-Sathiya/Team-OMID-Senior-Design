## API Contract

For a simple list of API Endpoints, see [api-endpoint](api-endpoint.md).

This contract connects the OPV Agent Orchestrator, Generate and Validate, Chemprop Property Prediction, Transparent-OPV Decision Gate, and Outputs and Feedback. It turns the JSON interfaces in D0 into methods a teammate can implement. Knowledge ingestion, DFT execution, and lab feedback submission are outside this section’s detailed scope.
### **Shared conventions**
All paths begin with /api/v1. Requests and responses use application/json over HTTPS. The run and shortlist endpoints are used by the application; prediction and decision endpoints are restricted to authorized workflow workers. Authentication and authorization use the selected platform’s existing mechanisms.

Every schema field below is required unless marked optional; “| null” means the key is present and may be null. Extra request fields are rejected. Numbers must be finite JSON numbers, integers have no fractional part, IDs are UUID strings, and timestamps are UTC ISO 8601 strings. Arrays preserve order unless a ranking order is specified.

POST requests require an Idempotency-Key header: a UUID string. For the same caller and endpoint, the same key and equivalent JSON body replay a committed response; a different body returns 409. Keys are retained for 24 hours. Uncommitted 503 failures may be retried with the same key.
### **Common error contract**
{"error":{"code":"VALIDATION_ERROR","message":"Invalid request",            "details":[{"field":"constraints.avt_min_fraction",                        "reason":"Must be between 0 and 1"}]},   "request_id":"f9876e21-e12b-42c2-a179-0864fe781ca0"}

Error = {error: {code: string, message: string, details: {field: string, reason: string}[]}, request_id: UUID}. details is [] when no field applies. The HTTP status is authoritative; callers may branch on code.

| **Status and code**                                | **When returned**                                                                            |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| 400 MALFORMED_JSON                                 | The request body cannot be parsed as JSON.                                                   |
| 401 UNAUTHENTICATED / 403 FORBIDDEN                | Identity is missing or invalid / caller lacks access to this run or method.                  |
| 404 NOT_FOUND                                      | A syntactically valid run or batch ID does not exist.                                        |
| 409 CONFLICT                                       | Idempotency mismatch, a closed run, or a workflow stage mismatch.                            |
| 413 PAYLOAD_TOO_LARGE / 415 UNSUPPORTED_MEDIA_TYPE | Body exceeds 1 MiB / request Content-Type is not application/json.                           |
| 422 VALIDATION_ERROR                               | Missing or unknown fields, invalid types or ranges, or invalid referenced versions.          |
| 503 DEPENDENCY_UNAVAILABLE                         | Required model, evidence store, or checkpoint store is unavailable; retry with the same key. |
| 500 INTERNAL_ERROR                                 | Unexpected server failure; report request_id. No internal stack trace is exposed.            |
### **Run creation and status**
#### **POST /runs**
Creates an immutable configuration snapshot and queues the orchestrator. This is asynchronous: acceptance means the run is recorded, not that predictions have finished. D0 connection: Knowledge Sources → OPV Agent Orchestrator → Generate and Validate.

| **Input field**       | **Type and validation**                                                                                                                                      |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| knowledge_snapshot_id | Required UUID; identifies an existing immutable evidence snapshot.                                                                                           |
| model_version         | Required string, 1–64 characters; registered compatible prediction model.                                                                                    |
| policy_version        | Required string, 1–64 characters; registered decision and ranking policy. Includes agrivoltaic restrictions and uncertainty limits.                          |
| constraints           | Required object: exactly avt_min_fraction, pce_min_percent, lue_min_percent. All are required numbers; ranges are [0,1], [0,100], and [0,100], respectively. |
| candidate_limit       | Optional integer, 1–100; default 20. Maximum distinct donor–acceptor pairs per iteration.                                                                    |
| max_iterations        | Optional integer, 1–10; default 3. Caps revision attempts.                                                                                                   |
| seed                  | Optional integer, 0–2147483647; default 0. Recorded for reproducibility; does not guarantee determinism of external tools.                                   |
Success: 202 Accepted with Location: /api/v1/runs/{run_id} and body {run_id: UUID, status: "queued", created_at: timestamp}. Defaults are resolved before storing the configuration. Each constraint is a minimum; larger AVT and LUE remain ranking objectives. Invalid or unavailable snapshot/model/policy identifiers return 422; temporary dependency failure returns 503.
#### **GET /runs/{run_id}**
Input: run_id is a required UUID path parameter. No query parameters. Success: 200 OK with the Run shape below. Unknown run: 404; malformed UUID: 422. Access errors follow the common contract.

Run = {    run_id: UUID,    status: "queued" | "running" | "completed" | "failed" | "stopped",    created_at: timestamp, updated_at: timestamp,    iteration: integer,                 // 0..max_iterations    config: {      knowledge_snapshot_id: UUID,      model_version: string, policy_version: string,      constraints: {avt_min_fraction: number,        pce_min_percent: number, lue_min_percent: number},      candidate_limit: integer, max_iterations: integer, seed: integer    },    prediction_batch_id: UUID | null,   // latest persisted batch    failure: {code: string, message: string} | null  }

iteration is 0 while queued and starts at 1 when generation begins. completed means the final shortlist is persisted; failed means the run cannot continue because of a processing or storage failure. stopped means the workflow ended under its stop policy or iteration limit. failure is non-null only for failed runs. GET never advances the workflow.
### **Property prediction**
#### **POST /runs/{run_id}/predictions**
Worker interface for validated candidate pairs from Generate and Validate to Chemprop Property Prediction. run_id is a required UUID path parameter. The body is {iteration: integer, candidates: Candidate[]}; iteration must equal the active run iteration (1..max_iterations), and candidates contains 1..candidate_limit items.

| **Candidate input** | **Required type and validation** |
| --- | --- |
| candidate_id | String, 1–64 characters matching [A-Za-z0-9_-]+; unique within the run. |
| donor_smiles | String, 1–4096 characters; a valid donor molecular structure. |
| acceptor_smiles | String, 1–4096 characters; a valid acceptor molecular structure. |
RDKit validates and canonicalizes both structures before prediction. Invalid SMILES, duplicate candidate IDs, or duplicate canonical donor–acceptor pairs within the request return 422 for the whole request; none are persisted. Donor and acceptor roles are ordered, so reversing them is a different pair. Reusing a candidate ID for a different structure or submitting after the stage is closed returns 409.

Success: 200 OK, {run_id: UUID, prediction_batch_id: UUID, iteration: integer, model_version: string, predictions: Prediction[]}. The response contains exactly one Prediction per input candidate in input order. The batch is saved before returning; the model version is taken from the run configuration.

Prediction = {    candidate_id: string,    donor_smiles: string, acceptor_smiles: string, // canonical    status: "ok" | "failed",    values: Values | null,    uncertainty: Uncertainty | null,    in_domain: boolean | null,    error: {code: "PREDICTION_FAILED", message: string} | null  }

| **Values field** | **Type, range, and unit** |
| --- | --- |
| opv_likeness | Number, [0,1]; predicted probability of OPV suitability. |
| donor_homo_eV | Number; donor HOMO energy in electronvolts relative to vacuum. |
| acceptor_lumo_eV | Number; acceptor LUMO energy in electronvolts relative to vacuum. |
| pce_percent | Number, [0,100]; PCE percentage points. 8.0 means 8%. |
| avt_fraction | Number, [0,1]; AVT fraction. 0.70 means 70%. |
| lue_percent | Number, [0,100]; defined as avt_fraction × pce_percent, in percentage points. |
Values contains exactly the six fields above. Uncertainty contains the same six keys, each number ≥ 0 or null: one standard deviation in the corresponding field’s unit. null means unavailable, never zero certainty. LUE uncertainty must propagate the model’s joint uncertainty; if unavailable, it is null. The AVT integration convention and spectral conditions are recorded by model_version.

For status ok, values, uncertainty, and in_domain are non-null and error is null. A per-candidate model failure returns status failed, null values/uncertainty/in_domain, and a non-null error; other candidates may succeed. Out-of-range or nonfinite model outputs count as candidate failures. Total model outage returns HTTP 503 and commits no batch. Failed candidates cannot enter the decision gate.
### **Decisions and ranked results**
#### **POST /runs/{run_id}/decisions**
Worker interface from Chemprop Property Prediction to the Transparent-OPV Decision Gate. Inputs: required run_id UUID path parameter and body {prediction_batch_id: UUID}. The batch must belong to this run and its active iteration. Unknown batch: 404; a batch from another run or an already closed stage: 409. No client-supplied property values or thresholds are accepted.

The gate reads the stored successful predictions, immutable run constraints, and policy_version. Success: 200 OK with {run_id: UUID, prediction_batch_id: UUID, policy_version: string, decisions: Decision[]}. Decisions preserve batch order and omit failed predictions; if all predictions failed, decisions is [] and the orchestrator records the iteration failure.

Decision = {candidate_id: string,    outcome: "Accept" | "Revise" | "Escalate" | "Stop",    rationale: string,                       // 1..2000 characters    risk_flags: RiskFlag[], violations: Violation[] }  RiskFlag = "OUT_OF_DOMAIN" | "HIGH_UNCERTAINTY" |             "UNCERTAINTY_UNAVAILABLE" | "CONSTRAINT_VIOLATION"  Violation = {field: "avt_fraction" | "pce_percent" | "lue_percent",    actual: number, minimum: number, unit: "fraction" | "percentage_points"  }

Accept means the candidate passes the configured gate and is eligible for the shortlist. Revise supplies violations to the orchestrator for a tighter constraint packet; violation units match the field. Escalate requests specialist or manual review and is excluded from automatic acceptance. Stop ends this candidate’s path; it does not automatically stop other candidates.

Risk flags are unique and may be []. Missing required uncertainty or an out-of-domain result cannot yield Accept; the policy escalates or stops it. violations is [] when no numeric minimum is violated. Other policy restrictions are explained by rationale. The orchestrator alone decides whether to revise, finish, or stop the run and records these transitions in its checkpoints.
#### **GET /runs/{run_id}/shortlist**
Application interface from the Decision Gate through Outputs and Feedback. Input: required run_id UUID; optional limit integer, 1–100, default 10. Success: 200 OK with the shape below. Only completed runs have a final shortlist; other states return 409 with code RESULTS_NOT_READY. A completed run with no accepted candidates returns items: [].

Shortlist = {    run_id: UUID, generated_at: timestamp,    model_version: string, policy_version: string, items: ShortlistItem[] }  ShortlistItem = {    rank: integer, candidate_id: string,      // rank 1..limit    donor_smiles: string, acceptor_smiles: string,    values: Values, uncertainty: Uncertainty,    in_domain: boolean, rationale: string,    risk_flags: RiskFlag[], prediction_batch_id: UUID }

items contains at most limit accepted candidates in ascending rank, starting at 1. Duplicate canonical pairs across iterations appear once. Ranking, tie resolution, and which accepted iteration represents a repeated pair are fixed by policy_version. A shortlist proposes finalists for DFT and lab review; it does not claim experimental validation.
### **Example and versioning**
#### **Example request and response**
Create a run using an existing knowledge snapshot and registered model and policy versions. The IDs and version names below are illustrative; the numeric thresholds are example user inputs, not project-wide scientific targets.

POST /api/v1/runs HTTP/1.1  Content-Type: application/json  Idempotency-Key: 14638b0e-b2d7-4c94-9c70-3e9a1f0123a4   {    "knowledge_snapshot_id": "7f48d012-2c91-45e1-9804-c2f674be2390",    "model_version": "chemprop-opv-1.0.0",    "policy_version": "transparent-opv-1.0.0",    "constraints": {      "avt_min_fraction": 0.70,      "pce_min_percent": 8.0,      "lue_min_percent": 5.6    },    "candidate_limit": 20,    "max_iterations": 3,    "seed": 42  }   HTTP/1.1 202 Accepted  Content-Type: application/json  Location: /api/v1/runs/379a2d6c-4b85-4ff0-94f1-e2a1c50988ae   {    "run_id": "379a2d6c-4b85-4ff0-94f1-e2a1c50988ae",    "status": "queued",    "created_at": "2026-10-07T12:00:00Z"  }

The caller polls GET /api/v1/runs/{run_id}. When status is completed, it requests GET /api/v1/runs/{run_id}/shortlist?limit=10. A 202 response must never be displayed as a finished prediction.
#### **Versioning rule**
Endpoint paths, payload schemas, units, and error semantics are versioned by /api/v1; removing or renaming a field, adding a required request field, changing a type or unit, adding an enum outcome, or changing status/error behavior is a breaking change requiring /api/v2, while model_version and policy_version separately pin prediction and decision behavior for each run.

