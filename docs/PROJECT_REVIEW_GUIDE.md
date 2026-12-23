# Portfolio technical review

This guide is for learning, reproducing, and honestly explaining the AI-assisted portfolio projects. Do not memorize phrases without understanding the behavior. Run each project locally, inspect its code, and make a small independent change before an interview. The published v1 demos and the active v2 development branches are separate.

## Enterprise Manager v2

**Problem:** a small business needs consistent stock, sales and cash reconciliation across branches.

**Follow a transaction:** select a product, open a cash shift, submit a sale, inspect the stock ledger and cash totals, return one item, then transfer stock between locations. Attempt an invalid transfer and verify neither branch changes. Retry a recorded expense reference and verify it is not duplicated.

**Concepts to explain:**
- Why an integer representation of money avoids floating-point accounting errors.
- Why a sale or transfer must be atomic and why a failed validation should roll back.
- Authentication versus authorization; how roles and branch membership affect access.
- Idempotency versus concurrency: same reference versus simultaneous conflicting writes.
- A ledger is the historical record of movement, not just the current inventory number.
- SQLite demonstration constraints and why PostgreSQL concurrency needs separate verification.

**Code:** [v2 architecture and setup](https://github.com/Crowley0901/EnterpriseManager/tree/v2/operations-platform/v2) · [Evidence](https://github.com/Crowley0901/EnterpriseManager/actions/runs/51394764070)

**Hands-on exercise:** write a test that attempts a transfer exceeding stock. Then add a clear error message without weakening the invariant.

## DataFlow v2

**Problem:** repeatable data quality checks before downstream use.

**Follow a record:** load the included sales CSV, apply trim and case transforms, deduplicate, evaluate the data contract, inspect quarantine and warnings, open the HTML summary, verify artifacts, then change one input and compare runs.

**Concepts to explain:**
- Extract, transform and load; alpha.2 extracts and transforms source records, writes local artifacts, and explicitly publishes verified passing runs to a dedicated SQLite destination.
- Why the order of transforms matters and how lineage survives.
- Difference between missing values, duplicate rows and duplicate business keys.
- How error severity differs from warning severity and how a gate controls downstream use.
- Deterministic logical-source hashes and what a checksum can and cannot prove.
- Why executable transforms and arbitrary SQL are deliberately unsupported.
- How transactional destination loading, quality gates, and fingerprint-based replay protection work; why snapshot append is not a business-key upsert.

**Code:** [v2 architecture and setup](https://github.com/Crowley0901/DataFlow/tree/v2/pipeline-workbench/v2) · [Evidence](https://github.com/Crowley0901/DataFlow/actions/runs/51399184461)

**Hands-on exercise:** add a row with an invalid calendar date, predict the result before running the pipeline, and verify the new quarantine and rule deltas. Publish a passing run twice to the same target and inspect the record count.

## SmartDesk v2

**Problem:** service teams need consistent incident triage, assignment, deadlines and recorded decisions.

**Follow an incident:** create a fictional Spanish ticket, inspect article matches, acknowledge it, start work, transfer assignment, record a resolution and close or reopen. Trace the event history. Try two actions against the same version and observe the conflict.

**Concepts to explain:**
- TF-IDF represents token importance; cosine similarity compares vector direction.
- Retrieval similarity is not a calibrated probability; difficult cases can abstain.
- Human overrides retain the original suggestion for review.
- State transitions guard the incident lifecycle and version checks prevent lost updates.
- Response vs resolution SLA, why downgrades never extend the original deadline, and why escalation detection is not notification delivery.
- Evaluation limitations: the small, authored bilingual smoke dataset isn't independent production validation; demo actor names are not authentication.

**Code:** [v2 architecture and setup](https://github.com/Crowley0901/SmartDesk/tree/v2/service-operations/v2) · [Evidence](https://github.com/Crowley0901/SmartDesk/actions/runs/51398704746).

**Hands-on exercise:** add a test for a response exactly on the SLA deadline versus one second after it, and explain the boundary.

## Interview checklist

- Explain the business problem before listing frameworks.
- Show the application running and a test that proves an important invariant.
- Describe one actual failure or bug encountered, the fix, and the verification.
- Be explicit about what was developed with AI assistance, what you personally reviewed/changed, and what you are still learning.
- Explain why the v2 projects remain local alphas and which safety, reliability and deployment gaps remain.
- Never claim production experience solely from fictional portfolio projects.
