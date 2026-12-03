# Design Notebook: Nyla Spencer

- **Project:** AI-Assisted Discovery and Synthesis of Transparent OPV Cells (OMID USA sponsored capstone)
- **Role:** Evaluation, Dashboard, and Feedback Lead (Component 5 Outputs and Feedback, G2 Notifications)
- **Team:** Kyle Russell, Shashank Sathiyanarayanan, Jaxon Polo, Arleen Monteiro, Nyla Spencer
- **Advisor:** Dr. Mohsen Rezayat
- **Term:** Fall 2026. Week numbers follow my weekly status slides: Week 4 is Oct 1–7. Dates for the other weeks are approximate.

---

## Week 3 (approx. Sep 24 – Sep 30) · Reconstructed · First Week of Work

- **Worked on:** Wrote User_Stories.md with the team (Assignment 4): a stakeholder map, 3–5 user stories (US-01 to US-05), a draft use case (UC-01), and numbered Given/When/Then acceptance criteria.
- **Decisions:** Picked which primary, secondary and hidden stakeholders to cover, chose the most complex story to expand into UC-01, and turned subjective terms into measurable acceptance criteria.
- **Hours:** 3
- **Blockers:** N/A
- **Sources:** `team_contract.md`, `constraints_essay.md` (both undated).

## Week 4 (Oct 1 – Oct 7) · Reconstructed from my status slide

- **Worked on:** Downloaded ChemCrow (the tool-using chemistry agent the sponsor brief builds on) to start setting up. Team context: the team started the design overview (D0, created Oct 1), which made me owner of Component 5 (benchmarking, UI, reports, lab feedback ingestion, final demo), and began D1 (created Oct 6).
- **Decisions:** Plan for next week: continue setup and reading the documentation, and help teammates where needed.
- **Hours:** 5
- **Blockers:** I couldn't attend the weekly meeting, and I was still working out what I could do to help.
- **Sources:** Week 4 status slide; `Design Document.docx` and `D1_Detailed_Design.docx` file dates; D0 team roles table.

## Week 5 (approx. Oct 8 – Oct 15) · Reconstructed from my status slide

- **Worked on:**
  - Compiled a literature review of recent transparent OPV research (2019–2026), 24 references, covering efficiency records, donor/acceptor materials, AVT/LUE metrics, stability, fabrication, agrivoltaics and ML molecule design. Finished Oct 15.
  - Cross-checked it against our existing design documentation and sources.
  - D2 Detailed Design (Assignment 4, review draft dated Oct 13). I'm the named owner of **C5 Outputs and Feedback** (Shortlist, ShortlistItem, Handoff and Feedback data models; Pareto ranking; handoff and feedback endpoints) and **G2 Notifications** (in-app outbox, retries, read endpoints). D2 also received its peer design review this week (must-fix items PR-01, PR-02, PR-04, PR-06).
- **Decisions:**
  - Flagged to the team that the decision gate (AVT ≥ 0.70, PCE ≥ 8%, LUE ≥ 5.6%) is stricter than the best published semi-transparent device (about 50% AVT, LUE ≈ 6.05%). Also flagged the budget mismatch ($1,500 in our constraints essay vs. $2,000 in the sponsor brief) and the essay's "zero leaching" claim.
  - In D2: rank the shortlist on a Pareto front of AVT and LUE with PCE as a hard floor; keep escalated candidates out of the automatic shortlist; handoffs go requested → acknowledged → results_received → closed; feedback stays *submitted* until validated and Kyle approves it into a new snapshot; in-app notifications only.
  - Plan for next week: keep exploring the science and look for existing external datasets; meet with Arleen to explore Chemprop.
- **Hours:** 6.5
- **Blockers:** Grasping and refreshing chemistry topics. On the design side, the gate thresholds had no named approver or date (PR-06).
- **Sources:** Week 5 status slide; literature review draft (Oct 15); `D2_Detailed_Design.docx` (C5, G2, Section 6).

## Week 6 (approx. Oct 16 – Oct 22) · Reconstructed from my status slide

- **Worked on:**
  - Began building the dashboard skeleton, all in Python, on a mock JSON placeholder.
  - Continued exploring the science and looking for existing external datasets.
  - Oct 22: answered Shashank's questions about how the dashboard and orchestrator connect (starting vs. displaying runs, revisiting old runs, run IDs, human review of uncertain molecules, what each run report needs).
- **Decisions:**
  - Stack: Streamlit, RDKit for molecule drawings, Plotly for charts, pandas, Pydantic models copied from D1's JSON contract (plus httpx inside one data module and pytest later).
  - Build on mock data shaped like D1's `GET /runs/{run_id}/shortlist` so the dashboard isn't blocked on the orchestrator.
  - The dashboard both starts runs and displays them, and never drives the graph directly. Use the D1 `run_id` UUID as the LangGraph `thread_id`.
  - Asked Shashank for a `GET /runs` list endpoint, a `waiting_for_review` status, `POST /runs/{run_id}/reviews` with a required decline reason, and a bundled `GET /runs/{run_id}/report`.
  - Plan for next week: flesh out the skeleton dashboard.
- **Hours:** 5.5
- **Blockers:** Grasping and refreshing chemistry topics. The list, review and report endpoints didn't exist yet.
- **Sources:** Week 6 status slide; project chat history, Oct 22.

## Week 7 (approx. Oct 23 – Oct 29) · Reconstructed from my status slide

- **Worked on:** Continued work on the dashboard skeleton.
- **Decisions:** Plan for next week: prioritize meeting teammates, preferably in person.
- **Hours:** 6
- **Blockers:** Finding time to meet with teammates.
- **Sources:** Week 7 status slide.

