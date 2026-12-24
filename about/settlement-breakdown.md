For the Protect You assessment, I would approach this as a **business process and system interaction breakdown**, rather than simply describing how a claim is processed.

The important thing is to understand three dimensions:

1. **Business workflow:** What happens from the moment a customer reports an accident until the insurer settles the claim?
2. **System interactions:** Which application participates at each stage, and what information does it exchange with other applications?
3. **Data and document flow:** What information is received, how is it validated, where is it stored, and how does it move between systems?

I'll use your attached technical landscape as the baseline and the [Sapiens P&C Insurance Guide](https://sapiens.com/resources/guides/property-casualty-insurance-guide/?utm_source=chatgpt.com) as the business-domain reference.

I'll also distinguish between:

- **Existing capabilities:** Explicitly mentioned in the assessment.
- **Logical business capabilities:** Necessary for a complete claims process but not explicitly identified in the current landscape.
- **Modernization opportunities:** Capabilities that would enable same-day settlement.

# **1. Understanding the Protect You system landscape**

First, let's establish what we actually have.

Protect You is a P&C insurer operating across six markets, processing approximately 850,000 motor and property claims annually.

**Current application landscape**

# **850,000**

Claims per year

# **6**

Markets

# **2009**

Legacy core built

| Component           | Existing technology                 |
| ------------------- | ----------------------------------- |
| ClaimsCore          | Java/J2EE monolith, SQL Server 2016 |
| PolicyMaster        | COBOL mainframe                     |
| Document Management | Legacy on-premise DMS               |
| Partner Integration | SFTP file exchange                  |
| Fraud Detection     | Manual adjuster review              |
| Reporting           | Overnight batch reports             |

Important limitation

There is no separately identified payment processing system, real-time fraud engine, API gateway, or customer-facing FNOL application in the supplied landscape.

assessment-summary(1).md

This distinction matters because we should not mistakenly represent capabilities that haven't been documented as existing applications.

For the rest of this breakdown, I'll assume that ClaimsCore currently contains most of the claims business logic, including claim registration, assessment, adjuster workflows, reserves and settlement authorization.

The customer-facing channels and payment execution capability will be treated as external or unconfirmed dependencies.

# **2. End-to-end claims settlement process**

Let's take a practical example.

**Scenario:** A customer insured by Protect You meets with a motor accident. Their vehicle sustains damage, and they submit an insurance claim.

The claim moves through approximately nine stages.

## **P&C claims lifecycle**

1. **First Notice of Loss (FNOL)**

   Customer reports the accident through an available reporting channel.
2. **Claim registration**

   ClaimsCore creates the claim and assigns a unique claim reference.
3. **Policy validation**

   ClaimsCore obtains policy coverage, insured details and policy status from PolicyMaster.
4. **Claim triage and fraud screening**

   Claim is classified by severity, complexity and fraud risk.
5. **Investigation and damage assessment**

   Adjuster, surveyor, repairer or legal partner assesses the loss.
6. **Claim adjudication**

   Coverage, liability, exclusions, deductibles and payable amount are determined.
7. **Settlement approval**

   The claim is approved, partially approved, rejected or referred for further review.
8. **Payment processing**

   Payment instruction is generated and sent to the payment provider or banking network.
9. **Claim closure and reporting**

   Payment confirmation, settlement documents and audit information are recorded.

This is a representative P&C claims lifecycle based on the Sapiens guide, with the system responsibilities mapped to Protect You's landscape.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://sapiens.com\&sz=32)

Sapiens



Let's examine each stage in detail.

## **Stage 1: First Notice of Loss (FNOL)**

FNOL is the initial notification made by the policyholder when an insured event occurs.

For example:

- Customer name and policy number.
- Vehicle registration number.
- Date and location of accident.
- Description of the incident.
- Details of other parties involved.
- Photographs of the damaged vehicle.
- Police report, if applicable.
- Customer contact details.

**Systems involved**

- Customer reporting channel (not identified in the supplied landscape).
- ClaimsCore.
- Legacy Document Management System.

**What happens?**

