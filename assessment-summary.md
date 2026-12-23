# Claims Modernisation Initiative — Protect You

## Scenario

* **Organization Name:** Protect You
* **Description:** P&C insurer
* **Business Footprint:** 6 markets in the region
* **Volume:** 850,000 motor and property claims processed per year

---

## Current Application

* **Name:** ClaimsCore
* **Architecture:** Monolith
* **Tech Stack:** Java / J2EE
* **Key Issues:** Significant technical debt (built in 2009)
* **Deployment:**
  * On-premise infrastructure
  * Single-region deployment

---

## Proposed Changes

* **Project Name:** Claims Modernisation
* **Strategic Goals:**
  1. **Improve Claims Processing Speed:** Enable same-day settlement for straightforward claims.
  2. **Reduce Fraud Loss:** Implement real-time scoring.
  3. **API-First Integration:** Integrate with the repairer and legal partner network.
  4. **Cloud Migration:**
     * **Approach:** Cloud-native
     * **Timeline:** 18 months
     * **Architecture:** Microservices
  5. **Cloud Provider:** Azure

---

## Current Application Technical Landscape

| Domain | System Name | Type / Tech Stack | Integration & Limitations |
| :--- | :--- | :--- | :--- |
| **Claims Platform** | ClaimsCore | Monolith (Java/J2EE), SQL Server 2016 | Legacy core platform |
| **Policy System** | PolicyMaster | Mainframe-based (COBOL) | Batch integration to ClaimsCore via nightly ETL |
| **Document Management** | N/A | On-premise DMS (Legacy) | No API layer |
| **Partner Integration** | N/A | SFTP-based file exchange | File exchange with repairers and legal partners; no real-time capabilities |
| **Fraud Detection** | N/A | Manual adjuster review | No automated scoring |
| **Reporting** | N/A | Overnight batch reports | No real-time dashboards |

---

## Current Application Team Details

* **Model:** Spotify Agile
* **Size:** 60 engineers
* **Squads:** 4
* **Release Cadence:** Fortnightly

---

## Regulatory Compliance

* Subject to local insurance regulations across 6 markets
* GDPR-equivalent data privacy laws
* SOX IT General Controls

---

## Non-Functional Requirements (NFRs)

### Availability
* 99.9% availability for the claims submission API (excludes planned maintenance windows).

### Throughput
* Process 500 concurrent claim submissions without degradation.
* Peak load modelled on storm events.

### Latency
* **Read Operations:** API response time ≤ 200ms at P95 (measured at the API gateway).
* **Fraud Scoring:** Response time ≤ 300ms for the real-time claim adjudication path (includes ML model inference).

### Disaster Recovery (DR)
* **RTO:** ≤ 4 hours for the claims submission service.
* **RPO:** ≤ 1 hour for the claims submission service.
* **Target:** Single-region failover target.

### Security
* Zero-trust security model; all service-to-service calls authenticated and authorized (no implicit network trust).
* Full PII encryption at rest and in transit.
* Field-level encryption for sensitive claim data.

### Compliance
* Claims data retained for 10 years with an immutable audit log.
* Regulatory requirement applies across all markets.

---

## Artifacts Required for Modernization Initiative

### 1. Architecture Overview Document

#### Requirements
* Target microservices decomposition with rationale
* Event-driven integration strategy
* How the architecture addresses Protect You's business domain (claims lifecycle from FNOL to settlement)
* High-level migration strategy from ClaimsCore
* C4 Level 1 (System Context) and Level 2 (Container) diagrams

#### Key Questions to Address
* What are the bounded contexts?
* Which services own which data?
* How does the architecture accommodate the PolicyMaster mainframe integration?
* What is the strangler-fig or big-bang migration approach and why?

#### Evidence Indicators
1. Microservices decomposition proposed; at least 3 bounded contexts identified; C4 Level 1 and Level 2 diagrams present; migration approach named (strangler fig or big bang).
2. Bounded contexts justified with domain reasoning; saga pattern or equivalent for distributed transactions; ADRs present and structurally correct; deployment unit granularity justified; migration phases with rollback strategy.
3. Domain events modelled with explicit aggregate boundaries; CQRS applied where appropriate with rationale; ADRs demonstrate alternatives considered and consequences accepted; fitness functions proposed for architecture governance; migration risk assessment with explicit go/no-go criteria.

