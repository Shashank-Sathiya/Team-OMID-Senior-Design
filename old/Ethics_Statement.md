# Ethics Statement

**Team OMID · Transparent Organic Photovoltaics for Agricultural Energy Generation**

Kyle Russell · Shashank Sathiyanarayanan · Jaxon Polo · Arleen Monteiro · Nyla Spencer

Advisor Mohsen Rezayat · 2026-11-04 · Team review draft v0.1

## Privacy summary

This statement covers Phase 1 molecular discovery and human review. [D0–D2](Design_Diagrams/README.md) and [Technical Specification v0.9.1 §§3–5](Technical_Specification.md) define the flows. [Requirements v0.9.0](Requirements_Document.md) ties provenance to REQ-01/12, access to NFR-04 and research rights to CON-06. Phase 1 has no field sensors, farm uploads, grower accounts or external notification delivery. C1/C2 reviewers are Kyle/Shashank, C3 is Jaxon, C4 and Gate are Arleen, and C5 is Nyla. Component checks and documentation-lead designation await team confirmation.

Each row describes fields that travel together and share handling. DB means private SQLite/WAL on the single host, files means private checksum-addressed storage, and scoped means the owning user, assigned reviewer and worker as required for the operation. Admin access is limited to maintenance. C1 publication requires Kyle’s approval. Proposed retention codes are **P** for project closeout plus 30 days, **D** for 14 days, **H** for 24 hours, and **T** for transient request/lease lifetime. These are review proposals except the specified 24-hour receipt lifetime. Week 9 defines the stores and roles. Host encryption and purge controls await evidence.