## Week 8 (approx. Oct 30 – Nov 5) · Reconstructed

- **Worked on:** Nov 4: constraints bullets for the team's short class presentation (economic, performance, environmental, security, legal, and the security vs. cost trade-off). Team meeting.
- **Decisions:** Used the $2,000 sponsor budget, softened "zero leaching" to "low-toxicity materials", and named the vineyard site from the sponsor brief instead of "Midwest family farms". 
- **Hours:** 2
- **Blockers:** Budget figure still inconsistent between our essay and the sponsor brief.
- **Sources:** Project chat history, Nov 4.

## Week 9 (approx. Nov 6 – Nov 12)

- **Worked on:** Continued work on the dashboard skeleton.
- **Decisions:** N/A
- **Hours:** 4
- **Blockers:** Unable to attend weekly meeting.
- **Sources:** N/A

## Week 10 (approx. Nov 13 – Nov 19) · Reconstructed

- **Worked on:** Nov 18: completed the dashboard skeleton on mock data in `OPV Capstone/dashboard/`.
  - Shortlist page: ranked table per run with CSV download.
  - Candidate detail page: RDKit donor/acceptor drawings, gate checks, predictions with ±1 SD, rationale, risk flags, traceability IDs.
  - AVT vs. LUE page: scatter with gate lines and the Pareto front highlighted.
  - Pydantic models from D1, one data module (`data.py`), a mock data generator, 25 pytest checks.
- **Decisions:**
  - All data goes through one module with a mock source and an API source, so going live only means changing an environment variable.
  - Validate every response against D1's exact JSON shape, so bad data (missing keys, AVT above 1) raises an error instead of showing wrong numbers.
  - Gate and Pareto checks in the dashboard are display only. The real gate stays server-side.
  - DFT/lab handoff buttons present but disabled until the C5 endpoint exists.
- **Hours:** 5
- **Blockers:** Orchestrator endpoints not ready, so the API client was written against assumed response shapes.
- **Sources:** Dashboard code and README; project chat history, Nov 18.

## Week 11 (approx. Nov 20 – Nov 26) · Reconstructed

- **Worked on:** Continued to fine tuned dashboard skeleton (Thanksgiving, Nov 26–29.)
- **Decisions:** N/A
- **Hours:** 2
- **Blockers:** No meeting (holiday)
- **Sources:** N/A

## Week 12 (approx. Nov 27 – Dec 3) · Reconstructed

- **Worked on:**
  - Dec 2: wired the dashboard to Shashank's orchestrator review API: hand off to DFT or LAB, acknowledge, record results, decline with a reason code; a new Handoffs & reviews page; a Review column on the shortlist; auto mode that falls back to mock data with a warning.
  - Dec 2: checked the dashboard against the orchestrator code on Shashank's branch and fixed three shape mismatches (extra run config fields, `prediction_batch_id: null` and `parent_candidate_id` on shortlist items, set-aside candidates in `escalated_ids`). 41 tests passing.
  - Dec 2: recorded the demo video on Windows.
  - Dec 3: drafted my team and self assessment and this design notebook.
- **Decisions:**
  - Adopted team decisions 6–9: "completed" runs always have a shortlist, "stopped" means cancelled or out of time with no shortlist.
  - A candidate is handed off or declined, never both. On a 409 the dashboard shows the server's reason instead of retrying.
  - Every POST sends Authorization, a fresh Idempotency-Key and X-Reviewer.
- **Hours:** 3.5
- **Blockers:** The pushed orchestrator build had no handoff/review endpoints yet, so those response bodies are unverified. Feedback validation waits on Kyle's C1. In-app notifications (G2) not built.
- **Sources:** Dashboard README ("Checked against the orchestrator code", Dec 2); project chat history, Dec 2–3.

## Week 13 (approx. Dec 4 – Dec 10) · Not yet happened

- **Worked on:** *To fill in at the end of the week.*
- **Decisions:** \_\_\_\_
- **Hours:** \_\_\_\_
- **Blockers:** \_\_\_\_
- **Sources:** \_\_\_\_

## Week 14 (approx. Dec 11 – Dec 17) · Not yet happened

- **Worked on:** *To fill in at the end of the week.*
- **Decisions:** \_\_\_\_
- **Hours:** \_\_\_\_
- **Blockers:** \_\_\_\_
- **Sources:** \_\_\_\_

---

## Total hours

**Total (Weeks 1–14): 45.5 hours**

## Summary

My job this semester was the end of the pipeline: turning the orchestrator's
accepted candidates into a ranked shortlist people can trust and act on, and bringing DFT and lab results
back in. I started slowly. In Week 4 I missed the team meeting, was still setting up ChemCrow, and was
working out where I could help, and refreshing the chemistry stayed a challenge for several weeks. The
literature review in Week 5 changed that. It gave me footing in the science, and it showed that our
decision gate asks for more than the best published transparent device delivers, which I raised with the
team as a risk. From Week 6 on I focused on my own component. I agreed the interface with Shashank early
(one run ID, a runs list, a review status and a bundled report) and built the Streamlit dashboard against
mock data shaped exactly like D1's contract, so I was never blocked on his code. That choice paid off in
Week 12: switching to his live API took one data module and a few shape fixes, verified by tests. My main
process lesson is that finding time to meet teammates was a recurring blocker, and I should have set a
standing in-person slot earlier. What remains is in-app notifications, confirming the handoff and review
responses against the live API, and feedback validation once Kyle's C1 work lands.
