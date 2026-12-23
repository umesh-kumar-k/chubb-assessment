In Property & Casualty (P&C) insurance, claim settlement moves a loss from initial intake to payout while validating coverage, assessing damage, controlling fraud, and preserving regulatory auditability. For **Protect You**, the target architecture separates that flow into synchronous edge/validation checks and asynchronous domain events so straightforward motor or property claims can clear same-day while complex cases branch into human or partner workflows.

## End-to-End Settlement Stages

1. **FNOL (First Notice of Loss) & Intake:** A policyholder, agent, or digital channel submits motor or property loss details, incident metadata, and initial media.
2. **Coverage & Policy Verification:** The claim is matched against active policy terms, deductibles, limits, endorsements, and exclusions.
3. **Triage, Reserves & Fraud Scoring:** Initial financial reserves are set, and risk/anomaly signals are evaluated to route low-risk claims toward straight-through processing or flag suspicious ones for SIU/adjusters.
4. **Investigation, Estimates & Legal/Partner Coordination:** Repair shops supply appraisals/invoices, evidence is attached, and third-party liability or legal disputes are resolved.
5. **Adjudication & Approval:** Liability, depreciation, deductibles, and authority thresholds are checked before authorizing a payout.
6. **Settlement, Disbursement & Closure:** Payment is issued to the claimant, repairer, or lienholder; reserves are released; subrogation/salvage flags are recorded; and immutable records are archived.

## Component-by-Component Flow

| Stage | Primary Path | Supporting / Legacy Systems | Key Handoff / State Output |
| --- | --- | --- | --- |
| **1. Intake** | API Gateway → Claims Submission / Intake Service | Auth/IAM, PII encryption | Claim ID created; `ClaimSubmitted` event emitted |
| **2. Verification** | Claims Orchestrator / Policy Lookup | **PolicyMaster** (COBOL/ETL in current state; ACL/cache in target) | Coverage status & deductibles attached |
| **3. Triage & Scoring** | Fraud Scoring Service | Feature store / ML inference, **ClaimsCore** reserves | Risk score & STP eligibility (`AutoApprove` vs. `AdjusterQueue`) |
| **4. Evidence & Partners** | Partner Integration Layer → **DMS** | Repairer & legal portals (replacing legacy SFTP drops) | Verified estimates, photos, filings linked to claim |
| **5. Adjudication** | Adjudication / Workflow Service | Adjuster UI, rules/approval limits | Approved settlement amount & payee instructions |
| **6. Payout & Audit** | Payment / Ledger Service → Reporting & Archive | Event backbone (e.g., Kafka), immutable audit store | Disbursement confirmation, reserve closure, 10-year log |