1. Customer submits the claim details.
2. The reporting channel captures the information.
3. The claim is submitted to ClaimsCore.
4. ClaimsCore validates mandatory fields.
5. A unique claim ID is generated.
6. Supporting documents are uploaded to the DMS.
7. Document references are associated with the claim.

**Artifacts exchanged**

| From              | To                | Artifact                       |
| ----------------- | ----------------- | ------------------------------ |
| Customer          | Reporting channel | FNOL form                      |
| Customer          | Reporting channel | Accident photographs           |
| Customer          | Reporting channel | Police report                  |
| Reporting channel | ClaimsCore        | Claim submission data          |
| Reporting channel | DMS               | Supporting documents           |
| DMS               | ClaimsCore        | Document references / metadata |

At this stage, the claim status could be `REGISTERED`.

## **Stage 2: Policy validation**

This is where PolicyMaster becomes important.

ClaimsCore must establish whether the customer had valid insurance coverage when the accident occurred.

**Information required from PolicyMaster:**

- Policy number.
- Policyholder details.
- Policy start and end dates.
- Policy status.
- Insured vehicle details.
- Coverage type.
- Coverage limits.
- Deductibles / excess.
- Exclusions and endorsements.

**Current integration**

Your assessment explicitly states:

> PolicyMaster is a COBOL mainframe with nightly ETL integration to ClaimsCore.

assessment-summary(1).md

This means ClaimsCore may not have access to the latest policy changes at the time a claim is submitted.

For example:

A policy was cancelled at 10 AM, but the next ETL synchronization happens overnight.

ClaimsCore could potentially use stale policy information.

This is particularly problematic for same-day settlement.

**Artifacts exchanged**

| From                             | To                             | Artifact                  |
| -------------------------------- | ------------------------------ | ------------------------- |
| PolicyMaster                     | ETL process                    | Policy master extract     |
| ETL process                      | ClaimsCore                     | Policy data batch         |
| ClaimsCore                       | PolicyMaster (logical request) | Policy validation request |
| PolicyMaster / local policy data | ClaimsCore                     | Coverage details          |

The last two interactions describe the logical business requirement, not a confirmed real-time integration in the current landscape.

## **Stage 3: Claim triage and fraud screening**

Once policy validity is established, ClaimsCore classifies the claim.

For example:

- Minor vehicle damage.
- Major collision.
- Theft.
- Third-party injury.
- Potential fraudulent claim.

Today, fraud detection is performed through manual adjuster review.

assessment-summary(1).md

The adjuster may examine:

- Previous claims from the policyholder.
- Previous claims involving the vehicle.
- Accident circumstances.
- Inconsistencies in the reported incident.
- Duplicate or suspicious documents.

**Artifacts exchanged**

| From       | To         | Artifact                       |
| ---------- | ---------- | ------------------------------ |
| ClaimsCore | Adjuster   | Claim assessment work item     |
| ClaimsCore | DMS        | Supporting document references |
| DMS        | Adjuster   | Claim documents                |
| Adjuster   | ClaimsCore | Investigation findings         |
| Adjuster   | ClaimsCore | Fraud review decision          |

For the proposed modernization, a real-time fraud scoring service could receive structured claim data and return:

- Fraud risk score.
- Risk category.
- Reason codes.
- Recommended action.

This would enable automated routing of low-risk claims and manual investigation of suspicious claims.

## **Stage 4: Investigation and damage assessment**

This is generally one of the most time-consuming stages.

Depending on the claim type, Protect You may need to engage external parties.

For motor claims:

- Repairers.
- Vehicle surveyors.
- Assessors.
- Legal partners in liability disputes.

For property claims:

- Loss adjusters.
- Property surveyors.
- Restoration contractors.
- Engineers.

**Example: Motor insurance**

The insurer sends a vehicle inspection request to an authorized repairer.

The repairer examines the vehicle and sends back an estimate.

**Artifacts exchanged**

| From       | To         | Artifact                  |
| ---------- | ---------- | ------------------------- |
| ClaimsCore | Repairer   | Repair assessment request |
| ClaimsCore | Repairer   | Vehicle and claim details |
| Repairer   | ClaimsCore | Repair estimate           |
| Repairer   | ClaimsCore | Damage assessment report  |
| Repairer   | DMS        | Supporting photographs    |
| DMS        | ClaimsCore | Document references       |
| ClaimsCore | Adjuster   | Assessment work item      |
| Adjuster   | ClaimsCore | Assessment recommendation |