| Data item and fields | Source | Purpose | Consent or authority | Storage | Access | Retention |
| --- | --- | --- | --- | --- | --- | --- |
| Snapshot, pair and split IDs; split label and seed; donor/acceptor IDs, roles, SMILES, InChIKey and provenance | Public OPV records or authorized C5 feedback → C1 → C2/C3/C4 | Traceable molecules and leakage-free training | Dataset terms or lab permission | DB, files | C1 curator, workers | P |
| Measurement ID, pair, property, value, unit, conditions and source_ref; spectrum ID, grid/values, weighting, thickness, conditions, curve/artifact ref and checksum | Approved papers, DFT or lab → C1/C4 | Fit and check properties with provenance | Source reuse terms; lab sign-off | DB, files | C1/C4, assigned reviewer | P |
| Passage ID, approved text, citation/source ref, snapshot, embeddings and checksum; retrieval query, limit and returned passages | Approved literature/patents → C1 index → C2 | Retrieve bounded evidence | Rights check per excerpt | Private index/DB; query in memory | C1/C2 worker | P index; T query |
| Run ID, owner, status, revision, timestamps, limits, seed, AVT/PCE/LUE minima, model/policy/snapshot IDs, iteration/phase, latest batch and failure code/message | Owner request → C2/G3 → UI/worker | Reproduce and track bounded runs | Pilot notice and opt-in | DB | Scoped | P |
| Config and manifests, targets, units, artifact hashes, training snapshot, spectral/calibration refs, runtime, limits, deadlines, approver ID and checksum | Maintainers → G3 → C2/C3/C4/Gate | Pin verified inputs and policy | Team approval; artifact rights | DB, files | Scoped worker, maintainers | P |
| Constraint packet; parent/iteration/pair IDs, candidate ID, original/canonical SMILES, role/lineage, validation code/severity/detail | C2 → C3 → C4 | Generate and reject unsafe inputs; preserve lineage | Pilot opt-in and source rights | DB, files | Scoped; C3/C4 worker | P |
| Prediction batch/run/iteration/candidate IDs, SMILES, status/errors, OPV likeness, HOMO/LUMO, PCE/AVT/LUE, six uncertainty values and domain flag | C4 → Gate/C5 | Estimate performance with uncertainty | Same authority as run inputs | DB | Scoped | P |
| Decision/batch/policy/candidate IDs, outcome, rationale, flags, actual/minimum/unit violations; shortlist rank, pair, timestamps and model/policy versions | Gate → C2/C5 → user | Explain revision, rejection and ranking | Pilot opt-in | DB; approved export | Scoped | P |
| Handoff ID, run/pair, destination, evidence refs, state and feedback IDs; feedback ID, source_id, measurement list, artifact refs, state, rejection reason and snapshot ID | C5 ↔ DFT/lab → C1 | Human review and versioned evidence | Submitter notice and written lab permission | DB, registered files | Assigned reviewer, C1 curator, scoped owner | P |
| Artifact ID, checksum, storage reference and run links; approved CSV/JSON and evidence exports | C1/C2/C4/C5 → storage or collaborator | Integrity, replay and authorized handoff | Source rights and recipient approval | Files/DB; recipient copy | Scoped; named recipient | P; recipient terms apply |
| Platform credential, opaque subject, roles, action and resource; owner/actor IDs and role binding | Identity provider → G1 → service | Authenticate and enforce access | Pilot notice; platform terms | Credential in memory; IDs and roles in DB | Verifier and role admin | T credential; P IDs |
| Request ID, error code/message/field/reason, cursor, idempotency UUID, caller/endpoint, body hash, response and expiration | Client/API → DB or client | Page records, explain errors and safely replay writes | Pilot notice | Receipt DB; other wire data in memory unless linked audit | Same caller or scoped worker | H receipts; T wire |
| Checkpoint ID, phase, revision, blob ref and checksum; lease worker ID, expiry and fencing token | C2 worker → DB/files | Restart and prevent stale commits | Service operation | DB, files | Worker, maintainer | P checkpoints; T leases |
| Event/request/run/actor IDs, action, result, phase, attempt, UTC time; diagnostic result and drop counter | G4 → DB or rotating files | Accountability and troubleshooting | Pilot notice | DB and bounded log files | Scoped audit read; ops diagnostics | P audit; D diagnostics |
| Event/run IDs, recipient subject, kind, state, attempts, next retry, last error and timestamps | C5 → G2 → caller | In-app notification and retry | Pilot notice if enabled | DB outbox | Recipient and delivery worker | P |
| Secret reference and runtime credential value | Host secret store → G3/service | Access authorized runtime dependencies | Service owner approval | Reference in config; value in secret store/memory | Assigned process and provisioner | Rotate/revoke at closeout or incident |

**Consent and closeout.** ACM §§1.6–1.7 guide the proposed pilot notice. Before account activation, tell participants which IDs and actions are logged, who can access them, and how to request access, correction or withdrawal. Record affirmative opt-in separately from run data. Tell collaborators which evidence will be retained or exported before receiving it, and require approval for unpublished lab material. On withdrawal, stop new collection, revoke access and remove eligible identifiers after reviewing audit and provenance obligations. At closeout, revoke service accounts, freeze writes and export only rights-cleared evidence. Use a scheduled purge for receipts and diagnostics, then remove expired DB/WAL, files, index and backup copies. Verify that revoked users cannot access the host and that expired records are absent from live and restore inventories. Route immutable snapshot dependencies through a documented restricted archive or retire the dependent snapshot; do not rewrite provenance silently. No fields were evidenced as removed from a deployed system. The design excludes local passwords, direct participant email, raw paths, and arbitrary URLs; keep contact details, credentials and lab prose out of scientific fields and diagnostic logs.

## Security summary

[Week 9 §3](Technical_Specification.md) and D2 G1/G3/G4 specify HTTPS JSON, platform identity verification, resource/role checks, 401 for missing credentials, 403 for wrong scope and 503 when verification is unavailable. Worker credentials cannot act as owners. G3 reads secrets by reference from deployment secret storage; the API, configuration snapshots and logs exclude secret values. Week 10 NFR-04 tests are **Not Run**. ACM §2.9 supports checking these controls in staging before admitting users.