> **Note:** Level 1 is mandatory; Levels 2 & 3 are nice to have.

---

### 2. Integration Blueprint

#### Requirements
* Event backbone (Kafka or equivalent — justify your choice)
* API gateway design
* Synchronous vs. asynchronous integration patterns and when each applies
* Partner integration model (repairers, legal, regulators)
* PolicyMaster mainframe integration pattern

#### Key Questions to Address
* What is the API versioning strategy?
* How are integration failures handled?
* What is the event schema governance model?
* How does the system handle eventual consistency in a claims workflow?

#### Evidence Indicators
1. REST APIs defined with at least CRUD operations; Kafka or equivalent event backbone named; synchronous vs. asynchronous distinction made; partner integration pattern described at a conceptual level.
2. OpenAPI spec or equivalent contract defined; event schema design with versioning strategy; API gateway with rate limiting and auth; dead-letter queue handling; partner SLA and retry strategy documented; mainframe integration pattern chosen with rationale.
3. Full API lifecycle governance including deprecation policy; event sourcing with idempotency guarantees; choreography vs. orchestration decision with explicit trade-offs; schema registry design; circuit breaker pattern across all external integrations; anti-corruption layer for PolicyMaster with explicit bounded context mapping.

> **Note:** Level 1 is mandatory; Levels 2 & 3 are nice to have.

---

### 3. Security Architecture

#### Requirements
* Zero-trust implementation approach
* Identity and Access Management (IAM) design for internal services, adjusters, and partner APIs
* PII handling and field-level encryption strategy
* Threat model (STRIDE or equivalent) for the claims submission path
* Regulatory compliance mapping (SOX IT General Controls, GDPR-equivalent)

#### Key Questions to Address
* How are service identities managed?
* How is PII isolated and controlled across microservices?
* What are the top three threat vectors and mitigations?

#### Evidence Indicators
1. Zero-trust named and described; OAuth2/OIDC or equivalent for API auth; encryption at rest and in transit addressed; PII handling approach described; SOX IT General Controls acknowledged.
2. Service mesh or equivalent for mTLS between services; RBAC model for adjusters and partner APIs; field-level encryption for claims PII with key management approach; STRIDE threat model for claims submission path; SOX IT General Controls mapping for logical access and audit logging.
3. Zero-trust network segmentation with microsegmentation rationale; secrets management strategy (Azure Key Vault or equivalent) integrated into CI/CD; GDPR erasure strategy in Kafka; SIEM alerting rules for top 3 STRIDE threats; regulatory compliance matrix covering all six markets.

---

### 4. Infrastructure & Cloud Design

#### Requirements
* Azure infrastructure design including network topology (hub-spoke or equivalent)
* Compute choices (AKS, Azure Functions, or other — justify)
* DR architecture meeting RTO ≤ 4 hours and RPO ≤ 1 hour for the claims submission service
* Infrastructure as Code (IaC) approach (Terraform or Bicep)
* High-level FinOps estimate with at least three SKU-level line items

#### Key Questions to Address
* How does the infrastructure support the zero-trust security model?
* What is the Kafka node sizing rationale?
* How is mainframe connectivity handled (ExpressRoute, VPN, or other)?

#### Evidence Indicators
1. Azure chosen and justified; network topology described; Kubernetes (AKS) or equivalent compute justified; DR regions identified with RTO/RPO claims made; IaC approach named.
2. Hub-spoke network topology with rationale; AKS cluster design including node pools and autoscaling; DR architecture with active-passive vs. active-active decision and rationale; Terraform module structure described; FinOps estimate with at least 3 SKU-level line items and Year 3 savings path.
3. Management group hierarchy with policy inheritance; spot/preemptible node pool strategy for non-latency-sensitive workloads; DR failover test plan using a chaos engineering approach; GitOps-based IaC pipeline with drift detection and policy-as-code; FinOps levers including reserved instances and a right-sizing schedule.

> **Note:** Level 1 is mandatory; Levels 2 & 3 are nice to have.

---

### 5. Data Architecture