The current system uses SFTP-based file exchange with repairers and legal partners.

This means the process is likely asynchronous and dependent on file generation, transfer, receipt and subsequent processing.

assessment-summary(1).md

## **Stage 5: Claim adjudication**

Adjudication is the process of determining whether the claim is payable and how much the insurer should pay.

ClaimsCore (assuming it owns this business logic) combines:

1. Policy coverage information.
2. Claim information.
3. Damage assessment.
4. Investigation findings.
5. Fraud assessment.
6. Deductibles and exclusions.

Consider the following illustrative calculation:

| Description                          | Amount        |
| ------------------------------------ | ------------- |
| Repair estimate                      | ₹1,50,000     |
| Depreciation / applicable deductions | ₹15,000       |
| Policy excess                        | ₹5,000        |
| **Net settlement amount**            | **₹1,30,000** |

The actual calculation depends on the policy wording and applicable market rules.

**Artifacts exchanged**

| From       | To                             | Artifact                      |
| ---------- | ------------------------------ | ----------------------------- |
| ClaimsCore | ClaimsCore adjudication module | Claim assessment data         |
| ClaimsCore | DMS                            | Assessment report             |
| ClaimsCore | DMS                            | Investigation report          |
| ClaimsCore | Adjuster                       | Adjudication work item        |
| Adjuster   | ClaimsCore                     | Approval / rejection decision |

The output is a settlement recommendation or decision.

## **Stage 6: Settlement approval**

Once the claim is adjudicated, the settlement amount must be authorized.

Depending on business rules, the claim may be:

- Automatically approved.
- Approved by an adjuster.
- Approved by a senior claims manager.
- Referred for legal or special investigation.
- Rejected with a reason.

For example:

A ₹10,000 low-risk claim may be eligible for straight-through approval, while a ₹10 lakh claim may require additional authorization.

These thresholds are illustrative, not supplied Protect You business rules.

**Artifacts exchanged**

| From       | To               | Artifact                                 |
| ---------- | ---------------- | ---------------------------------------- |
| ClaimsCore | Adjuster         | Settlement approval request              |
| Adjuster   | ClaimsCore       | Approval decision                        |
| ClaimsCore | DMS              | Settlement authorization                 |
| ClaimsCore | Customer channel | Settlement offer / decision notification |

## **Stage 7: Payment processing**

This is where the actual financial settlement takes place.

Suppose Protect You approves ₹1,30,000.

ClaimsCore must initiate payment to the appropriate payee.

Possible payees:

- Policyholder.
- Repairer (cashless or direct repair settlement).
- Third-party claimant.
- Legal beneficiary.

**Artifacts exchanged**

| From           | To                     | Artifact                           |
| -------------- | ---------------------- | ---------------------------------- |
| ClaimsCore     | Payment system         | Payment instruction                |
| ClaimsCore     | Payment system         | Payee and bank details             |
| Payment system | Bank / payment network | Payment request                    |
| Bank           | Payment system         | Payment confirmation / failure     |
| Payment system | ClaimsCore             | Payment status                     |
| ClaimsCore     | DMS                    | Payment advice / remittance record |

Important: The supplied technical landscape does not identify a payment system. This is an architectural dependency that must be clarified in the assessment.

## **Stage 8: Claim closure**

Once payment is successfully completed:

- Payment reference is recorded.
- Settlement amount is finalized.
- Supporting documents are linked.
- Claim status is updated to settled.
- Customer receives settlement confirmation.

**Artifacts exchanged**

| From           | To         | Artifact                   |
| -------------- | ---------- | -------------------------- |
| Payment system | ClaimsCore | Payment confirmation       |
| ClaimsCore     | DMS        | Final settlement statement |
| ClaimsCore     | Customer   | Settlement notification    |
| ClaimsCore     | Reporting  | Claim closure data         |

## **Stage 9: Reporting and audit**

The final stage is recording claim outcomes for financial, operational and regulatory reporting.

Today, Protect You relies on overnight batch reporting.

The reporting process may consume:

