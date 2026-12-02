# API endpoint table

For a detailed breakdown on the API, see the [api-contract](api-contract.md).

All paths below have prefix /api/v1 and use HTTPS/application-json (wire Content-Type application/json). POST requires a UUID Idempotency-Key; same caller/endpoint/key/body replays a committed response for 24 hours, changed body is 409. Authentication/ownership applies to every protected operation.

| **Method and path**                  | **Request and successful response**                                             | **Specific error behavior**                            |
| ------------------------------------ | ------------------------------------------------------------------------------- | ------------------------------------------------------ |
| POST /runs                           | RunRequest -> 202 {run_id,status:queued,created_at}; Location header.           | 422 config/capability; 503 dependency.                 |
| GET /runs/{run_id}                   | UUID -> 200 Run, including config/status/latest batch/failure.                  | 404 absent; 422 malformed UUID.                        |
| POST /runs/{run_id}/predictions      | Worker {iteration,candidates[]} -> 200 stored batch and Prediction[].           | 422 bad/duplicate chemistry; 409 stage/ID; 503 outage. |
| POST /runs/{run_id}/decisions        | Worker {prediction_batch_id} -> 200 Decision[] and pinned versions.             | 404 batch; 409 run/stage; 503 policy.                  |
| GET /runs/{run_id}/shortlist         | limit 1-100, default 10 -> 200 Shortlist.                                       | 409 RESULTS_NOT_READY; completed empty is [].          |
| POST /runs/{run_id}/cancel           | Owner/admin {} -> 202 {run_id,status,cancel_requested:true}.                    | 409 RUN_CLOSED; first terminal commit wins.            |
| GET /session                         | Authenticated identity -> 200 {subject_id,roles[]}.                             | 401/403 access; 503 identity verifier.                 |
| POST /runs/{run_id}/handoffs         | {candidate_id,destination:DFT LAB,evidence_refs:UUID[]} -> 201 handoff.         | 404 pair; 403 reviewer; 409 state.                     |
| POST /handoffs/{id}/acknowledgements | Authorized reviewer {} -> 200 {handoff_id,state:acknowledged}.                  | 403 access; 404 absent; 409 invalid transition.        |
| POST /handoffs/{id}/feedback         | {source_id,measurements[],artifact_refs[]} -> 202 submitted feedback.           | 422 payload; 409 duplicate/state; 503 store.           |
| GET /handoffs/{id}                   | UUID -> 200 {handoff_id,run_id,candidate_id,destination,state,feedback_ids[]}.  | 403 owner access; 404 absent.                          |
| GET /feedback/{id}                   | UUID -> 200 {feedback_id,handoff_id,state,rejection_reason,snapshot_id}.        | 403 owner access; 404 absent.                          |
| GET /notifications                   | limit 1-100, default 20 -> 200 {items:[event_id,run_id,kind,state,created_at]}. | 401/403 access; 422 limit.                             |
| POST /notifications/{id}/read        | Owner {} -> 200 {event_id,state:read}.                                          | 403 wrong owner; 404 absent.                           |
| GET /runs/{id}/events                | limit 1-100 default 50, optional cursor <=256 chars -> ordered audit records.   | 422 cursor; 404 run; 403 owner access.                 |
Shared errors: 400 malformed JSON; 401 unauthenticated; 403 forbidden; 404 unknown record; 409 conflict; 413 body >1 MiB; 415 non-JSON media type; 422 field/type/range/version errors; 503 dependency unavailable; 500 unexpected internal failure without stack trace. Error={error:{code:string,message:string,details:[{field:string,reason:string}]},request_id:UUID}. details may be []; HTTP status is authoritative. No response invents a prediction after a dependency failure.