| Self-audit question | Answer and required evidence |
| --- | --- |
| Can a default credential open the application? | G1 defines no persistent local passwords or seeded admin credentials. Before deployment, verify a fresh host denies anonymous access and enrollment only provisions named platform identities and a separate worker. |
| Do any routes bypass identity or ownership? | Protected routes require G1; check all 15 Week 9 routes, worker-only predictions/decisions, wrong-owner reads, expired tokens and verifier outage. Any infrastructure health route should be private and return no run data. |
| How are credentials issued and expired? | Platform verifier is specified. Provider/protocol and TTL are unresolved. Proposed pilot target is a platform-signed bearer token valid at most 15 minutes with issuer, audience, expiry and signature checks. Confirm worker credential lifetime and rotation against deployment configuration. |
| Is transport protected? | HTTPS is specified. Verify certificate enforcement, TLS negotiation and the absence of cleartext API listeners before a pilot. If wireless falls within scope, capture negotiated cipher evidence for CON-04; HTTPS alone does not establish AES-128 use. |
| How is abusive traffic bounded? | D1 caps JSON at 1 MiB and D2 bounds candidates, iterations and feedback. A per-subject throttle is unimplemented in the evidence. Proposed starting limits are 60 reads and 10 mutations per minute per subject, returning 429 with Retry-After; stage test against worker load before adoption. |
| Where do secrets live? | Deploy-only secret store and runtime memory. Check that startup fails closed with a missing secret, redact credentials and raw bodies from proxy logs, and rotate a staging credential to show the old one fails. |
| What happens after a disclosure? | Contain access, revoke/rotate affected credentials, preserve restricted evidence, notify the advisor and affected parties through the approved process, and check restores and logs before reopening. |

**History result, November 4, 2026.** A read-only pattern scan of the cloned remote and imported documentation history through merge `9433d5f` covered 17 reachable commits and 54 unique blobs, including extracted text from one PDF and XML from one DOCX. It checked private-key blocks, common provider token prefixes, JWTs, URL-embedded credentials, quoted secret assignments and credential filenames. It returned zero candidates and there was nothing to remediate within that scan. It did not inspect OCR-only content, unreachable objects, unpushed team branches or deployment infrastructure. Before release, rerun a dedicated scanner on the authoritative repository and deployment config and verify any finding without copying credential values.

**Risk and inclusion.** ACM §§1.2, 1.3 and 1.4 apply to how results are shown and used. A gate Accept means the recorded numerical and trust checks passed; it is a shortlist decision. Human DFT/lab review governs safety, suitability and any physical follow-up. Display prediction uncertainty, units and failure states in text alongside plots; ask reviewers from different disciplines to interpret the same borderline result. Keep the Week 3 wireless, IP and physical deployment constraints in place. The [constraints essay](constraints_essay.md) clarifies which claims Phase 1 evidence can support.

## Licensing summary