- Claim registration data.
- Claim status changes.
- Approved settlement amounts.
- Payment information.
- Fraud investigation results.
- Claim closure records.

The output includes operational reports, financial reports, claims trends and audit records.

[image](https://www.google.com/s2/favicons?domain=https://sapiens.com\&sz=32)

Sapiens

# **3. Consolidated system interaction and document exchange**

Now let's bring all the interactions together.

This is probably the most important artifact for your system breakdown because it establishes which components communicate with one another and what they exchange.

## **3.1 Logical system interaction diagram**

## **Current-state claims processing**

**Customer / Agent / Broker**

FNOL, photographs, supporting evidence

Claim submission

**ClaimsCore — Java/J2EE Monolith**

Claim registration · Validation · Assessment · Adjudication · Settlement workflow

**PolicyMaster**

Nightly ETLPolicy and coverage data

**Legacy DMS**

Document storageReports and evidence

**Repairers / Legal**

SFTP file exchangeEstimates and reports

**Manual Fraud Review**

Adjuster investigationFraud findings

**Settlement / Payment**

Payment execution dependency not identified in current landscape

**Reporting**

Overnight batch reporting

Conceptual logical view. It does not imply that every interaction currently has an API or direct integration.

## **3.2 Document and data exchange matrix**

Here is a more detailed reference you can use when preparing your assessment.

| Component        | Receives                                   | Produces / sends                                 |
| ---------------- | ------------------------------------------ | ------------------------------------------------ |
| Customer channel | Customer input                             | FNOL, photographs, attachments                   |
| ClaimsCore       | FNOL, policy data, assessment data         | Claim record, work orders, settlement decision   |
| PolicyMaster     | Policy queries / batch processing requests | Policy extract, coverage details                 |
| DMS              | Uploaded documents, metadata               | Document IDs, retrieval links, document versions |
| Repairer         | Assessment request, vehicle details        | Repair estimate, damage report, photographs      |
| Legal partner    | Legal case request, claim information      | Legal opinion, liability assessment              |
| Fraud review     | Claim information, evidence                | Fraud findings, risk recommendation              |
| Payment provider | Payment instruction, payee details         | Payment confirmation, failure status             |
| Reporting        | Claim and payment records                  | Reports, aggregates, KPIs                        |

One important architectural distinction:

**Not everything exchanged between systems is a document.**

There are three different types of information:

1. Structured data: JSON, XML, CSV, database records.
2. Unstructured documents: PDF, JPEG, PNG, scanned forms.
3. Business events: ClaimRegistered, PolicyValidated, AssessmentCompleted, SettlementApproved, PaymentCompleted.

For the modernization, you should model all three separately.

# **4. Same-day settlement versus regular settlement**

This is particularly important because it is one of the explicit strategic goals in your assessment.

The objective is not to make every claim settle on the same day.

It is to identify claims that can be processed through a simplified, automated workflow without compromising fraud detection, policy validation or regulatory controls.

Sapiens also describes how digital reporting, automation and models can route straightforward claims for faster settlement while complex claims remain with adjusters.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://sapiens.com\&sz=32)

Sapiens



## **4.1 Same-day settlement example**

Consider a minor vehicle accident.

- Valid insurance policy.
- No injuries.
- No third-party liability dispute.
- Minor vehicle damage.
- Repair estimate available immediately.
- Low fraud risk.
- Settlement amount within delegated authority.

This claim could qualify for straight-through processing.

**Same-day settlement**

Fast-track

1. **Digital FNOL**

   Customer submits claim details, photographs and policy number.
2. **Instant policy verification**

   Retrieve current policy and coverage information.
3. **Automated fraud scoring**

   Real-time scoring and duplicate claim checks.
4. **Automated damage assessment**

   Digital photographs, repair estimate and assessment rules.
5. **Automated adjudication**

   Validate coverage, exclusions, deductible and settlement amount.
6. **Straight-through approval**

   Apply predefined approval rules.
7. **Payment initiation**

   Generate payment instruction and send to payment provider.
8. **Payment confirmation and closure**

   Update claim, archive documents and notify customer.

### **Documents exchanged in same-day settlement**

| Stage             | Documents / data                            |
| ----------------- | ------------------------------------------- |
| FNOL              | Digital claim form, accident photographs    |
| Policy validation | Policy details, coverage confirmation       |
| Fraud screening   | Fraud score, risk indicators                |
| Damage assessment | Digital repair estimate, damage report      |
| Adjudication      | Settlement calculation, adjudication result |
| Approval          | Automated approval record                   |
| Payment           | Payment instruction, remittance details     |
| Closure           | Payment confirmation, settlement statement  |

Notice that same-day settlement does not necessarily eliminate documents.

It changes how quickly those documents are received, processed, validated and approved.

For example, instead of waiting for a repairer to upload a spreadsheet through SFTP, the insurer could receive a repair estimate through an API.

## **4.2 Regular settlement example**

Now consider a major accident.

- Multiple vehicles involved.
- Possible third-party injuries.
- Disputed liability.
- High repair costs.
- Police investigation required.
- Potential fraud indicators.

This claim cannot safely follow the automated route.

**Regular settlement**

Investigation required

1. FNOL and supporting document submission.
2. Policy verification and coverage validation.
3. Manual investigation and fraud assessment.
4. Surveyor / repairer / legal partner engagement.
5. Multiple estimates and supporting evidence collection.
6. Adjuster review and liability assessment.
7. Supervisor or legal approval.
8. Settlement negotiation and approval.
9. Payment initiation and confirmation.
10. Claim closure and reporting.

### **Documents exchanged in regular settlement**

| Stage             | Documents / data                                           |
| ----------------- | ---------------------------------------------------------- |
| FNOL              | Claim form, police report, photographs                     |
| Policy validation | Policy schedule, endorsements, coverage details            |
| Investigation     | Investigation report, witness statements                   |
| Fraud             | Fraud investigation report, supporting evidence            |
| Assessment        | Surveyor report, multiple repair estimates                 |
| Legal             | Legal opinion, liability assessment                        |
| Adjudication      | Claim evaluation report, settlement calculation            |
| Approval          | Adjuster recommendation, supervisor approval               |
| Payment           | Payment instruction, payment advice                        |
| Closure           | Settlement agreement, payment confirmation, closure report |

The main difference is the depth of investigation, number of interactions, human approvals and supporting evidence.

## **4.3 Side-by-side comparison**

| Dimension           | Same-day                   | Regular                               |
| ------------------- | -------------------------- | ------------------------------------- |
| FNOL                | Digital                    | Digital / assisted                    |
| Policy validation   | Real-time                  | Real-time or controlled legacy lookup |
| Fraud assessment    | Automated scoring          | Automated + manual investigation      |
| Damage assessment   | Digital / API              | Surveyor / repairer                   |
| Partner integration | Real-time API              | API / file exchange                   |
| Adjudication        | Rules-based                | Adjuster-led                          |
| Approval            | Automated within authority | Manual hierarchy                      |
| Documents           | Minimal, structured        | Extensive supporting evidence         |
| Payment             | Immediate initiation       | After investigation and approval      |
| Claim closure       | Automated where permitted  | Manual confirmation / reconciliation  |

**An important point for your architecture:** Same-day settlement is a business processing capability, not simply a faster payment integration.

The bottleneck may be policy data freshness, document availability, partner response time, fraud screening or manual approval.

Modernizing only the payment step will not achieve the intended business outcome.

# **5. How documents and data are ingested into each component**

This is where we move from business architecture to application and integration architecture.

There are several ingestion patterns.

**Four common ingestion patterns**

**REST API ingestion**

Structured JSON/XML payloads sent synchronously over HTTP.

Example: FNOL submission or policy lookup.

**File-based ingestion**

SFTP, CSV, XML, PDF, ZIP or image uploads, followed by batch processing.

Example: Mainframe ETL or repairer estimate exchange.

**Event-driven ingestion**

Systems publish and consume business events asynchronously.

Example: ClaimRegistered or SettlementApproved.

**Database / batch ingestion**

Scheduled ETL jobs extract, transform and load records into another database.

Example: PolicyMaster to ClaimsCore.

Let's map these ingestion patterns to each component.

## **5.1 ClaimsCore**

**Current technology:** Java/J2EE monolith with SQL Server 2016.

Incoming information:

- FNOL data.
- Policy information.
- Repairer estimates.
- Fraud review findings.
- Adjuster decisions.
- Settlement information.

Likely ingestion mechanisms:

| Input                  | Ingestion mechanism                   |
| ---------------------- | ------------------------------------- |
| FNOL                   | Web application / internal interfaces |
| Policy data            | Nightly ETL                           |
| Repairer estimates     | SFTP file ingestion                   |
| Investigation findings | Adjuster application                  |
| Documents              | DMS integration                       |
| Payment status         | Payment integration (unconfirmed)     |

The ClaimsCore application validates the incoming data, applies business rules and persists claim records in SQL Server.

An important point: The assessment doesn't specify whether ClaimsCore uses direct database integration, stored procedures, SOAP services or REST APIs internally. We should not assume these details.

## **5.2 PolicyMaster**

**Current technology:** COBOL mainframe.

PolicyMaster is the system of record for policy administration.

Its data includes:

- Policyholder information.
- Policy number.
- Coverage.
- Premium.
- Policy validity.
- Endorsements.
- Policy cancellations.

Current ingestion into ClaimsCore:

1. PolicyMaster produces a batch extract.
2. An ETL process picks up the extract.
3. Data is transformed into the ClaimsCore data structure.
4. Records are loaded into the ClaimsCore database.
5. ClaimsCore uses the replicated policy information.

This is a batch ingestion pattern.

**Modernization opportunity:**

Introduce a Policy Integration Adapter / Anti-Corruption Layer.

It can expose policy lookup APIs while protecting the new claims microservices from COBOL-specific data structures.

For example:

**Claims Service**

**Policy Integration Adapter**

Mapping · Validation · Translation · Caching

**Mainframe Adapter / ETL**

Legacy protocol and batch integration

**PolicyMaster — COBOL**

This is particularly important for same-day settlement because policy verification must use sufficiently fresh data.

## **5.3 Document Management System (DMS)**

The legacy DMS stores unstructured claim documents.

Examples:

- FNOL forms.
- Police reports.
- Vehicle photographs.
- Repair estimates.
- Legal documents.
- Surveyor reports.
- Settlement agreements.
- Payment advice.

Typical ingestion process:

1. Receive document through an application or file upload.
2. Validate file format and size.
3. Scan for malware.
4. Generate a document identifier.
5. Store the original document.
6. Capture metadata.
7. Associate the document with the claim ID.
8. Return the document reference to ClaimsCore.

Example metadata:

```json
{
  "documentId": "DOC-100245",
  "claimId": "CLM-500123",
  "documentType": "REPAIR_ESTIMATE",
  "fileName": "repair-estimate.pdf",
  "uploadedBy": "REPAIRER-102",
  "receivedAt": "2026-12-24T09:30:00Z",
  "version": 1
}
```

This is an illustrative document metadata contract, not an existing Protect You API.

**Important architectural recommendation:**

Store documents in document/object storage, not directly in the claims transactional database.

The claims database should store document metadata and references.

For modernization, a document ingestion API can provide an API layer over the existing DMS during migration.

## **5.4 Partner Integration**

Current technology: SFTP-based file exchange.

Partners include repairers and legal partners.

Typical workflow:

1. ClaimsCore generates a request file.
2. The file is placed in an outbound SFTP directory.
3. The partner retrieves the file.
4. Partner processes the request.
5. Partner generates a response file.
6. Response is placed in an inbound SFTP directory.
7. A scheduled ingestion job picks up the file.
8. Data is validated and imported into ClaimsCore.
9. Supporting documents are stored in the DMS.

Example file formats:

| File                      | Possible format  |
| ------------------------- | ---------------- |
| Repair assessment request | XML / CSV        |
| Repair estimate           | XML / JSON / CSV |
| Legal case request        | XML / PDF        |
| Damage photographs        | JPEG / PNG       |
| Legal opinion             | PDF              |
| Assessment report         | PDF / XML        |

**Modernization opportunity:**

Introduce a Partner Integration Service with REST APIs and asynchronous event notifications.

This would allow:

- Real-time repair estimate submission.
- Immediate assessment status updates.
- Partner authentication and authorization.
- Automated schema validation.
- Retry and failure management.

SFTP can remain available as a transitional integration channel for partners that cannot immediately adopt APIs.

## **5.5 Fraud Detection**

Current state: Manual adjuster review.

The adjuster receives information from ClaimsCore and supporting evidence from DMS.

For the modernized architecture, I would introduce a dedicated Fraud Detection Service.

**Proposed fraud scoring ingestion**

**Claims Service**

Claim details, policy details, loss details

**Fraud Scoring API**

Data validation and feature enrichment

**Fraud Model / Rules Engine**

Historical claims · Risk indicators · Duplicate detection

**Fraud Result**

Score · Risk category · Reason codes

Example response:

```json
{
  "claimId": "CLM-500123",
  "fraudScore": 0.08,
  "riskCategory": "LOW",
  "decision": "AUTO_PROCESS",
  "reasonCodes": [
    "NO_DUPLICATE_CLAIM",
    "POLICY_VALID"
  ]
}
```

The scoring API should meet the assessment's 300ms P95 real-time fraud scoring requirement, including model inference.

assessment-summary(1).md

The model should not independently authorize payment. It provides decision support or a routing recommendation; the claims business rules determine whether straight-through processing is permitted.

## **5.6 Reporting**

Current state: Overnight batch reporting.

ClaimsCore produces claim data extracts, which are ingested by the reporting platform.

Typical data:

- Claim ID.
- Policy ID.
- Claim type.
- Claim status.
- Claim registration date.
- Settlement date.
- Settlement amount.
- Fraud classification.
- Payment status.

Modernization opportunity:

Introduce an event-driven analytics pipeline.

For example:

`ClaimRegistered → ClaimValidated → SettlementApproved → PaymentCompleted`

These events can be consumed by an analytics platform to create operational dashboards.

This allows near-real-time visibility instead of waiting for overnight reports.

# **6. What changes in the modernized architecture?**

Now that we understand the legacy system, let's connect the breakdown to the actual assessment.

The proposed architecture is cloud-native, Azure-based and microservices-oriented.

I would recommend the following logical decomposition.

## **Proposed claims platform — logical view**

**Channels**

Customer portal · Agent portal · Partner applications

**Azure API Management**

Authentication · Authorization · Routing · Rate limiting

**FNOL Service**

Claim intake

**Claims Service**

Claim lifecycle

**Policy Adapter**

Policy validation

**Assessment Service**

Damage assessment

**Fraud Service**

Risk scoring

**Settlement Service**

Adjudication and approval

**Payment Adapter**

Payment execution

**Document Service**

Document management

**Event Backbone — Azure Event Hubs / Kafka**

Business events · Asynchronous integration · Decoupled consumers

**Operational data**

Service-owned databases

**Analytics**

Data lake / reporting

**External integrations**

PolicyMaster · Repairers · Legal · Payment networks · Legacy DMS

This is a proposed logical decomposition, not a description of applications that already exist.

## **6.1 Example of event-driven same-day settlement**

Let's walk through the same-day claim using the proposed architecture.

| Sequence | Service            | Event / interaction                  |
| -------- | ------------------ | ------------------------------------ |
| 1        | FNOL Service       | Receives claim submission            |
| 2        | FNOL Service       | Publishes `ClaimRegistered`          |
| 3        | Claims Service     | Creates claim record                 |
| 4        | Policy Adapter     | Retrieves policy coverage            |
| 5        | Claims Service     | Publishes `PolicyValidated`          |
| 6        | Fraud Service      | Calculates risk score                |
| 7        | Fraud Service      | Publishes `FraudAssessmentCompleted` |
| 8        | Assessment Service | Processes repair estimate            |
| 9        | Assessment Service | Publishes `AssessmentCompleted`      |
| 10       | Settlement Service | Calculates payable amount            |
| 11       | Settlement Service | Publishes `SettlementApproved`       |
| 12       | Payment Adapter    | Sends payment instruction            |
| 13       | Payment Adapter    | Publishes `PaymentCompleted`         |
| 14       | Claims Service     | Updates claim status to settled      |
| 15       | Document Service   | Archives final settlement documents  |
| 16       | Analytics          | Consumes events for reporting        |

Notice that not every step needs a synchronous API call.

For example:

- Policy validation: synchronous request where an immediate answer is required.
- Fraud scoring: synchronous request for the real-time adjudication path.
- Document archival: asynchronous.
- Analytics: asynchronous.
- Payment confirmation: asynchronous callback or event.

This is the key distinction between a distributed claims architecture and the legacy monolith.

# **7. Critical architecture considerations for your assessment**

There are some important design decisions that emerge from this analysis.

| Problem in legacy landscape      | Modernization response             | Business benefit             |
| -------------------------------- | ---------------------------------- | ---------------------------- |
| Nightly policy ETL               | Policy API / integration adapter   | Accurate policy validation   |
| SFTP partner exchange            | Partner APIs                       | Faster repair assessments    |
| Manual fraud review              | Real-time fraud scoring            | Lower fraud exposure         |
| Legacy DMS without APIs          | Document ingestion service         | Faster document availability |
| Monolithic ClaimsCore            | Bounded-context microservices      | Independent deployment       |
| Overnight reporting              | Event-driven analytics             | Real-time visibility         |
| Unidentified payment integration | Payment adapter and reconciliation | Faster settlement            |

I would particularly highlight the following five points.

**1. PolicyMaster is a critical dependency.**

You cannot guarantee same-day settlement if the claims platform depends exclusively on overnight policy synchronization.

Design a real-time policy lookup capability with a controlled fallback when the mainframe is unavailable. Clearly distinguish a cached policy snapshot from an authoritative current policy decision.

**2. Documents should not travel unnecessarily between services.**

Store documents once, maintain metadata and references, and allow authorized services to retrieve them.

Avoid sending large PDFs or photographs through Kafka.

**3. Same-day settlement needs explicit eligibility rules.**

Not every claim should be eligible. Define thresholds for fraud score, claim amount, policy status, damage complexity and approval authority.

**4. Payment execution and settlement approval are different business responsibilities.**

The Settlement Service determines how much should be paid and authorizes it. The Payment Adapter executes the payment and reports the outcome.

**5. The system needs an audit trail.**

Every material decision should be recorded:

- Who submitted the claim?
- Which policy data was used?
- What fraud score was returned?
- Which assessment was considered?
- Who approved the settlement?
- What payment instruction was generated?
- Was payment successful?

The assessment explicitly requires 10-year claims data retention and an immutable audit log.&#x20;

assessment-summary(1).md



# **8. How I recommend presenting this in your assessment**

I would convert the above analysis into three architecture artifacts.

**Artifact 1 — Business Process Flow**

Show the nine claims lifecycle stages from FNOL to settlement, including the straight-through and manual investigation branches.

**Artifact 2 — System Interaction Diagram**

Show ClaimsCore, PolicyMaster, DMS, repairers, legal partners, fraud detection and payment processing. Label every integration with the data or document exchanged and its integration pattern.

**Artifact 3 — Same-day vs Regular Settlement Sequence**

Create two sequence diagrams showing the difference in automation, synchronous calls, asynchronous events, documents and human approvals.

These artifacts directly support the assessment's Business Domain and Architecture Overview requirements, particularly the claims lifecycle, bounded contexts and domain events.&#x20;

assessment-summary(1).md



## **My recommendation: One additional exercise**

Before designing the microservices, I would like you to understand the difference between a **claim, a claim document, a business event and a settlement transaction**.

For example:

| Concept           | Example               |
| ----------------- | --------------------- |
| Business entity   | Claim CLM-500123      |
| Document          | Repair estimate PDF   |
| Business event    | `AssessmentCompleted` |
| Transaction       | Payment of ₹1,30,000  |
| Business decision | Settlement approved   |

These are different things and should not be modelled as interchangeable objects in your architecture.

**One important gap to resolve with the assessment:** Does Protect You have an existing payment gateway/payment processing application, and is it included in the scope of ClaimsCore modernization? The supplied landscape doesn't specify one. This affects the final settlement sequence, integration contracts and system context diagram.

I can next turn this breakdown into a detailed **C4 Level 1 context diagram and C4 Level 2 container diagram, including the document flows and integration protocols**, which would directly contribute to your mandatory assessment deliverables.