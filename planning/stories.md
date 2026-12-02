# User Stories

| ID       | Name                       | Description                                                                                                                 |
| -------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| US01 | Evidence Retrieval         | Retrieve approved passages from a pinned snapshot with source provenance.                                                   |
| US02 | Configured Search          | Submit a bounded molecular search run with pinned snapshot, model, policy, and constraints.                                 |
| US03 | Valid Structures           | Ensure only RDKit- and role-valid donor–acceptor pairs reach property prediction, preserving lineage and rejection reasons. |
| US04 | Trustworthy Predictions    | Obtain structured property estimates, uncertainty, and domain status without silent invalid acceptance.                     |
| US05 | Explained Disposition      | Receive deterministic `Accept`, `Revise`, `Escalate`, or `Stop` decisions with rationales, risk flags, and violations.      |
| US06 | Ranked Finalists           | Inspect a deduplicated, Pareto-ranked shortlist of accepted pairs.                                                          |
| US07 | Handoff and Feedback       | Hand off finalists for human DFT/LAB review and ingest validated measurements into a new snapshot.                          |
| US08 | Access-Controlled Progress | Track run status, auditability, and notifications under proper identity, ownership, and role boundaries.                    |