#### Requirements
* Operational database selection and justification for claims transactional data
* Kafka topic design
* Analytics and reporting layer
* Fraud scoring data pipeline
* 10-year retention strategy (claims data retained for 10 years; immutable audit log)

#### Key Questions to Address
* What is the event sourcing strategy?
* How does it relate to the audit log?
* How is GDPR erasure handled in Kafka?
* What is the data lineage approach?

#### Evidence Indicators
1. Operational database chosen and justified for claims transactional data; Kafka as event backbone acknowledged; analytics layer proposed; fraud scoring data pipeline described at a conceptual level; 10-year retention addressed.
2. Database partitioning or sharding strategy for NFR-02 write throughput; Kafka topic design with key partition decisions; event sourcing pattern and its relationship to the audit log; feature store design for real-time fraud scoring under 300ms; GDPR erasure strategy in Kafka.
3. Data mesh or equivalent for analytics decoupling; real-time and batch pipeline coexistence strategy; data lineage tooling named and integrated; polyglot persistence justified per service with consistency trade-offs articulated; retention tiering with cost and compliance trade-offs.

> **Note:** Level 1 is mandatory; Levels 2 & 3 are nice to have.

---

### 6. Architecture Decision Records (ADRs)

#### Requirements
Submit at least three ADRs using the standard format:
* **Title**
* **Status**
* **Context**
* **Decision**
* **Alternatives Considered**
* **Consequences**

> **Note:** ADR quality is a multiplier on APP and INT domain scores.

#### Suggested ADR Topics
1. Event backbone selection — Kafka vs. Azure Service Bus vs. Azure Event Grid
2. Claims service decomposition — bounded context boundaries
3. Mainframe integration pattern — synchronous adapter vs. event-driven anti-corruption layer

---

### 7. AI Working Journal

#### Requirements
Maintain a running log of your use of AI tools during this assessment. For each significant AI interaction, record:
* What you asked
* What the AI produced
* What you accepted as-is
* What you challenged or modified
* Your reasoning

---

### 8. Business Domain

#### Evidence Indicators
1. Claims lifecycle from FNOL to settlement described; key business stakeholders identified; business value of modernization connected to technical choices.
2. Domain events mapped to business process milestones; partner ecosystem (repairers, legal, regulators) modelled; fraud impact on settlement velocity quantified conceptually; AI Working Journal demonstrates structured thinking.
3. Domain events mapped to business process milestones; partner ecosystem (repairers, legal, regulators) modelled; fraud impact on settlement velocity quantified conceptually; AI Working Journal demonstrates structured thinking.

---

## Glossary

| Term | Definition |
| :--- | :--- |
| **ADR** | Architecture Decision Record — a document capturing a significant architectural decision, its context, alternatives considered, and consequences. |
| **Bounded Context** | A DDD pattern defining the boundary within which a particular domain model applies. |
| **C4 Model** | A framework for visualising software architecture at four levels: System Context, Container, Component, Code. |
| **FNOL** | First Notice of Loss — the initial report made by a policyholder to begin a claim. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable configuration files. |
| **NFR** | Non-Functional Requirement — a system quality attribute such as availability, latency, or security. |
| **P&C** | Property & Casualty — a category of insurance covering property damage and liability. |
| **RPO** | Recovery Point Objective — the maximum acceptable data loss in the event of a system failure. |
| **RTO** | Recovery Time Objective — the maximum acceptable time to restore a system after a failure. |
| **SFIA 9** | Skills Framework for the Information Age, version 9 — the skills benchmark used in this assessment. |
| **STRIDE** | A threat modelling methodology: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege. |
| **Zero-Trust** | A security model that removes implicit trust; every request is authenticated and authorised regardless of network location. |

---

## Recommended Frameworks

1. **C4 Model** (`c4model.com`) — Architecture documentation at four levels
2. **ADR format** — Michael Nygard's Architecture Decision Record template
3. **TOGAF** — Enterprise architecture framework
4. **STRIDE** — Threat modelling methodology
5. **ACORD** — Insurance industry data standards
6. **DORA Metrics** — Delivery performance measurement
7. **OpenAPI / AsyncAPI** — API and event schema specification
8. **12-Factor App** — Application design principles
9. **Azure Well-Architected Framework** — Cloud design guidance