Versions below are D1 candidates or checked-in manifest ranges. The [Week 9 stack](Technical_Specification.md#4-technology-stack) has no installed dependency lock. Each unpinned item requires version, license-file and transitive-inventory checks before distribution. Notice means preserve upstream copyright, license and disclaimer; Apache-2.0 also requires applicable NOTICE and change notices. For creative assets, verify the exact distributed file and any embedding exception.

| Dependency, dataset or asset | Version or evidence | SPDX and type | Obligation or disposition |
| --- | --- | --- | --- |
| Python | Unpinned | PSF-2.0, permissive | Notice and modifications summary when distributing derivatives. |
| LangChain; LangGraph | 1.4.3; 1.2.14 candidates | MIT, permissive | Notice for each. |
| Chroma; pymoo; Streamlit | 1.5.9; 0.6.2; 1.65.0 candidates | Apache-2.0, permissive | Notice and modifications as applicable. |
| RDKit and bundled SA Score; NumPy; pandas | 2026.03.6 candidate; NumPy/pandas unpinned | BSD-3-Clause, permissive baseline | Notice and no endorsement. Verify exact SA script and score-data notices. |
| Chemprop; Pydantic; Plotly.py; Ollama; AiZynthFinder | 2.3.1; three unpinned; 4.4.1 optional | MIT, permissive baseline | Notice. Model weights/stocks require separate review. |
| SQLite | Unpinned | Public domain dedication, no SPDX license | Retain provenance and record the runtime version. |
| MatGPT/CycleChemist; ChemCrow | MatGPT revision unknown; ChemCrow 0.3.24 reference | D1 reports MIT; exact MatGPT revision unverified | Verify exact source and code/weight rights; ChemCrow pattern citation only. |
| OPV-DB / OPV2D | v1.1.0 proposed | CC-BY-4.0 per release; attribution | Credit authors/DOI, link license, label edits and review packaged third-party attributions. |
| Literature, patent extracts, external spectra and DFT/lab results | No approved corpus manifest | Per-source terms or restricted; unknown | Obtain written lab approval or source permission, restrict export and retain provenance. |
| Generator and prediction weights; hosted LLM and platform services | No approved provider or artifact lock | Unresolved | Gate import, deployment and redistribution on exact terms, approved inputs and provenance. |
| ReportLab; python-docx | >=4.0,<5.0; >=1.1,<2.0 | BSD-3-Clause; MIT, permissive | Builder-only; retain notices if bundling. |
| PyMuPDF | >=1.24 | AGPL-3.0-only or commercial, strong copyleft or paid terms | Existing PDF validation tool. This package does not bundle it. Hold redistribution and hosted integration pending rights review. |
| Week 10 fixture JSON and test templates | Repository snapshot | Team material; no project license file | Keep synthetic records labeled. Team verifies provenance before reuse outside coursework. |
| Noto Sans/Serif, Carlito, Liberation Mono | Embedded in D0–D2 PDF; versions unknown | OFL-1.1 upstream, font copyleft | Check exact editions and retain notices when distributing font programs. |
| DejaVu, Latin Modern Math, OpenSymbol | Embedded in D0–D2 PDF; versions unknown | Bitstream Vera plus public-domain changes; GUST Font License; OpenSymbol pending | Verify embedded versions, terms, notices and any subsetting conditions before redistribution. |
| Archived D0–D2 PDF and Assignment_8.docx | Repository originals; font releases unrecorded | Original document/asset rights unresolved; font terms below | Cite and link for review. Do not republish separately without rights check. |

**Project license and decision.** The audited tree has no project LICENSE and the essay records restrictions on integration firmware. No project-wide open-source grant or blanket compatibility determination is evidenced. Permissive candidates can proceed to version-specific notice review; CC BY data remains under its own attribution terms. PyMuPDF, restricted data/weights, unresolved transitive packages and original media remain release gates. The documentation PDF uses standard viewer Helvetica and does not bundle a font program.

## Attribution list

The same register is in [NOTICE.md](NOTICE.md). Source links identify upstream projects, with pending provenance called out for the team.

<!-- attribution:start -->
- **Runtime and methods.** [Python](https://www.python.org/), [LangChain](https://github.com/langchain-ai/langchain), [LangGraph](https://github.com/langchain-ai/langgraph), [Chroma](https://github.com/chroma-core/chroma), [RDKit/SA Score](https://github.com/rdkit/rdkit/tree/master/Contrib/SA_Score), [NumPy](https://github.com/numpy/numpy), [pandas](https://github.com/pandas-dev/pandas), [Chemprop](https://github.com/chemprop/chemprop), [pymoo](https://github.com/anyoptimization/pymoo), [Streamlit](https://github.com/streamlit/streamlit), [Plotly.py](https://github.com/plotly/plotly.py), [Pydantic](https://github.com/pydantic/pydantic), [Ollama](https://github.com/ollama/ollama), [AiZynthFinder](https://github.com/MolecularAI/aizynthfinder), [SQLite](https://www.sqlite.org/copyright.html). Credit Peter Ertl and Ansgar Schuffenhauer for the [SA Score method](https://doi.org/10.1186/1758-2946-1-8).
- **Design references and adaptations.** [ChemCrow](https://github.com/ur-whitelab/chemcrow-public) informs the tool-wrapper pattern. D1 names CycleChemist/MatGPT by Om Jadhav as the proposed generator; obtain the canonical repository revision and weights grant before import. The checked-in application code inventory is empty. Adapted snippets in builders or local work still require each author’s source and license confirmation.
- **Data.** Jiangjie Qiu and Xuan Yang, [OPV-DB v1.1.0](https://doi.org/10.5281/zenodo.22177960), is literature-mined device evidence. Credit CC BY 4.0 and the upstream third-party register, and identify filtered/normalized subsets. Literature/patent text, lab/DFT measurements and spectra need per-item source, collection method and reuse approval. Week 10 contract fixtures are synthetic.
- **Documentation tools and assets.** [ReportLab](https://pypi.org/project/reportlab/), [python-docx](https://github.com/python-openxml/python-docx) and [PyMuPDF](https://pymupdf.io/licensing) support prior builders/checks. The archived diagram PDF contains embedded [Noto](https://github.com/notofonts), [Carlito](https://github.com/googlefonts/carlito) and [Liberation](https://github.com/liberation-fonts/liberation-fonts) families (upstream SIL OFL-1.1 for current versions), [DejaVu](https://dejavu-fonts.github.io/License.html) (Bitstream Vera terms and public-domain changes), [Latin Modern Math](https://ctan.org/pkg/lm-math) (GUST Font License) and [OpenSymbol](https://wiki.documentfoundation.org/Development/Fonts) (LibreOffice project; exact embedded grant pending). Verify original versions, icon/figure authorship and permissions with the diagram owners. The tracked tree has no separate asset directory.
- **Professional standard.** Association for Computing Machinery, [ACM Code of Ethics and Professional Conduct](https://www.acm.org/code-of-ethics), §§1.2–1.7 and 2.9.
<!-- attribution:end -->

## AI-use disclosure

> “Generative AI tools may be used for drafting and code assistance but not for the design decisions or written analysis that are assessed in this course.”

"Generative AI tools may be used for drafting and code assistance but not for the design decisions or written analysis that are assessed in this course."

| **Tool** | **Used by** | **Task** | **Column** | **How verified** |
| --- | --- | --- | --- | --- |
| ChatGPT / Codex | Shashank Sathiyanarayanan | Requested this draft, source inventory, history scan and PDF preparation. | Generally OK for drafting and tooling | Source checks documented. Member and component review pending. |
| ChatGPT / Codex | Shashank Sathiyanarayanan | Draft includes suggested consent/retention settings, access checks and license dispositions. | Not a substitute for assessed analysis | Team supplies independent reasoning and dated evidence before signing. |
| Google Gemini | Kyle Russell | Assistance building canonicalization script for the database | Generally OK for code assistance | Code was validated to see if it runs correctly, and judged by a sample of the database that was done by hand. |
| Pending | Shashank Sathiyanarayanan | Other uses, including earlier deliverables, require individual confirmation | Pending | Member to reconcile prior use and verification. |
| Claude (Anthropic) | Jaxon Polo | Checked the team's assignments against requirements and rubric. Assisted with drafting of revised versions with formatting fixes/suggestions. | Generally OK for drafting and tooling | Compared the revision against the team’s original to confirm nothing relevant changed and checked requirements coverage against the assignment text. The team revised any wording that needed it. The test design, thresholds, and rationale are the team’s own. |
| Claude (Anthropic) | Jaxon Polo | Code assistance for Generate and Validate scripts: boilerplate for functions and debugging. | Generally OK for code assistance | Read and understood all generated code. Confirmed it works as intended by passing unit tests. |
| Pending | Arleen Monteiro | Member response pending | Pending | Awaiting member verification. |
| Pending | Nyla Spencer | Member response pending | Pending | Awaiting member verification. |
