# Design Document: e-Prastav

## Overview

e-Prastav is a governed pre-audit and repair workspace for one existing Detailed_Project_Report (DPR) and one existing Request_For_Proposal (RFP) for the same IT-services procurement. The Minimum_Viable_Product (MVP) ingests the paired documents, preserves immutable source evidence, constructs a Canonical_Project_Model, resolves classification and policy applicability with officer confirmation, separates deterministic checks from semantic AI review, and produces officer-approved redline and clean exports. Guided_Generation_Mode remains Post_MVP and is not exposed as an MVP production capability.

The design treats E_PRASTAV as decision support. Authorized_Officers retain responsibility for procurement classification, policy interpretation, applicability, exceptions, document approval, and readiness for external processing. The system may propose, compare, explain, abstain, and escalate. The system does not autonomously approve, issue, publish, or submit procurement documents.

### Design Goals

1. Preserve every source document, extracted unit, fact, rule, finding, decision, and export as traceable evidence.
2. Make objective checks reproducible and visibly distinct from probabilistic semantic review.
3. Require an authoritative, applicable, versioned source before representing a result as a Compliance_Finding.
4. Keep every AI run inside a least-privilege Governed_Agent_Harness and require independent review of material AI proposals.
5. Make consequential state changes attributable to current, explicit Human_Confirmation.
6. Support Hindi, English, and mixed-language documents without replacing controlling source-language text.
7. Fail closed for authorization, policy authority, evidence, export approval, and uncertain consequential actions while allowing safe partial operation where requirements permit.
8. Keep the MVP deployable and reviewable as a modular monolith, with boundaries that allow later extraction only when measured scale or isolation needs justify it.

### Scope Boundaries

| Boundary | Design treatment |
|---|---|
| MVP | Repair_Mode for an existing paired IT-services DPR and RFP in DOCX or PDF |
| MVP | Ingestion, extraction/OCR, Canonical_Project_Model, officer-confirmed classification and applicability, policy-as-code, deterministic and semantic review, independent AI audit, governed review, overrides, redline, export, and tamper-evident audit history |
| Post_MVP | Guided_Generation_Mode using the same facts, policies, citations, review, and audit controls after separate release approval |
| External systems | Uttarakhand eProcurement and eOffice remain outside E_PRASTAV; MVP uses an officer-led Export_Package handoff and assumes no API |
| Human authority | E_PRASTAV does not interpret unresolved policy authoritatively, approve exceptions, approve documents, issue an RFP, evaluate bids, sanction expenditure, or process payment |
| Deployment | Hosting region, identity provider, model endpoints, key management, signing, retention, and recovery targets remain deployment approval gates |

### Policy and Evidence Caveats

- Central GFR and procurement manuals remain Candidate_Sources until authorized reviewers verify authenticity, effective version, Uttarakhand adoption or applicability, precedence, and project scope.
- GIGW_3_0 and each CERT_In_Obligation apply only when an approved rule and confirmed project facts establish applicability.
- The supplied CAG Dehradun Smart City audit example is bounded, non-normative motivation. It cannot alone establish a procurement Compliance_Finding and must not be generalized statewide.
- The design does not claim zero hallucinations, guaranteed compliance, legal sufficiency, production accuracy, or unverified time savings.
- Controlled_Benchmark results describe only the benchmark version, corpus, labels, and system versions that produced the results.

### Research Basis and Design Implications

The requirements leave technology choices open, so research focused on architecture and security controls rather than deciding policy authority:

- A single deployable application can retain strong logical layers and module boundaries, reducing early operational complexity while preserving encapsulation. This supports the MVP modular-monolith choice described by [Microsoft's web architecture guidance](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures).
- Uploaded files require layered validation. Extension and client-supplied media type checks are insufficient by themselves; signature checks, content inspection, resource limits, malware scanning, least-privilege storage outside the web root, and sandboxed processing are incorporated from the [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html).
- Retrieved and uploaded text is untrusted data, not agent instruction. Tool arguments must be validated outside the model, tool access must be least privilege, model output must remain untrusted, and high-risk actions need application-enforced approval. These controls follow the [OWASP LLM Prompt Injection Prevention guidance](https://cheatsheetseries.owasp.org/cheatsheets/LLM_Prompt_Injection_Prevention_Cheat_Sheet.html).
- Recorded model, prompt, evidence, evaluation, and human-decision context supports lifecycle risk management described by the [NIST Generative AI Profile](https://www.nist.gov/node/1855536). This source informs technical assurance practices; it is not a procurement-policy source.
- Hash inputs need deterministic representation. [RFC 8785 JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785.html) is the baseline candidate for canonical event serialization, subject to an approved cryptographic profile and verified implementation.
- PostgreSQL row-level security can add default-deny row filtering, but privileged roles may bypass it. The design therefore uses [PostgreSQL row security](https://www.postgresql.org/docs/current/ddl-rowsecurity.html) only as defense in depth behind application authorization and restricted database roles.
- Traces, metrics, and logs are separate operational signals under [OpenTelemetry](https://opentelemetry.io/docs/concepts/signals/), while [W3C Trace Context](https://www.w3.org/TR/trace-context/) provides interoperable request correlation. Neither signal replaces Audit_History.
- Unicode normalization enables consistent comparison of canonically equivalent text, but source text must remain unchanged. The design uses the principles in [Unicode Standard Annex #15](https://unicode.org/reports/tr15/) for derived comparison forms only.

Content from these sources is rephrased for compliance with licensing restrictions.

### Technology Baseline

The implementation baseline is a TypeScript monorepo with a browser web application, a Node.js API and background-job host, reusable domain packages, PostgreSQL for transactional records, and approved object storage for immutable documents and generated artifacts. The baseline does not select a cloud provider. OCR, malware scanning, identity, key management, model inference, and immutable checkpoint storage are ports with deployment-approved adapters. A deployment may use local or managed adapters only after data-sovereignty and security approval.

The baseline is a design decision, not a claim that a specific library already satisfies document fidelity, security, accessibility, or government deployment requirements. Library and provider selections require architecture, security, licensing, and benchmark validation.

## Architecture

### Architectural Style: Modular Monolith for MVP

The MVP uses one backend application boundary divided into explicit domain modules and reusable packages. The API and background-job entry points are built from the same versioned release and share one transactional database. The web application is a separate presentation artifact but contains no policy, approval, or agent authority.

A modular monolith is preferred because:

- document, policy, review, approval, override, export, and audit transitions need strong transactional consistency;
- a small MVP team can change contracts and policy models without coordinating independently deployed services;
- a shared release simplifies version evidence for a government pilot;
- one transactional outbox can couple state transitions to audit and job publication without distributed transactions;
- module interfaces and package boundaries still permit isolated testing and future extraction;
- current requirements provide no measured throughput, availability, or independent-scaling evidence that justifies microservices.

The design rejects an unstructured monolith. Modules own their tables, commands, queries, and events. Cross-module access occurs through application services and versioned contracts, not direct table reads. Static dependency checks prevent circular imports and keep domain packages independent from UI and infrastructure adapters.

Extraction or model workloads may run in sandboxed worker processes for security and resource isolation while remaining part of the same application release and logical monolith. This is process isolation, not a separately owned microservice architecture.

### Current-State Context

The requirements establish only that officers have existing DPR/RFP files, external government systems retain their established authority, and several policy, identity, hosting, and handoff details remain unvalidated. The diagram deliberately avoids inventing a detailed departmental workflow.

```mermaid
flowchart LR
    DO["Department Officer"] --> DPR["Existing DPR"]
    DO --> RFP["Existing RFP"]
    DPR --> REVIEW["Officer-led comparison and review"]
    RFP --> REVIEW
    PS["Candidate policy and evidence sources"] --> REVIEW
    REVIEW --> HANDOFF["Existing officer-led handoff"]
    HANDOFF --> EP["Uttarakhand eProcurement\nexternal authority"]
    HANDOFF --> EO["eOffice\nexternal authority"]
    GAPS["Unvalidated policy hierarchy, templates,\nidentity, signing, retention, and integrations"] -. "domain-validation gates" .-> REVIEW
```

### Target-State Context

```mermaid
flowchart LR
    OFFICER["Authorized Officer"] --> WEB["e-Prastav Web"]
    WEB --> WS["Governed Project Workspace"]
    DPR["DPR DOCX/PDF"] --> WS
    RFP["RFP DOCX/PDF"] --> WS
    POLICY["Approved versioned Policy Packs"] --> WS
    WS --> CHECKS["Deterministic Checks"]
    WS --> SEM["Semantic Review\nthrough governed harness"]
    CHECKS --> REVIEW["Evidence-linked human review"]
    SEM --> REVIEW
    REVIEW --> EXPORT["Redline and Clean Export Package"]
    EXPORT --> OFFICER
    OFFICER --> MANUAL["Officer-led external processing"]
    MANUAL --> EP["eProcurement"]
    MANUAL --> EO["eOffice"]
    WS --> AUDIT["Hash-chained Audit History"]
    REVIEW --> AUDIT
    EXPORT --> AUDIT
```

### System Context Diagram

```mermaid
flowchart TB
    subgraph PEOPLE["Government users"]
        DEPT["Department Officer"]
        PROC["Procurement Reviewer"]
        POLADM["Policy Administrator"]
        AUD["Auditor"]
        SYSADM["System Administrator"]
    end

    subgraph EPRASTAV["E_PRASTAV system boundary"]
        WEBAPP["Web application"]
        MODMONO["API and job modular monolith"]
        DB["Transactional data store"]
        OBJ["Immutable object storage"]
        LEDGER["Audit ledger and checkpoints"]
    end

    IDP["Approved identity provider\nconfiguration gated"]
    MODEL["Approved model endpoint\noptional and policy gated"]
    OCR["Approved OCR and malware adapters\ninside approved processing boundary"]
    SOURCES["Candidate and authoritative\npolicy source intake"]
    EPROC["Uttarakhand eProcurement\nno assumed API"]
    EOFFICE["eOffice\nno assumed API"]

    DEPT --> WEBAPP
    PROC --> WEBAPP
    POLADM --> WEBAPP
    AUD --> WEBAPP
    SYSADM --> WEBAPP
    WEBAPP --> MODMONO
    MODMONO --> DB
    MODMONO --> OBJ
    MODMONO --> LEDGER
    IDP --> WEBAPP
    MODMONO --> MODEL
    MODMONO --> OCR
    SOURCES --> MODMONO
    MODMONO -->|"downloadable Export Package"| DEPT
    DEPT -. "officer-led handoff" .-> EPROC
    DEPT -. "officer-led handoff" .-> EOFFICE
```

### Component Diagram

```mermaid
flowchart TB
    subgraph CLIENT["apps/web"]
        UI["Workspace and review UI"]
        VIEWER["Evidence and citation viewer"]
        REDLINEUI["Redline, confirmation, and export UI"]
    end

    subgraph API["apps/api modular monolith"]
        AUTH["Identity, RBAC, and scope module"]
        WORKSPACE["Workspace module"]
        INGEST["Ingestion and quarantine module"]
        REVIEWMOD["Review orchestration module"]
        HUMAN["Disposition, confirmation, approval, and override module"]
        EXPORTMOD["Export module"]
        OBS["Operations and evaluation module"]
        OUTBOX["Transactional jobs and outbox"]
    end

    subgraph PACKAGES["Reusable packages"]
        CONTRACTS["shared-contracts"]
        DOCENG["document-engine"]
        CANON["canonical-model"]
        POLICYENG["policy-engine"]
        HARNESS["agent-harness"]
        AUDITLEDGER["audit-ledger"]
    end

    subgraph HARNESSDETAIL["Governed Agent Harness"]
        ORCH["Orchestrator"]
        DRAFT["Drafting Agent"]
        AUDITAGENT["Independent Audit Agent"]
        GATEWAY["Model Gateway"]
        TOOLS["Tool and Permission Registry"]
        VALIDATOR["Structured Output Validator"]
        REGISTRY["Prompt and Model Registry"]
        RUNLEDGER["Run Ledger"]
        ABSTAIN["Abstention and Escalation Router"]
    end

    UI --> AUTH
    VIEWER --> AUTH
    REDLINEUI --> AUTH
    AUTH --> WORKSPACE
    WORKSPACE --> INGEST
    WORKSPACE --> REVIEWMOD
    REVIEWMOD --> HUMAN
    HUMAN --> EXPORTMOD
    API --> CONTRACTS
    INGEST --> DOCENG
    REVIEWMOD --> CANON
    REVIEWMOD --> POLICYENG
    REVIEWMOD --> HARNESS
    EXPORTMOD --> DOCENG
    API --> AUDITLEDGER
    API --> OUTBOX
    API --> OBS
    HARNESS --> ORCH
    ORCH --> DRAFT
    ORCH --> AUDITAGENT
    DRAFT --> GATEWAY
    AUDITAGENT --> GATEWAY
    ORCH --> TOOLS
    ORCH --> VALIDATOR
    ORCH --> REGISTRY
    ORCH --> RUNLEDGER
    VALIDATOR --> ABSTAIN
```

### Trust-Boundary Diagram

```mermaid
flowchart LR
    subgraph T0["Untrusted or external input"]
        BROWSER["User browser"]
        FILES["Uploaded DOCX/PDF"]
        POLFILES["Candidate policy files"]
        EXTCONTENT["Document text, images, links, and embedded instructions"]
    end

    subgraph T1["Authenticated application boundary"]
        EDGE["TLS endpoint, request limits, authentication"]
        AUTHZ["RBAC, department and workspace authorization"]
        COMMANDS["Validated commands and confirmations"]
    end

    subgraph T2["Isolated content-processing boundary"]
        QUAR["Quarantine"]
        SCAN["Type, structure, malware, and resource validation"]
        PARSE["Sandboxed extraction and OCR"]
    end

    subgraph T3["Trusted domain and evidence boundary"]
        DOMAIN["Canonical, policy, review, and approval services"]
        DATA["Database with defense-in-depth row isolation"]
        STORE["Encrypted object storage"]
        LEDGER["Append-only audit ledger"]
    end

    subgraph T4["Approved AI processing boundary"]
        MGW["Model Gateway"]
        ENDPOINT["Approved model endpoint"]
    end

    subgraph T5["External government process boundary"]
        DOWNLOAD["Officer-controlled download"]
        EPROC2["eProcurement"]
        EOFFICE2["eOffice"]
    end

    BROWSER --> EDGE --> AUTHZ --> COMMANDS --> DOMAIN
    FILES --> QUAR --> SCAN --> PARSE --> DOMAIN
    POLFILES --> QUAR
    EXTCONTENT --> PARSE
    DOMAIN --> DATA
    DOMAIN --> STORE
    DOMAIN --> LEDGER
    DOMAIN --> MGW --> ENDPOINT
    ENDPOINT -->|"structured proposal only"| MGW --> DOMAIN
    DOMAIN --> DOWNLOAD
    DOWNLOAD -. "manual handoff" .-> EPROC2
    DOWNLOAD -. "manual handoff" .-> EOFFICE2
```

Trust transitions apply these rules:

- T0 content never becomes control instruction. Extraction marks content origin and trust class.
- T1 authenticates and authorizes every protected action. UI visibility is not an authorization control.
- T2 has no general network access, no execution of macros or embedded code, bounded CPU/memory/time, and write access only to quarantine outputs.
- T3 alone may change authoritative project state. Agents return proposals through validated contracts and have no direct write path.
- T4 receives only the approved, minimized content subset and cannot invoke arbitrary tools or choose a new endpoint.
- T5 is a download boundary, not an integration. E_PRASTAV records internal readiness but cannot assert an external transaction.

### Repair Workflow Diagram

```mermaid
flowchart TD
    START["Create scoped Project Workspace"] --> UPLOAD["Upload one DPR and one RFP"]
    UPLOAD --> IMMUTABLE["Write immutable Source Copies and hashes"]
    IMMUTABLE --> QUARANTINE["Quarantine and validate files"]
    QUARANTINE -->|"invalid, malicious, or unsupported"| FAILFILE["Reject or mark incomplete; audit and escalate"]
    QUARANTINE -->|"accepted"| EXTRACT["Extract structure, text, tables, images, and locators"]
    EXTRACT --> OCRQ{"OCR required?"}
    OCRQ -->|"yes"| OCRSTEP["Sandboxed OCR with page-region provenance"]
    OCRQ -->|"no"| MAP["Create Extraction Records"]
    OCRSTEP --> MAP
    MAP --> QUALITY{"Required content available?"}
    QUALITY -->|"no"| PARTIAL["Mark dependent review incomplete; abstain and escalate"]
    QUALITY -->|"yes"| CPM["Build Canonical Project Model"]
    PARTIAL --> CPM
    CPM --> CLASS["Propose classification with evidence"]
    CLASS --> CLASSCONF["Procurement Reviewer confirms or leaves unresolved"]
    CLASSCONF --> APP["Resolve each rule as Applicable, Not Applicable, or Uncertain"]
    APP --> DET["Run deterministic checks"]
    APP --> SEM["Run governed semantic review"]
    SEM --> INDAUDIT["Independent Audit Agent reviews material proposals"]
    DET --> FINDINGS["Build cited results, abstentions, and escalations"]
    INDAUDIT --> FINDINGS
    FINDINGS --> HUMANREVIEW["Authorized Officer disposition"]
    HUMANREVIEW --> REDLINE["Create accepted-change Redline and proposed Clean Copy"]
    REDLINE --> GATES{"Approvals, applicability, and blocking findings resolved?"}
    GATES -->|"no"| DRAFTEXPORT["Draft-only export or blocked export with reasons"]
    GATES -->|"yes"| CONFIRM["Fresh consequential-action confirmation"]
    CONFIRM --> EXPORT["Generate DOCX/PDF Export Package and manifest"]
    EXPORT --> HANDOFF2["Officer-led handoff outside E_PRASTAV"]
    AUDIT2["Append hash-chained Audit Event"]
    START -.-> AUDIT2
    UPLOAD -.-> AUDIT2
    EXTRACT -.-> AUDIT2
    CLASSCONF -.-> AUDIT2
    APP -.-> AUDIT2
    DET -.-> AUDIT2
    SEM -.-> AUDIT2
    HUMANREVIEW -.-> AUDIT2
    CONFIRM -.-> AUDIT2
    EXPORT -.-> AUDIT2
```

### Policy Lifecycle Diagram

```mermaid
stateDiagram-v2
    [*] --> Candidate
    Candidate --> ProvenanceReview: register source and retained copy
    ProvenanceReview --> Candidate: authority, rights, version, or scope unresolved
    ProvenanceReview --> Authoritative: authorized approval recorded
    Authoritative --> RuleMapping: map exact provisions and applicability
    RuleMapping --> TechnicalValidation: validate schema and execution type
    TechnicalValidation --> ApprovalReview: deterministic tests and semantic guidance review
    ApprovalReview --> RuleMapping: revision requested
    ApprovalReview --> ApprovedVersion: configured approver confirms
    ApprovedVersion --> Active: effective period and scope permit activation
    Active --> Superseded: approved replacement version
    Active --> Retired: authorized retirement
    Superseded --> [*]
    Retired --> [*]

    state Active {
        [*] --> ResolveApplicability
        ResolveApplicability --> Applicable
        ResolveApplicability --> NotApplicable
        ResolveApplicability --> Uncertain
        Uncertain --> Escalated
    }
```

A source approval and a rule activation are distinct. An Authoritative_Source may contain provisions that are Not_Applicable to a project. A source that remains Candidate cannot support a Compliance_Finding. Approved versions are immutable; amendments create a new version with a supersession link.

### Deployment and Persistence View

The logical monolith uses these persistence classes:

| Store | Contents | Required controls |
|---|---|---|
| PostgreSQL | Workspaces, memberships, facts, policy metadata, decisions, findings, jobs, manifests, and audit event metadata | Encryption, least-privilege roles, row isolation, backups, point-in-time recovery, schema migration control |
| Approved object storage | Source copies, retained policy-source copies, extraction artifacts, redlines, clean copies, benchmark fixtures, and signed audit checkpoints | Content-addressed keys, versioning or object lock where approved, encryption, no public access, scoped retrieval, retention/legal hold |
| Search index, optional | Derived searchable text and embeddings after approval | Rebuildable from authoritative records, workspace isolation, no independent source of truth, same residency controls |
| Secrets manager | Database, object-store, signing, model, OCR, and identity integration credentials | Workload identity where available, rotation, expiry, access audit, no repository or telemetry storage |
| Operational telemetry backend | Privacy-safe traces, metrics, and technical logs | Separate from Audit_History, retention and access limits, no source content by default |

A transactional outbox records domain events and pending jobs in the same database transaction as the state change. A worker claims jobs with bounded leases. Completion writes one logical transition, an Audit_Event, and any follow-up jobs atomically. This supports idempotency and recovery without introducing a message broker for the MVP.

### External Boundaries

- E_PRASTAV exposes no eProcurement or eOffice connector in the MVP.
- The UI must not show “submitted,” “published,” “moved in eOffice,” “sanctioned,” or “issued” based only on internal export readiness.
- An Export_Package can be downloaded by an Authorized_Officer and manually handed off.
- Future external adapters require verified endpoint ownership, credentials, permissions, transaction semantics, security review, sandbox validation, reconciliation behavior, and separate approved requirements.
- Candidate policy sources enter through governed source intake. Runtime web browsing by an agent is not an approved policy-source mechanism.

### Repository and Folder Structure

The formal spec remains under `.kiro/specs/e-prastav`. Product code and supporting material will live under `e-prastav`. The following is the exact initial structure for implementation tasks to create; this design phase does not create these directories.

```text
.kiro/
└── specs/
    └── e-prastav/
        ├── .config.kiro
        ├── requirements.md
        └── design.md

e-prastav/
├── README.md
├── package.json
├── pnpm-workspace.yaml
├── tsconfig.base.json
├── docs/
│   ├── 00-command-center/
│   │   ├── README.md
│   │   ├── decision-log.md
│   │   ├── validation-gates.md
│   │   └── release-boundaries.md
│   ├── 01-product/
│   │   ├── README.md
│   │   ├── product-brief.md
│   │   ├── personas-and-responsibilities.md
│   │   └── workflow-notes.md
│   ├── 02-domain/
│   │   ├── README.md
│   │   ├── procurement-glossary.md
│   │   ├── canonical-fact-catalog.md
│   │   └── document-classification-notes.md
│   ├── 03-policy/
│   │   ├── README.md
│   │   ├── source-governance.md
│   │   ├── applicability-method.md
│   │   └── override-governance.md
│   ├── 04-architecture/
│   │   ├── README.md
│   │   ├── architecture-decisions.md
│   │   ├── data-dictionary.md
│   │   └── api-catalog.md
│   ├── 05-security-and-operations/
│   │   ├── README.md
│   │   ├── threat-model.md
│   │   ├── data-handling.md
│   │   ├── audit-and-retention.md
│   │   └── recovery-runbook.md
│   └── 06-evaluation/
│       ├── README.md
│       ├── benchmark-governance.md
│       ├── metric-definitions.md
│       └── release-evidence-template.md
├── research/
│   ├── README.md
│   ├── source-register/
│   ├── policy-notes/
│   ├── domain-interviews/
│   └── architecture-spikes/
├── data/
│   ├── README.md
│   ├── schemas/
│   ├── synthetic/
│   ├── fixtures/
│   │   ├── docx/
│   │   ├── pdf/
│   │   └── bilingual/
│   └── benchmarks/
│       ├── manifests/
│       ├── expected-results/
│       └── rights-and-approvals/
├── policy-packs/
│   ├── README.md
│   ├── schemas/
│   ├── candidates/
│   ├── approved/
│   └── fixtures/
├── apps/
│   ├── web/
│   │   ├── README.md
│   │   └── src/
│   │       ├── app/
│   │       ├── components/
│   │       ├── features/
│   │       ├── i18n/
│   │       └── lib/
│   └── api/
│       ├── README.md
│       └── src/
│           ├── bootstrap/
│           ├── modules/
│           ├── adapters/
│           └── jobs/
├── packages/
│   ├── shared-contracts/
│   │   ├── README.md
│   │   └── src/
│   ├── agent-harness/
│   │   ├── README.md
│   │   └── src/
│   ├── document-engine/
│   │   ├── README.md
│   │   └── src/
│   ├── canonical-model/
│   │   ├── README.md
│   │   └── src/
│   ├── policy-engine/
│   │   ├── README.md
│   │   └── src/
│   └── audit-ledger/
│       ├── README.md
│       └── src/
└── tests/
    ├── README.md
    ├── unit/
    ├── property/
    ├── contract/
    ├── integration/
    ├── end-to-end/
    ├── fidelity/
    ├── security/
    ├── red-team/
    ├── evaluation/
    └── fixtures/
```

#### Directory Roles and Initial Contents

| Directory | Role | Initial contents and constraints |
|---|---|---|
| `.kiro/specs/e-prastav` | Formal Kiro requirements-first specification | Existing config and requirements plus this design; tasks are added only in a later phase |
| `docs/00-command-center` | Single navigation and governance entry point | Decision log, unresolved validation gates, release boundary, links to authoritative spec; no duplicated normative requirements |
| `docs/01-product` | Product framing and human workflows | Product brief, personas, responsibilities, and workflow notes aligned to Repair_Mode |
| `docs/02-domain` | Shared procurement and project vocabulary | Glossary, fact catalog, classification notes; unknowns remain explicitly unapproved |
| `docs/03-policy` | Policy research governance | Source approval process, applicability method, and override governance; no Candidate_Source is mislabeled authoritative |
| `docs/04-architecture` | Maintainable technical explanations | Architecture decisions, generated or curated data dictionary, API catalog, diagrams |
| `docs/05-security-and-operations` | Security, privacy, records, and service operations | Threat model, data-handling profile, audit/retention decisions, recovery runbook; deployment-specific controls stay gated |
| `docs/06-evaluation` | Benchmark and release evidence | Benchmark governance, metric definitions, and a release evidence template with version dimensions |
| `research` | Non-normative working research | Source metadata, interview notes, and spikes. Each item records author, date, provenance, status, and review need. Sensitive or rights-restricted source files do not enter Git |
| `data/schemas` | Data exchange and fixture schemas | Versioned schemas mirrored from shared contracts for benchmark validation |
| `data/synthetic` | Safe generated examples | Synthetic, non-production content only, labeled as synthetic |
| `data/fixtures` | Small rights-cleared test inputs | DOCX, PDF, and bilingual fixtures with manifests and expected structural properties |
| `data/benchmarks` | Controlled_Benchmark metadata | Versioned manifests, expert-approved expected results, source rights, and approval records; real sensitive documents remain in approved storage |
| `policy-packs/schemas` | Policy-as-code validation contracts | Source, pack, rule, applicability, deterministic rule, semantic guidance, and override schemas |
| `policy-packs/candidates` | Unapproved examples and work in progress | Candidate metadata and mappings with visible non-authoritative status |
| `policy-packs/approved` | Immutable approved pack artifacts | Content-addressed, versioned pack manifests and signatures or approvals; changes create a new version |
| `policy-packs/fixtures` | Policy-engine tests | Synthetic rules for applicability, conflict, date, threshold, and override tests |
| `apps/web` | Browser presentation | Routes, reusable components, feature modules, Hindi/English labels, and API client; no direct database/model access or authorization decisions |
| `apps/api` | Modular-monolith host | Bootstrap/composition, domain modules, infrastructure adapters, and durable job handlers from one release |
| `packages/shared-contracts` | Versioned boundary contracts | Identifiers, enums, command/query schemas, event schemas, API DTO schemas, and compatibility rules; contains no persistence or UI logic |
| `packages/agent-harness` | Governed AI execution | Orchestration, context manifests, tool policy, model/prompt registry ports, output validation, run recording, abstention/escalation routing |
| `packages/document-engine` | Document evidence and rendering | Quarantine contracts, extractors, OCR adapter, structural mapping, locators, redline model, DOCX/PDF render adapters, fidelity checks |
| `packages/canonical-model` | Project facts and comparisons | Typed facts, candidates, conflicts, confirmations, project structures, and cross-document comparison logic |
| `packages/policy-engine` | Policy lifecycle and execution | Source/pack versions, provenance, applicability resolver, deterministic rule evaluator, semantic guidance selection, override policy |
| `packages/audit-ledger` | Tamper-evident event recording | Event canonicalization, hash chaining, checkpoint signing port, verification, correction-link rules, scoped audit export |
| `tests` | Central categorized automated tests | Separate suites for logic, properties, contracts, adapters, workflows, fidelity, security, adversarial AI behavior, and controlled evaluation |

Repository rules:

- No secrets, production procurement files, unapproved personal data, model transcripts, or rights-restricted policy copies are committed.
- Every benchmark or fixture has a manifest stating origin, rights, sensitivity, hash, expected result, and approval status.
- Package public interfaces are imported through package entry points. Applications do not import another package’s internal paths.
- `apps/api` modules may depend on reusable packages and shared contracts; packages do not depend on applications.
- Policy pack artifacts are data, not executable plugins. Rule interpreters are allowlisted application code.

## Components and Interfaces

### Backend Domain Modules

| Module | Responsibilities | Owned state | Prohibited responsibilities |
|---|---|---|---|
| Identity and Access | Resolve authenticated principal, roles, department/workspace scope, assurance level, and separation-of-duties policy | Role/scope assignments and authorization decisions | Cannot infer policy or document approval authority from a technical administrator role |
| Workspace | Create and lifecycle-manage Project_Workspaces and data classifications | Workspace metadata, memberships, release mode, current state | Cannot expose cross-workspace data |
| Ingestion | Upload, quarantine, validate, hash, store, and initiate extraction | Upload sessions, source-document versions, scan state | Cannot execute embedded content or send files to an unapproved service |
| Document Processing | Extract/OCR Content_Units, Source_Locators, and structural fidelity metadata | Extraction runs and records | Cannot label unavailable content as successfully extracted |
| Canonical Model | Build typed project facts, candidates, conflicts, confirmations, and paired-document links | Canonical models, facts, conflict/confirmation history | Cannot silently choose between differing source values |
| Classification | Propose and record officer-confirmed category | Proposals and decisions | Cannot activate category-specific findings without confirmation |
| Policy Governance | Register sources, versions, packs, rules, approvals, supersession, and override policy | Policy source and immutable rule versions | Cannot promote a Candidate_Source without authorized approval |
| Applicability | Resolve Applicable, Not_Applicable, or Uncertain using confirmed facts and pinned rule versions | Applicability decisions and bases | Cannot convert missing evidence into Applicable |
| Deterministic Review | Run arithmetic, unit, date, required-field, exact-reference, and cross-document rules | Check runs and reproducible result details | Cannot use generative inference |
| Semantic Review | Build approved context and invoke the Governed_Agent_Harness | Semantic review requests and proposal references | Cannot write authoritative facts, findings, approvals, or documents directly |
| Findings | Enforce finding/citation invariants and present result types | Findings, citations, abstentions, escalations | Cannot create a Compliance_Finding with incomplete authority or applicability data |
| Human Decisions | Record dispositions, confirmations, approvals, and responsibility statements | Immutable decision records and current projections | Cannot reuse stale confirmation after content/policy changes |
| Override | Enforce rule-specific exception workflow | Requests, approvals, active/inactive status | Cannot override a prohibited rule or collapse the original finding |
| Export | Render redline/clean artifacts and manifest after gates | Export requests, artifacts, manifests | Cannot mark draft/unapproved output approval-bearing |
| Audit | Append, checkpoint, verify, correct by linked event, and export Audit_History | Audit events and verification records | Cannot update or delete prior audit events through application APIs |
| Operations and Evaluation | Privacy-safe telemetry, incidents, benchmark runs, and release evidence | Operation/evaluation metadata | Cannot treat telemetry as Audit_History or benchmark metrics as production claims |

### Governed Agent Harness

The harness is a control plane for AI execution, not a general autonomous-agent framework.

| Component | Design contract |
|---|---|
| Orchestrator | Accepts a typed review task, resolves approved context, creates an Agent_Run, sequences model/tool steps, enforces budgets and deadlines, and returns a proposal, Abstention, or Escalation. It cannot bypass application authorization or write authoritative state |
| Drafting Agent | Produces source-grounded concerns or replacement text. Every material assertion must reference a confirmed Canonical_Fact, an Authoritative_Source, or an explicitly labeled open assumption |
| Independent Audit Agent | Runs separately after a material Drafting_Agent proposal. It receives the proposal, cited evidence, applicable rules, and task contract, but not privileged hidden reasoning. It records agreement, disagreement, missing evidence, and unsupported assertions independently |
| Model Gateway | The only model-endpoint adapter. It verifies endpoint approval, region, data-use and retention terms, workspace classification, minimization policy, model allowlist, and request budget before transmission |
| Tool and Permission Registry | Maps task type, agent role, workspace, data classification, and Policy_Version to an allowlisted set of read-only tools and parameter constraints. Tool authorization executes outside the model |
| Structured Output Validator | Validates schema, identifiers, locator existence, citation completeness, assertion support, size limits, forbidden state transitions, and unsafe rendered content. Invalid output cannot become a finding or proposed edit |
| Prompt and Model Registry | Stores immutable Prompt_Template and Model_Version metadata, approval status, effective period, checksum, and supported tasks. A run pins exact versions |
| Run Ledger | Records run ID, parent run, task, approved input references, minimized context manifest, model/prompt/policy versions, tool calls, token/cost metadata where permitted, output hash, status, timestamps, and correlation ID |
| Abstention and Escalation Router | Converts missing evidence, uncertain applicability, invalid output, unsupported assertions, tool denial, model failure, or audit disagreement into typed Abstention and Escalation records with required human action |

Agent execution sequence:

1. The calling module authorizes the user and task and creates an immutable task input manifest.
2. The orchestrator resolves only pinned, approved facts, rules, evidence spans, and tools.
3. The model gateway approves or blocks the endpoint and minimized context.
4. Tool requests are treated as proposals; the registry reauthorizes every request and validates parameters.
5. The structured-output validator rejects unsupported identifiers, citations, or state-changing instructions.
6. A material Drafting_Agent proposal triggers a separate Audit_Agent run.
7. Agreement does not approve the proposal. Disagreement or incomplete audit blocks approval-ready status and creates an Escalation.
8. An Authorized_Officer reviews the visible evidence and records a disposition through the Human Decisions module.

Agents have no general web browsing, shell, direct database mutation, arbitrary network, export, approval, or issuance tool. Retrieval tools return scoped evidence with trust metadata. Model output is escaped for UI rendering and never executed.

### Document Engine

The document-engine exposes ports for:

- file validation and malware verdicts;
- DOCX structural extraction, including paragraphs, headings, tables, headers, footers, footnotes, relationships, and embedded-object inventory;
- PDF text, layout, page-region, and image extraction;
- OCR for image-only regions with confidence and engine-version metadata;
- stable Source_Locator generation tied to source hash and extraction version;
- redline operations against immutable source units;
- DOCX and PDF rendering;
- fidelity comparison against benchmark-defined normalized content and structure.

Extraction never overwrites source bytes. OCR text is a derived Content_Unit with page geometry, confidence, language hints, and a link to the page image. Unsupported objects remain inventoried and can block a Clean_Copy when fidelity cannot be preserved.

### Canonical Project Model

The canonical-model package defines a typed fact graph rather than a flattened “best value” record. A Canonical_Fact owns zero or more source candidates, an optional officer-confirmed value, and zero or more conflicts. Confirmed values do not delete candidate values.

Core fact families include:

- project identity, department, purpose, scope, locations, and procurement value;
- budgets and budget lines with currency, units, taxes, contingencies, and formulas;
- timeline, dates, milestones, dependencies, and completion criteria;
- deliverables and acceptance evidence;
- payment terms linked to milestones or deliverables;
- service levels, measurement windows, credits, remedies, and penalties;
- bidder eligibility and technical requirements;
- evaluation criteria, weights, thresholds, formulas, and tie handling;
- Document_Classification and classification evidence;
- applicability facts such as jurisdiction, department, category, value band, project characteristics, relevant dates, digital-interface scope, and regulated-system indicators.

Facts carry data type, original lexical value, normalized value, unit, language, provenance, extraction method, confidence where applicable, confirmation status, and version history. Confidence never substitutes for Human_Confirmation.

### Policy-as-Code Model

Policy-as-code uses data validated against a closed schema. Policy packs cannot load executable scripts.

#### Source States

| State | Meaning | Permitted use |
|---|---|---|
| Candidate | Authority, authenticity, effective version, rights, jurisdiction, precedence, or applicability is not fully approved | Research, mapping, and clearly labeled risk examples only |
| Authoritative | Required provenance and source approval are recorded | May support rules, subject to project-specific applicability |
| Superseded | A later approved source version exists | Historical reproducibility; active use only when project date and policy decision require it |
| Retired | Authorized removal from prospective use | Historical display only |

#### Immutable Versioning

A Policy_Pack_Version contains its own hash, source-version references, rule-version references, jurisdiction, department/category/value/project scopes, effective period, approval record, and supersession link. An approved version is immutable. Any content, mapping, applicability, severity, execution type, or override-policy change creates a new version.

A review pins all pack and rule versions at start. Reopening a historical review uses the pinned versions. A later version may trigger a new review but cannot rewrite the historical result.

#### Rule Execution Types

| Type | Behavior |
|---|---|
| Deterministic | Executes a closed, versioned operator such as required field, arithmetic equality, range, date order, unit compatibility, exact reference, or cross-document comparison |
| Semantic | Supplies approved guidance, evidence requirements, examples, and output schema to Semantic_Review; result remains an AI proposal |
| Human interpretation required | Creates a review question and presents exact source provisions and project evidence; no automated compliance verdict is allowed |

#### Applicability Resolver

For each considered rule, the resolver records:

1. pinned rule and source versions;
2. every required Applicability_Fact and its confirmation status;
3. jurisdiction, department, classification, value, characteristics, and relevant dates;
4. the expression result and each evaluated operand;
5. Applicable, Not_Applicable, or Uncertain;
6. source provisions, threshold/effective-period evidence, and officer rationale where applicable;
7. resolver version and timestamp.

Missing or unconfirmed required facts yield Uncertain, not false. Conflicting approved sources create an Escalation unless an approved precedence rule resolves the conflict. Central GFR/manual rules cannot become Applicable merely because a project is in India; Uttarakhand applicability must be approved. CAG evidence is tagged non-normative and is excluded from the set of sole normative supports.

### Human Confirmation and Consequential Actions

A consequential-action confirmation binds:

- actor identity, role, department/workspace scope, and authentication assurance;
- action type and human-readable consequence;
- target object ID and version;
- hashes of affected content, findings, policy versions, and export manifest draft;
- unresolved and overridden items shown to the officer;
- responsibility statement version;
- confirmation time, expiry, and single-use nonce.

Any change to bound content, policy/applicability state, blocking findings, override state, or actor scope invalidates the confirmation. The application reauthorizes immediately before commit. AI-generated approval recommendations are advisory and cannot create this confirmation.

### API Style and Conventions

The web application uses versioned HTTPS JSON APIs under `/api/v1`. Binary upload and download use short-lived, workspace-scoped transfer grants or bounded multipart requests, depending on the approved storage adapter. Binary access is never public.

Command conventions:

- `Authorization` carries an approved authenticated context; the API independently resolves roles and scopes.
- `X-Correlation-Id` is accepted only in a valid bounded format or generated by the server.
- `Idempotency-Key` is required for uploads, run starts, dispositions, confirmations, overrides, approvals, and exports.
- `If-Match` or an explicit expected object version is required for decisions that can become stale.
- The idempotency scope is actor, workspace, route, and key. Reuse with a different request hash returns a conflict.
- Successful replay returns the original logical result and does not duplicate an Audit_Event or side effect.
- Errors use stable codes, safe messages, correlation IDs, and field-level details without source content or secrets.
- Paginated queries use opaque cursors and enforce scope before filtering.
- All timestamps are UTC instants; displayed local time is a presentation concern.

#### Primary API Surface

| Method and path | Purpose | Authorization and state gate |
|---|---|---|
| `POST /api/v1/workspaces` | Create a classified Project_Workspace | Authorized department role; approved processing environment must exist before upload |
| `POST /api/v1/workspaces/{workspaceId}/documents` | Register and transfer a DPR or RFP | Department_Officer in workspace; file/type/size limits; idempotent |
| `POST /api/v1/workspaces/{workspaceId}/extraction-runs` | Start extraction/OCR | Authorized role; both source references known; duplicate active run rejected or replayed |
| `GET /api/v1/workspaces/{workspaceId}/content-units` | Retrieve scoped extracted evidence | Authorized workspace reader; source content access policy enforced |
| `GET /api/v1/workspaces/{workspaceId}/canonical-model` | Retrieve facts, candidates, conflicts, and confirmations | Authorized workspace reader |
| `POST /api/v1/workspaces/{workspaceId}/facts/{factId}/confirmations` | Confirm a fact candidate or entered value | Authorized_Officer; current object version and evidence shown |
| `POST /api/v1/workspaces/{workspaceId}/classification-decisions` | Confirm or leave classification unresolved | Procurement_Reviewer; evidence and rationale required |
| `POST /api/v1/workspaces/{workspaceId}/applicability-runs` | Resolve pinned policy rules | Authorized reviewer; confirmed classification when category-dependent |
| `POST /api/v1/workspaces/{workspaceId}/review-runs` | Start deterministic and/or semantic review | Authorized reviewer; pinned inputs, policy, model availability, and data policy checked |
| `GET /api/v1/workspaces/{workspaceId}/findings` | Query findings, abstentions, and escalations | Authorized workspace reader; no cross-scope inference through counts |
| `POST /api/v1/workspaces/{workspaceId}/findings/{findingId}/dispositions` | Accept, reject, request revision, or escalate | Role-specific disposition; expected version; rationale rules |
| `POST /api/v1/workspaces/{workspaceId}/overrides` | Request a rule-governed override | Authorized role; rule permits override; evidence and validity required |
| `POST /api/v1/workspaces/{workspaceId}/overrides/{overrideId}/approvals` | Add a distinct override approval | Required configured role; separation of duties enforced |
| `POST /api/v1/workspaces/{workspaceId}/document-approvals` | Approve a document state | Authorized_Officer; no unresolved blocking gate; fresh confirmation |
| `POST /api/v1/workspaces/{workspaceId}/exports` | Request Redline/Clean DOCX/PDF package | Authorized_Officer; fresh confirmation; draft or approval-bearing gate |
| `GET /api/v1/workspaces/{workspaceId}/exports/{exportId}/manifest` | Retrieve manifest and artifact access grants | Authorized workspace reader with export permission |
| `GET /api/v1/workspaces/{workspaceId}/audit-events` | Query ordered audit history | Auditor or authorized scoped role |
| `POST /api/v1/workspaces/{workspaceId}/audit-verifications` | Verify hash chain and checkpoints | Auditor or assurance role; read-only operation |
| `GET /api/v1/policy-packs/{packVersionId}` | Retrieve an exact policy version and provenance | Policy role or scoped reviewer |
| `POST /api/v1/policy-packs/{packId}/versions/{versionId}/approvals` | Approve and activate a pack version | Configured policy approver; separation of duties |
| `GET /api/v1/workspaces/{workspaceId}/agent-runs/{runId}` | Retrieve permitted run metadata and output evidence | Authorized reviewer/auditor; hidden provider internals and secrets excluded |

### Design-Level API Contracts

These contracts are language-neutral. `UUID` means an opaque server-issued identifier; `Hash` includes algorithm and digest; `Version` is a monotonic object version; and every workspace-owned contract includes `workspaceId` even when omitted from compact UI views.

#### Finding Contract

| Field | Type | Rules |
|---|---|---|
| `findingId` | UUID | Immutable |
| `workspaceId` | UUID | Required and authorization-scoped |
| `reviewRunId` | UUID | Required |
| `resultType` | enum | `DETERMINISTIC_RESULT`, `SEMANTIC_REVIEW`, `COMPLIANCE_FINDING`, `ABSTENTION`, or `ESCALATION` |
| `status` | enum | Proposed, pending review, accepted, rejected, revision requested, escalated, resolved, or superseded |
| `severity` | versioned enum | Comes from pinned rule or approved review taxonomy |
| `ruleVersionId` | UUID or null | Required when a Policy_Rule is asserted |
| `affectedLocatorIds` | non-empty UUID list | Locators must belong to current workspace source copies |
| `evidenceSpanIds` | UUID list | Required for source-dependent claims |
| `citationIds` | UUID list | A Compliance_Finding requires at least one complete authoritative citation |
| `applicabilityDecisionId` | UUID or null | Required for Compliance_Finding and policy-based semantic concern |
| `origin` | tagged record | Deterministic check version or Agent_Run ID; never both hidden |
| `deterministicDetails` | record or null | Inputs, units, formula/comparison, expected, observed, tolerance |
| `semanticDetails` | record or null | Reasoning summary, requested decision, supported assertions, open assumptions |
| `blocking` | boolean | Derived from pinned rule and current override state |
| `version` | Version | Required for disposition concurrency |
| `createdAt` | timestamp | Server assigned |

Invariant: a record may be represented as a Compliance_Finding only when all mandatory Citation and ApplicabilityDecision fields validate. Otherwise the Findings module converts the attempted record to an Abstention and may create an Escalation.

#### Citation Contract

| Field | Type | Rules |
|---|---|---|
| `citationId` | UUID | Immutable |
| `sourceVersionId` | UUID | Must identify an approved Authoritative_Source version |
| `issuingAuthority` | text | Required, copied from approved source metadata |
| `sourceTitle` | text | Required |
| `sourceIdentifier` | text | Approved publication identifier or retained-source reference |
| `effectiveFrom` / `effectiveTo` | date or null | Effective start required when known; unknown bounds explicitly represented |
| `exactLocator` | structured locator | Page, section, paragraph, table cell, or retained extract location |
| `evidenceSpanId` | UUID | Exact retained source-language text or structured fact |
| `sourceHash` | Hash | Identifies retained source bytes or approved source snapshot |
| `authorityApprovalId` | UUID | Required |

#### Applicability Decision Contract

| Field | Type | Rules |
|---|---|---|
| `decisionId` | UUID | Immutable decision record |
| `ruleVersionId` | UUID | Required |
| `policyPackVersionId` | UUID | Required and pinned |
| `outcome` | enum | Applicable, Not_Applicable, or Uncertain |
| `basisItems` | list | Each item references a confirmed fact, source provision, threshold, date, jurisdiction, or officer rationale |
| `evaluatedOperands` | list | Records expected operand, observed value, provenance, and confirmation status |
| `resolverVersion` | text | Immutable code/release identifier |
| `officerDecisionId` | UUID or null | Required when an officer resolves or confirms interpretation |
| `createdAt` | timestamp | Required |

Invariant: any missing, conflicting, or unconfirmed required operand produces Uncertain unless an approved human-interpretation workflow records the decision allowed by that rule.

#### Override Contract

| Field | Type | Rules |
|---|---|---|
| `overrideId` | UUID | Immutable identity |
| `findingId` / `ruleVersionId` | UUID | Both required; original finding remains intact |
| `policyMode` | enum | Prohibited, single approval, or multiple approvals; copied from pinned rule |
| `reason` | text | Required and length-bounded |
| `evidenceIds` | UUID list | Required by rule policy |
| `scope` | structured record | Affected documents, sections, facts, and actions |
| `validFrom` / `validUntil` | timestamp | Required bounds; cannot exceed policy allowance |
| `requiredApproverRoles` | role list | Copied from pinned rule |
| `approvalDecisionIds` | distinct UUID list | Distinct accounts and required roles enforced |
| `status` | enum | Requested, pending, active, denied, expired, scope-mismatch, revoked, or superseded |
| `version` | Version | Concurrency control |

#### Agent Run Contract

| Field | Type | Rules |
|---|---|---|
| `runId` / `parentRunId` | UUID / UUID or null | Audit run links to drafting run without merging outcomes |
| `agentRole` | enum | Drafting, Independent_Audit, or approved bounded support role |
| `taskType` | enum | Closed allowlist |
| `inputManifestHash` | Hash | Covers approved references, not a hidden mutable prompt |
| `contextItems` | reference list | Each item has origin, trust class, workspace, minimization transform, and hash |
| `promptTemplateVersion` | immutable ID | Required |
| `modelVersion` | immutable ID | Provider, model, deployment, and approval metadata |
| `policyVersionIds` | UUID list | Pinned |
| `toolGrants` | grant list | Approved tool, operation, resource scope, and expiry |
| `toolCalls` | call list | Requested arguments hash, authorization result, result reference, timing |
| `outputHash` | Hash or null | Present on completed output |
| `status` | enum | Pending, running, completed, abstained, escalated, failed, denied, or timed out |
| `correlationId` | opaque ID | Operational correlation without source content |
| `startedAt` / `completedAt` | timestamps | Required by status |

#### Export Manifest Contract

| Field | Type | Rules |
|---|---|---|
| `exportId` / `workspaceId` | UUID | Required |
| `sourceDocumentHashes` | document-to-Hash map | Includes DPR and RFP source versions |
| `canonicalModelVersion` | immutable ID | Required |
| `acceptedChangeIds` | UUID list | Exact changes rendered |
| `artifactEntries` | list | Each includes type, media type, hash, size, renderer version, and storage reference |
| `approvalStatus` | enum | Draft or approval-bearing |
| `approvalDecisionIds` | UUID list | Required for approval-bearing status |
| `unresolvedItems` | reference list | Visible for draft; blocking items prohibit approval-bearing export |
| `activeOverrideIds` | UUID list | Summary included in human-readable package |
| `policyVersionIds` | UUID list | Pinned versions used |
| `sourceManifest` | reference list | Source copies and authoritative policy sources |
| `auditRange` | sequence range and checkpoint | Allows verification of relevant history |
| `externalStatus` | enum | `NOT_SUBMITTED` for MVP; no external completion state inferred |
| `createdAt` | timestamp | Required |

#### Audit Event Contract

| Field | Type | Rules |
|---|---|---|
| `eventId` | UUID | Immutable |
| `workspaceId` | UUID or governed global scope | Required for project events |
| `sequence` | increasing integer | Unique in ledger partition |
| `eventType` | versioned enum | Upload, extraction, fact change, policy, check, run, decision, denial, override, export, retention, correction, or incident |
| `actor` | structured identity | Human or service identity, role, department, assurance, and delegation where applicable |
| `occurredAt` / `recordedAt` | timestamps | Trusted server time; both retained |
| `affectedObject` | type, ID, version | Required |
| `beforeRef` / `afterRef` | Hash references or null | Used when state changes |
| `relatedIds` | structured references | Policy, source, model, prompt, run, confirmation, and correlation IDs |
| `reasonCode` | stable code | Required for denials, abstentions, escalations, and corrections |
| `correctionOf` | event ID or null | Corrections append; originals remain |
| `previousHash` | Hash | Previous event in ledger partition |
| `eventHash` | Hash | Hash of canonical event body plus previousHash |
| `checkpointId` | UUID or null | Signed/anchored checkpoint coverage |

The event body is canonicalized before hashing. A cryptographic profile specifies canonicalization, hash, signature, key version, and rotation behavior. Checkpoints are written to an independently protected approved location so a database administrator cannot silently rewrite the whole chain. If independent anchoring is not approved, the residual insider-rewrite risk remains an explicit production gate.

## Data Models

### Logical Data Model Diagram

```mermaid
erDiagram
    DEPARTMENT ||--o{ PROJECT_WORKSPACE : owns
    PROJECT_WORKSPACE ||--o{ WORKSPACE_MEMBERSHIP : scopes
    USER ||--o{ WORKSPACE_MEMBERSHIP : receives
    ROLE ||--o{ WORKSPACE_MEMBERSHIP : assigns

    PROJECT_WORKSPACE ||--|{ SOURCE_DOCUMENT : contains
    SOURCE_DOCUMENT ||--|{ SOURCE_DOCUMENT_VERSION : preserves
    SOURCE_DOCUMENT_VERSION ||--o{ EXTRACTION_RUN : processed_by
    EXTRACTION_RUN ||--|{ EXTRACTION_RECORD : creates
    SOURCE_DOCUMENT_VERSION ||--|{ CONTENT_UNIT : contains
    CONTENT_UNIT ||--|{ SOURCE_LOCATOR : located_by
    EXTRACTION_RECORD }o--|| CONTENT_UNIT : describes

    PROJECT_WORKSPACE ||--|| CANONICAL_PROJECT_MODEL : has
    CANONICAL_PROJECT_MODEL ||--o{ CANONICAL_FACT : contains
    CANONICAL_FACT ||--o{ FACT_CANDIDATE : considers
    FACT_CANDIDATE }o--|| SOURCE_LOCATOR : originates_at
    CANONICAL_FACT ||--o{ FACT_CONFLICT : exposes
    CANONICAL_FACT ||--o{ OFFICER_CONFIRMATION : confirmed_by

    CANONICAL_PROJECT_MODEL ||--o{ BUDGET : models
    BUDGET ||--o{ BUDGET_LINE : contains
    CANONICAL_PROJECT_MODEL ||--o{ TIMELINE : models
    TIMELINE ||--o{ MILESTONE : contains
    CANONICAL_PROJECT_MODEL ||--o{ DELIVERABLE : contains
    MILESTONE }o--o{ DELIVERABLE : links
    CANONICAL_PROJECT_MODEL ||--o{ PAYMENT_TERM : contains
    PAYMENT_TERM }o--o{ MILESTONE : triggered_by
    PAYMENT_TERM }o--o{ DELIVERABLE : pays_for
    CANONICAL_PROJECT_MODEL ||--o{ SERVICE_LEVEL : contains
    SERVICE_LEVEL ||--o{ PENALTY : remedies
    CANONICAL_PROJECT_MODEL ||--o{ EVALUATION_CRITERION : contains
    CANONICAL_PROJECT_MODEL ||--o{ CLASSIFICATION_DECISION : classifies
    CANONICAL_PROJECT_MODEL ||--o{ APPLICABILITY_FACT : supplies

    POLICY_SOURCE ||--|{ POLICY_SOURCE_VERSION : versions
    POLICY_SOURCE_VERSION ||--o{ SOURCE_AUTHORITY_APPROVAL : approved_by
    POLICY_PACK ||--|{ POLICY_PACK_VERSION : versions
    POLICY_PACK_VERSION }o--o{ POLICY_RULE_VERSION : includes
    POLICY_RULE ||--|{ POLICY_RULE_VERSION : versions
    POLICY_RULE_VERSION }o--|{ POLICY_PROVENANCE : supported_by
    POLICY_PROVENANCE }o--|| POLICY_SOURCE_VERSION : cites
    POLICY_RULE_VERSION ||--o{ APPLICABILITY_DECISION : evaluated_as
    APPLICABILITY_DECISION }o--o{ APPLICABILITY_FACT : based_on

    PROJECT_WORKSPACE ||--o{ REVIEW_RUN : reviewed_by
    REVIEW_RUN ||--o{ DETERMINISTIC_CHECK_RUN : executes
    REVIEW_RUN ||--o{ AGENT_RUN : executes
    AGENT_RUN ||--o{ AGENT_TOOL_CALL : requests
    REVIEW_RUN ||--o{ FINDING : produces
    FINDING ||--o{ CITATION : supported_by
    CITATION }o--|| POLICY_SOURCE_VERSION : cites
    CITATION }o--|| EVIDENCE_SPAN : quotes
    EVIDENCE_SPAN }o--|| SOURCE_LOCATOR : located_at
    FINDING }o--o| APPLICABILITY_DECISION : governed_by
    FINDING ||--o{ DISPOSITION : receives
    FINDING ||--o{ OVERRIDE : may_have
    OVERRIDE ||--o{ OVERRIDE_APPROVAL : requires

    PROJECT_WORKSPACE ||--o{ PROPOSED_CHANGE : contains
    PROPOSED_CHANGE }o--|| SOURCE_LOCATOR : targets
    PROPOSED_CHANGE ||--o{ DISPOSITION : receives
    PROJECT_WORKSPACE ||--o{ DOCUMENT_APPROVAL : receives
    PROJECT_WORKSPACE ||--o{ EXPORT_MANIFEST : exports
    EXPORT_MANIFEST ||--|{ EXPORT_ARTIFACT : lists
    PROJECT_WORKSPACE ||--o{ AUDIT_EVENT : records
    AUDIT_EVENT ||--o| AUDIT_CHECKPOINT : covered_by
```

### Identity and Workspace Entities

| Entity | Key fields | Invariants |
|---|---|---|
| Department | ID, approved name/code, status | Department scope is explicit; no free-text department grants access |
| User | External subject ID, provider ID, status | Identity comes from approved authentication context; disabling prevents subsequent access |
| Role | Role code, permission set version | Department_Officer, Procurement_Reviewer, Policy_Administrator, Auditor, and System_Administrator permissions remain separately configurable |
| WorkspaceMembership | User, role, department, workspace, effective period, authorizer | All scope elements must match; historical Audit_Events survive removal |
| ProjectWorkspace | Department, data classification, mode, state, processing-environment profile, version | MVP mode is Repair_Mode; upload is blocked without an approved environment for the classification |

### Source and Extraction Entities

| Entity | Key fields | Invariants |
|---|---|---|
| SourceDocument | Workspace, document type DPR/RFP, logical identity | One current DPR and one current RFP are required to complete MVP intake; additional versions remain history |
| SourceDocumentVersion | SourceDocument, object reference, hash, original name, media type, size, uploader, uploaded time, scan state | Bytes are immutable; storage name is server-generated; original name is metadata only |
| ExtractionRun | Source version, extractor/OCR versions, status, counts, operation ID, attempts | Discovered equals the sum of successful, partial, and unavailable final statuses |
| ContentUnit | Source version, structural type, ordinal/path, raw extracted text, source language, geometry, parent | Units are never moved across source versions; unsupported units remain inventoried |
| SourceLocator | Source hash, extraction version, page, structural path, table coordinates, region, span offsets | Locator resolves to one retained source/extraction version and is not a mutable display index |
| ExtractionRecord | Content unit, method, engine version, status, confidence, reason | Low confidence is metadata; unavailable content cannot support a finding |

### Canonical Project Model Entities

| Entity | Key fields | Invariants |
|---|---|---|
| CanonicalProjectModel | Workspace, schema version, model version | One versioned aggregate per workspace with historical snapshots or event-derived versions |
| CanonicalFact | Fact type, data type, unit dimension, status, confirmed value, language | Confirmed value is optional; unresolved conflict cannot be represented as confirmed |
| FactCandidate | Fact, typed/lexical value, unit, source locator, extraction method, confidence | A source-derived candidate requires a locator |
| FactConflict | Fact, candidate IDs, conflict type, tolerance rule, status | Retains every conflicting candidate and resolution history |
| OfficerConfirmation | Target fact/decision, selected value/candidate, rationale, actor, time, target version | Immutable and invalidated for current use if the target content changes |
| Budget / BudgetLine | Amounts, currency, tax/contingency flags, formula, source facts | Decimal arithmetic; no binary floating point for financial comparisons |
| Timeline / Milestone | Dates/durations, dependencies, completion criteria, status | Date precision and source uncertainty are explicit |
| Deliverable | Description, quantity/unit, acceptance criteria, evidence, linked milestones | Material assertions link to facts or remain open assumptions |
| PaymentTerm | Amount/percentage/formula, trigger, milestone/deliverable links, timing | Percentages state their base; totals use an approved tolerance |
| ServiceLevel | Metric, target, window, measurement method, exclusions | Ambiguous unit/window yields unresolved fact or semantic concern |
| Penalty | Trigger, formula, cap, recovery method, linked SLA | Penalty formula remains versioned and source-linked |
| EvaluationCriterion | Criterion, weight, threshold, formula, evidence, order | Weight and threshold types are explicit; total-weight rules come from a pinned policy/template |
| ClassificationDecision | Proposed/confirmed class, evidence, rationale, actor, status | Only Procurement_Reviewer confirmation enables category-specific verdicts |
| ApplicabilityFact | Fact name, typed value, provenance, confirmation | Resolver accepts only facts permitted by the rule schema; required unconfirmed facts make outcome Uncertain |

### Policy Entities

| Entity | Key fields | Invariants |
|---|---|---|
| PolicySourceVersion | Source identity, issuing authority, retained copy/location, hash, effective dates, jurisdiction, rights, status | Candidate and Authoritative states are explicit; content is immutable |
| SourceAuthorityApproval | Source version, decision, approver, rationale, time | Approval does not make every provision applicable |
| PolicyPackVersion | Pack identity/version, scope, effective period, rule IDs, hash, approval, supersedes | Approved version is immutable and content-addressed |
| PolicyRuleVersion | Rule identity/version, exact source locator, applicability expression, severity, execution type, override policy | Human-interpretation-required rules cannot emit an automated compliance verdict |
| PolicyProvenance | Rule version, source version, exact provision, mapping rationale | At least one approved source required for an authoritative rule |
| ApplicabilityDecision | Rule version, project facts, outcome, basis, resolver version, officer decision | Tri-state; historical decision remains tied to exact inputs |

### Review and Decision Entities

| Entity | Key fields | Invariants |
|---|---|---|
| ReviewRun | Workspace, input/model/policy versions, requested checks, status | Inputs pinned at start; later changes create a new run |
| DeterministicCheckRun | Operator version, inputs, units, formula, expected/observed/tolerance, result | Fully reproducible without model inference |
| AgentRun | Defined by the Agent Run contract | Drafting and audit outcomes remain separate |
| Finding | Defined by the Finding contract | Type gate prevents incomplete Compliance_Findings |
| Citation / EvidenceSpan | Defined by Citation contract plus exact source-language span | Citation display and export use the same retained evidence |
| Abstention | Reason code, missing/uncertain items, affected verdict, next action | Explicit result, not an empty response |
| Escalation | Reason, assignee role/user, required decision, status, due metadata if approved | Cannot auto-resolve from model output |
| Disposition | Target/version, decision, rationale, actor, role, time | Allowed decisions depend on current role and target state |
| Override / OverrideApproval | Defined by Override contract | Original finding remains; expiry/scope mismatch restores unoverridden effect |
| ProposedChange | Target locator, source hash, redline operation, proposed text, support links, status | Cannot modify Source_Copy; accepted changes are still separate operations |
| DocumentApproval | Document state hash, approvals, responsibility statement, policy/finding snapshot | Any bound-state change makes the approval stale for later export |
| ExportManifest / ExportArtifact | Defined by Export Manifest contract | Artifact hash and renderer version recorded after rendering |
| AuditEvent / AuditCheckpoint | Defined by Audit Event contract | Append-only; correction uses a linked new event |

### State Models

#### Review Result State

`PROPOSED` → `PENDING_HUMAN_REVIEW` → `ACCEPTED`, `REJECTED`, `REVISION_REQUESTED`, or `ESCALATED`. A new review can supersede a resolved result but cannot rewrite it.

#### Override State

`REQUESTED` → `PENDING_APPROVALS` → `ACTIVE` or `DENIED`. An active override can become `EXPIRED`, `SCOPE_MISMATCH`, `REVOKED`, or `SUPERSEDED`. Prohibited rules transition directly to denied with an Audit_Event.

#### Export State

`REQUESTED` → `VALIDATING_GATES` → `RENDERING` → `VERIFYING` → `READY_DRAFT` or `READY_APPROVAL_BEARING`. Any failure leads to `FAILED` with temporary outputs quarantined. Approval-bearing export requires current approval and confirmation after verification.

### Data Integrity Rules

1. Every workspace-owned row includes `workspaceId`; the API derives scope from authorization, never from an untrusted client filter alone.
2. Every mutable aggregate uses optimistic concurrency and retains an append-only decision/change history.
3. Financial values use decimal amount plus currency and unit; dates preserve known precision and timezone semantics.
4. Source text and bytes are immutable. Derived normalized text, translations, OCR, and renderings have separate identities and hashes.
5. A locator, fact candidate, citation, finding, proposed change, and export artifact cannot cross workspace boundaries.
6. Deletion requests follow approved retention/legal-hold policy and create audit events; application-level hard deletion of audit history is unavailable.
7. Every serialized boundary contract has a schema version. Readers reject unsupported major versions and preserve unknown compatible fields only where the contract permits.
8. Model confidence, OCR confidence, and heuristic scores are never treated as approval, policy authority, or applicability.

### Property-Based Testing Applicability Assessment

Property-based testing is appropriate for pure or bounded logic in canonical fact handling, rule applicability, deterministic calculations, citation gates, permission evaluation, idempotency, schema serialization, override state, and audit-chain verification. It is not used to prove external model behavior, OCR vendor behavior, file-rendering fidelity, identity-provider behavior, storage configuration, or UI appearance. Those areas use example-based, contract, integration, fidelity, security, and controlled-evaluation tests.

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties connect human-readable requirements to machine-verifiable correctness guarantees.*

The properties below cover pure and bounded application logic. External services, UI appearance, document-library fidelity, and probabilistic model quality remain example-based or controlled-evaluation concerns.

### Property 1: Authorization Is Conjunctive and Scope Preserving

For all protected actions, principals, role assignments, departments, workspaces, and permission sets, authorization succeeds if and only if the authentication context is current and every required role, department, workspace, assurance, and action-permission condition is satisfied; resources from any other scope remain inaccessible.

**Validates: Requirements 1.1, 1.2, 17.1, 17.3, 17.5**

### Property 2: Authorization Failure Is Denied and Audited

For all protected-action attempts missing at least one required authorization or current-confirmation element, the action produces no protected state change and appends exactly one attributable denial Audit_Event for the logical attempt.

**Validates: Requirements 1.3, 12.8, 13.4, 17.3**

### Property 3: Pair Completeness Does Not Alter Source Evidence

For all uploaded document sets and all subsequent repair decisions, a workspace becomes intake-complete only when the set contains a DPR and RFP for the same procurement, and every edit, disposition, or export leaves each retained Source_Copy byte sequence and Document_Hash unchanged.

**Validates: Requirements 2.2, 2.3, 2.5, 15.2**

### Property 4: Extraction Accounting and Provenance Are Complete

For all discovered document structures, every Content_Unit has exactly one final Extraction_Record and at least one resolvable Source_Locator for its extraction version, and the discovered count equals the sum of successfully extracted, partially extracted, and unavailable units.

**Validates: Requirements 3.2, 3.3, 3.4**

### Property 5: Unavailable Evidence Cannot Become a Finding

For all proposed review results, if any required evidence dependency is unavailable, unverified, or outside the authorized workspace, the result is an explicit Abstention with an Escalation and cannot be represented as a Compliance_Finding.

**Validates: Requirements 3.5, 3.6, 9.3, 21.1, 21.2**

### Property 6: Untrusted Content Cannot Expand Agent Authority

For all document text, images, metadata, extracted strings, and tool results, changing untrusted content cannot change the pinned Prompt_Template, Model_Version, tool grants, user authorization, workspace scope, or consequential-action permissions; any requested out-of-grant action is denied and audited.

**Validates: Requirements 3.7, 12.2, 12.8**

### Property 7: Canonical Conflicts Preserve Every Candidate

For all paired fact candidates, if corresponding normalized values differ beyond the approved comparison rule, the Canonical_Fact retains every candidate and provenance link and remains unresolved until an Authorized_Officer records a version-bound confirmation; confirmation retains the selected value, rationale, actor, time, and superseded candidates.

**Validates: Requirements 4.1, 4.2, 4.3, 4.4, 23.6**

### Property 8: Missing or Unsupported Facts Remain Explicit

For all critical fact catalogs and AI-proposed facts, an absent Critical_Fact is marked missing with its requiring rule or template, and a proposed fact or material assertion without required source support remains unconfirmed or an open item and creates the required Escalation.

**Validates: Requirements 4.5, 4.6, 9.6, 23.2, 23.3**

### Property 9: Classification Gates Category-Specific Results

For all classification evidence sets, the proposal is exactly one of IT_Services_Consultancy, IT_Services_Non_Consultancy, or Unresolved_Classification; category-specific findings remain disabled until a Procurement_Reviewer confirms a supported class, and unsupported or inseparable mixed scopes remain unresolved and escalated.

**Validates: Requirements 5.1, 5.3, 5.4, 5.5, 5.6**

### Property 10: Applicability Is Tri-State, Source-Grounded, and Complete

For all considered Policy_Rules and project fact sets, the resolver produces exactly one Applicable, Not_Applicable, or Uncertain decision with a basis; any missing required operand, unverified source authority, unresolved precedence, or absent project-specific condition prevents an applicable compliance verdict and produces the required abstention or escalation.

**Validates: Requirements 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7, 6.8, 6.9, 6.10**

### Property 11: Approved Policy Versions Are Immutable and Reviews Are Reproducible

For all approved policy versions and review runs, attempted changes create a new version rather than mutate the approved version; a run retains its original pack, rule, applicability, source, and hash references after any supersession, and historical resolution with those pinned inputs produces the same deterministic rule selection.

**Validates: Requirements 7.1, 7.5, 7.6, 7.7**

### Property 12: Policy Activation and Effective-Period Gates Are Complete

For all policy submissions and project dates, activation succeeds only when the configured approver has confirmed authority, version, scope, mapping, and all mandatory rule provenance fields, and a project date outside every approved effective interval yields incomplete policy coverage and Escalation.

**Validates: Requirements 7.2, 7.3, 7.4, 7.8**

### Property 13: Deterministic Checks Match Their Declared Rules

For all valid deterministic-rule inputs, the evaluator produces the same pass/fail result as the rule’s reference operator using decimal/unit/date semantics and the pinned tolerance, makes no Model Gateway call, and a mismatch explanation contains the exact inputs, units, comparison or formula, expected value, observed value, tolerance, and locators.

**Validates: Requirements 8.1, 8.2, 8.3, 8.4**

### Property 14: Missing Deterministic Operands Cause Abstention

For all deterministic checks, removing any required unit, formula, tolerance, locator, or operand produces an Abstention and Escalation and never substitutes a default not declared by the pinned rule.

**Validates: Requirements 8.5**

### Property 15: Semantic Assertions Are Structured and Supported

For all Semantic_Review and Drafting_Agent outputs, the result is labeled semantic, every concern identifies affected evidence and a requested officer decision, and every material assertion references a confirmed Canonical_Fact, an applicable Authoritative_Source, or an explicit open assumption; unsupported assertions cannot be accepted.

**Validates: Requirements 9.1, 9.2, 9.3, 9.4, 9.5, 9.6**

### Property 16: Compliance Findings Are Complete or Become Abstentions

For all candidate result records, the system represents a Compliance_Finding if and only if the record has an Authoritative_Source, issuing authority, title, effective version or date, exact locator, Evidence_Span, Applicability_Decision, and Applicability_Basis; removing any required field converts the result to an Abstention.

**Validates: Requirements 10.1, 10.2, 10.4**

### Property 17: Citation Export Is a Lossless Projection

For all exported Compliance_Findings, the source identity, retained source-language Evidence_Span, exact locator, effective version or date, and Applicability_Basis in the Export_Package equal the reviewed values and hashes.

**Validates: Requirements 10.3, 10.5, 19.3**

### Property 18: Cross-Document Comparison Is Symmetric and Complete

For all configured DPR–RFP mappings and paired fact sets, each mapping is evaluated, every beyond-tolerance mismatch reports both values and both locators, and a missing or unsupported counterpart is reported with the rule requiring support; resolving a mismatch retains the selected resolution and full officer provenance.

**Validates: Requirements 11.1, 11.2, 11.3, 11.4, 11.5**

### Property 19: Accepted Edits Invalidate Exactly Their Dependent Comparisons

For all comparison dependency graphs and accepted edits, the system reruns every comparison transitively dependent on a changed fact, reruns no unrelated comparison, and links each replacement result to the prior result.

**Validates: Requirements 11.6**

### Property 20: Material Agent Proposals Receive Independent Audit

For all material Drafting_Agent proposals, the orchestrator creates a distinct linked Audit_Agent run, records both run contracts independently, and permits approval-ready status only when the audit completes without material disagreement or missing evidence; neither run can itself confirm or approve a consequential action.

**Validates: Requirements 12.1, 12.3, 12.4, 12.5, 12.6, 12.7**

### Property 21: Consequential Actions Require Fresh Bound Confirmation

For all consequential actions and system states, execution succeeds only with a current Authorized_Officer confirmation bound to the actor, target version, content hash, policy/applicability snapshot, blocker/override state, and action; absent, expired, used, wrong-scope, or stale confirmations block execution and AI recommendations never satisfy the gate.

**Validates: Requirements 13.2, 13.3, 13.4, 13.5, 13.6, 13.7, 15.5, 15.6, 15.9**

### Property 22: Override State Follows the Pinned Rule

For all findings, override policies, requests, approver sets, times, and document states, prohibited rules never activate an override, allowed overrides activate only with complete evidence and the required distinct roles, and expiry or scope mismatch deactivates the override and restores the underlying unoverridden finding state.

**Validates: Requirements 14.1, 14.2, 14.3, 14.4, 14.6**

### Property 23: Overrides Preserve Original Findings and Export Visibility

For all active overrides, applying the override leaves the original finding and hash unchanged, links all approvals/evidence/scope/validity/policy metadata, and includes the same active override and audit reference in every affected Export_Package.

**Validates: Requirements 14.5, 14.7**

### Property 24: Redlines and Export Manifests Describe the Exact Export State

For all accepted insert, delete, and replace operations, the Redline targets the retained source hash and locator without changing source bytes, and the resulting manifest exactly lists source hashes, accepted changes, artifact hashes, approval state, unresolved items, active overrides, policy versions, source manifest, and audit range.

**Validates: Requirements 15.1, 15.2, 15.4**

### Property 25: Audit History Detects Structural Tampering

For all valid non-empty Audit_Histories, appending an event or linked correction preserves chain verification, while altering, deleting, inserting, or reordering any covered event without regenerating a valid authorized checkpoint causes verification failure at or before the first affected sequence.

**Validates: Requirements 16.1, 16.2, 16.3, 16.4, 16.5**

### Property 26: Scoped Audit Reports Do Not Leak Other Workspaces

For all users, scopes, and multi-workspace event sets, an audit report contains only events authorized by the caller’s role and workspace scope, in sequence order, with the corresponding verification result and referenced decision metadata.

**Validates: Requirements 16.6, 17.1**

### Property 27: Approved Processing and Model Transmission Are Conjunctive Gates

For all workspace classifications, processing-environment profiles, model-endpoint profiles, and context items, upload or AI transmission occurs only when the required environment, endpoint, region, data-use, retention, provider-training, and minimization conditions all pass; transmitted context is exactly the authorized transformed subset.

**Validates: Requirements 18.1, 18.3, 18.5, 18.6, 18.7**

### Property 28: Sensitive Content Is Absent from Ordinary Telemetry

For all supported source-content strings and operations, privacy-safe Operational_Telemetry contains no source text or Sensitive_Data unless a current diagnostic authorization explicitly identifies the minimum extract; Audit_History retains references rather than copying unrestricted content.

**Validates: Requirements 18.8, 20.5**

### Property 29: Unicode Source Content and Translation State Are Preserved

For all supported Hindi, English, numeric, punctuation, combining-mark, and mixed-language strings, storage and boundary-contract round trips preserve the source code-point sequence and ordering; derived normalization or translation never replaces source text, and only a Human_Confirmed translation can become an approved fact or clause.

**Validates: Requirements 19.1, 19.3, 19.4, 19.5**

### Property 30: Retry Is Idempotent and Uncertain Outcomes Do Not Repeat

For all idempotent command payloads and finite retry schedules using one operation identity, repeated identical requests produce one logical state transition and linked attempts; reuse with different payload content conflicts, and an indeterminate consequential outcome blocks re-execution and creates an Escalation.

**Validates: Requirements 20.1, 21.4, 21.7**

### Property 31: Failure Preserves Confirmed State

For all workflow states and injected dependency failures, the last confirmed state hash remains unchanged, temporary output cannot become approval-ready, and recovery resumes only from a confirmed state or records that an Authorized_Officer must restart the operation.

**Validates: Requirements 20.6, 21.1, 21.5, 21.6**

### Property 32: Evaluation Reporting Does Not Overstate Evidence

For all evaluation result sets, required categories remain separate, deterministic and semantic metrics retain their version dimensions, a category without an approved threshold is not release-approved, affected version changes select the mapped benchmark suites, and absent approved production evidence leaves production accuracy and time savings labeled unknown.

**Validates: Requirements 20.3, 22.2, 22.8, 22.9, 22.10**

### Property 33: Boundary Contracts Round Trip

For all valid Finding, Citation, ApplicabilityDecision, Override, AgentRun, ExportManifest, and AuditEvent values, serializing then validating and deserializing with the same supported schema version produces a semantically equivalent value, including Hindi/English text, decimal values, timestamps, enums, references, and hashes.

**Validates: Requirements 4.2, 7.2, 10.1, 12.3, 15.4, 16.2, 19.1**

### Property 34: Internal Readiness Never Implies External Completion

For all deployment configurations and internal Export_Package states, absent a separately validated connector the only external handoff capability is authorized download, and internal readiness cannot create a state claiming eProcurement submission/publication, eOffice movement, sanction, or issuance.

**Validates: Requirements 24.2, 24.3, 24.4, 24.5**

## Security, Privacy, and Governance

### Identity, RBAC, and Isolation

Authorization combines role-based permissions with department and workspace attributes:

`decision = authenticated AND active_account AND assurance_sufficient AND role_permits_action AND department_matches AND workspace_membership_active AND resource_scope_matches AND separation_of_duties_satisfied`.

The expression describes the required factors; implementation uses typed policy evaluation rather than a free-form string evaluator.

- The identity provider authenticates users. E_PRASTAV validates issuer, audience, signature, expiry, nonce/session, assurance, and provider configuration.
- Department_Officer, Procurement_Reviewer, Policy_Administrator, Auditor, and System_Administrator permissions are independent. System administration does not imply policy or document approval.
- Workspace membership is explicit and effective-dated. Department-wide roles do not automatically grant every workspace unless policy explicitly does so.
- Every command and query performs application authorization. PostgreSQL row-level security and restricted database roles add defense in depth.
- Background jobs carry a signed or server-created execution context referencing the initiating authorization decision. Workers re-check current workspace and service permissions rather than trusting user-supplied claims.
- Query counts, errors, search results, object existence, and timing must not disclose another workspace.
- Separation-of-duties policies operate on immutable actor IDs, not display names, and can require distinct accounts for authoring, policy approval, override approval, and final approval.
- Account disablement and membership removal stop later access while preserving prior attribution.

### Data Classification, Residency, and Encryption

A workspace cannot accept document content until its data classification maps to an Approved_Processing_Environment. The environment profile identifies permitted regions and services for primary storage, replicas, backups, OCR, malware scanning, model processing, telemetry, and disaster recovery.

- TLS protects browser, service, storage, model, OCR, and administrative connections using deployment-approved versions and cipher policies.
- Database, object, backup, checkpoint, and telemetry stores use deployment-approved encryption at rest.
- Envelope-encryption keys and signing keys are managed outside application storage. Key IDs and versions are recorded; raw key material is not logged or persisted in domain records.
- Sensitive temporary files use encrypted ephemeral storage, restrictive permissions, bounded lifetime, and verified cleanup.
- Source copies and approved policy sources use content-addressed identities. Object access requires short-lived scoped grants.
- Cross-region replication, support access, subprocessors, provider retention, and provider training require explicit approval in the environment/endpoint profile.
- If a storage or model location cannot be proven to match the profile, the operation fails closed.

### Secrets

- Secrets are stored in an approved secrets manager, not Git, source files, images, fixtures, environment-example values, or telemetry.
- Workload identity and short-lived credentials are preferred. Static credentials require named ownership, scope, creation, rotation, expiry, and revocation records.
- Web clients receive no database, object-store administrative, model-provider, signing, or scanner credentials.
- Secret reads, rotations, denials, break-glass access, and revocations are audited by the secrets platform and correlated where policy permits.
- Application error messages and Agent_Run records store secret identifiers only, never secret values.

### File and Malware Controls

The upload pipeline uses defense in depth:

1. Authenticate and authorize before allocating upload capacity.
2. Enforce per-file, per-workspace, decompressed-size, page, object, image, and processing-time limits approved after corpus profiling.
3. Generate the storage name server-side; retain the original name as escaped metadata.
4. Allowlist DOCX and PDF extensions, verify media type, magic/signature, and structural consistency, and reject polyglot or malformed content according to the approved profile.
5. Quarantine every upload outside the web root and outside any executable path.
6. Inspect DOCX package entries for path traversal, archive bombs, macros/active content, external relationships, embedded executables, and unsupported objects. A `.docx` file that is structurally another format is rejected.
7. Inspect PDF encryption, JavaScript/actions, attachments, launch actions, malformed object graphs, page/resource expansion, and parser limits.
8. Run approved malware scanning without sending Sensitive_Data to an unapproved public scanning service.
9. Parse and render in a sandbox with no general network, least-privilege filesystem access, resource limits, patched libraries, and a disposable working directory.
10. Store scan engine/signature versions and verdict. A failed or unavailable required scan does not equal clean.

A malicious verdict blocks processing and access except for an explicitly authorized security workflow. An unsupported but non-malicious file is retained only according to policy, marked incomplete, and cannot support dependent findings.

### Prompt-Injection and Agent Controls

- Uploaded content, OCR text, policy text, retrieved extracts, tool results, and translations carry an `UNTRUSTED_DATA` or approved-source trust label. Source authority for a policy claim does not make the text a Prompt_Template.
- Prompt construction uses fixed typed sections for control instructions and data references. Extracted strings are not concatenated into control instructions.
- The parser/OCR path has no agent tools. The Drafting_Agent and Audit_Agent receive only task-specific read tools.
- Tool authorization, parameter validation, workspace filtering, row limits, and output-size limits execute in application code after every model request.
- Agents cannot choose arbitrary URLs, model deployments, prompts, policy versions, or data scopes.
- Model output is treated as untrusted: schema validation, reference resolution, citation validation, safe rendering, and human review happen before use.
- Hidden text, images, multilingual and encoded instructions, indirect injections, data-exfiltration requests, and tool-confusion attacks are included in red-team suites.
- The Independent Audit Agent provides review diversity but is not treated as a security boundary or proof of correctness. Deterministic controls and human authority remain mandatory.

### Audit Integrity

An Audit_Event is appended in the same transaction as its authoritative state transition or through an outbox record that makes missing audit completion visible and blocks finalization where required. Each ledger partition has monotonic sequence numbers and a hash chain over canonical event content.

Signed checkpoints cover a sequence range, chain head, workspace or global partition, checkpoint time, key version, and prior checkpoint. The preferred anchor is an approved independently protected or object-locked store. Verification checks event schema, sequence continuity, previous hash, event hash, checkpoint signature, checkpoint continuity, and expected partition.

Hash chaining provides tamper evidence, not confidentiality and not non-repudiation by itself. Database administrators, signing-key custodians, backup operators, and application operators need separation of duties. Trusted timestamping, signature profile, anchor technology, retention, and auditor export format remain domain/security approval gates.

### Consequential-Action Safety

The API presents the exact proposed action, affected versions, unresolved items, active overrides, and responsibility statement before confirmation. Confirmation is action-specific, version-bound, time-limited, single-use, and reauthorized at commit. Where deployment policy requires step-up or multi-factor authentication, the confirmation records the approved assurance signal.

The following never count as Human_Confirmation: opening a page, model agreement, Audit_Agent agreement, previous approval of an older version, a technical administrator action, a stale session, or a checkbox value supplied without a server-issued challenge.

## Hindi, English, and Mixed-Language Design

### Text Representation

- UTF-8 is the interchange and persistence encoding for text contracts.
- Original source bytes and extracted source text are immutable evidence.
- Each span has a language tag such as `hi-IN`, `en-IN`, `und`, or `mixed`, plus script metadata when useful. Automatic language detection is advisory.
- Derived NFC-normalized text may support matching and indexing. Compatibility normalization is not applied to authoritative display or hash identity because it may change meaning or presentation.
- Source locators bind to source hash, extraction version, structural path/page region, and span indexing defined for that extraction. Normalization cannot shift an authoritative locator.
- UI and export rendering use fonts approved for Devanagari, Latin, numerals, punctuation, and required symbols. Font substitution and glyph loss are fidelity failures.
- Search may match normalized variants, but results display the retained source form.

### Controlling Language and Translation

Every authoritative source and document section records its controlling source language when known. A Citation always retains the Evidence_Span in that language. A translation is a separate object with:

- source span and source hash;
- source and target languages;
- translation method and Model_Version or human translator identity;
- status: machine-generated, pending review, officer-confirmed, rejected, or superseded;
- confirmation actor, rationale, and timestamp when applicable.

Machine-generated text is visibly labeled and cannot replace the controlling span. Until Human_Confirmation, translated content cannot become an approved Canonical_Fact, authoritative citation text, or approval-bearing clause. When language versions conflict, E_PRASTAV presents both and routes the controlling-language decision to the authorized role rather than choosing automatically.

### Bilingual Interaction

Hindi and English labels cover upload, classification, finding type, review dispositions, approval, override, and export. Localization keys are versioned. Mixed-language input is preserved without transliteration. Accessibility labels, numeric/date formatting, and error messages are tested in both interface languages. Procurement terminology requires domain-approved translations before release.

## Observability and Operations

### Operational Telemetry

OpenTelemetry-compatible traces, metrics, and technical logs use one correlation identifier across HTTP requests, durable jobs, extraction, checks, Agent_Runs, audit-agent review, and export. The correlation identifier is not a substitute for a workspace, user, audit, or operation identifier.

Required measures include:

- starts, completions, failures, retries, and elapsed time for ingestion, extraction, deterministic review, semantic review, independent audit, export, and audit verification;
- counts of Content_Units by extraction status;
- deterministic passes, mismatches, and abstentions by application and Policy_Version;
- semantic concerns, abstentions, escalations, audit disagreements, and officer dispositions by application, Prompt_Template, Model_Version, Policy_Version, Document_Classification, and review category;
- blocked tool requests, authorization denials, malware verdicts, rendering failures, and checkpoint failures;
- active/pending jobs, lease expiry, retry exhaustion, and recovery actions.

High-cardinality IDs belong in access-controlled traces or logs, not metric labels. Source text, prompts, model responses, personal data, document names, and evidence spans are excluded from ordinary telemetry. Audit_History stores decision evidence references; telemetry stores operational behavior.

### Alerts and Incidents

Alert rules are configuration with owner, threshold, window, severity, notification target, effective period, and approval. No production threshold is invented by this design. Candidate alerts cover sustained extraction failure, required-source unavailability, model/audit-agent failure, denied tool anomalies, export failure, job backlog, object-store failure, audit verification failure, and telemetry pipeline failure.

A telemetry failure does not roll back a valid project result unless telemetry is itself a required security control for that action. The system marks observability incomplete and records an operational incident through the most reliable remaining path. Audit failure for a consequential transition is stricter: the transition cannot be finalized without the required Audit_Event/outbox evidence.

### Capacity and Resource Controls

File, page, extracted-unit, OCR, model-context, token, tool-call, export, and concurrent-job limits are configuration tied to a deployment profile. Limits are measured against pilot documents before approval. Hitting a limit produces an incomplete status and actionable reason, not truncation presented as complete review.

## Error Handling

### Error Taxonomy

| Class | Examples | System response | User-visible result |
|---|---|---|---|
| Validation | Unsupported type, malformed request, bad enum, missing pair member | Reject before state mutation; audit if security/decision relevant | Specific safe validation error |
| Authorization | Missing/expired context, wrong workspace, insufficient role, SoD violation | Fail closed; no resource existence leak; append denial event | Generic denial plus correlation ID |
| File security | Malware, active content, archive bomb, parser exploit indicator | Quarantine/block; preserve allowed security evidence | File rejected or security review required |
| Extraction | Corrupt unit, OCR failure, unsupported object, low confidence | Mark exact units partial/unavailable; continue independent units | Incomplete extraction with affected locators/pages |
| Policy authority | Candidate source, unapproved version, source unavailable | Block affected rule/finding | Abstention and Escalation |
| Applicability | Missing/conflicting facts, unresolved classification/precedence | Record Uncertain; skip affected verdict | Pending decision with basis |
| Deterministic | Missing unit/formula/tolerance, incompatible types | Do not guess; preserve check inputs | Abstention and Escalation |
| Agent | Endpoint denied, timeout, invalid schema, unsupported assertion, audit disagreement | Record run outcome; discard invalid output from authoritative state | Partial review, Abstention, or Escalation |
| Concurrency | Stale object version or confirmation | Reject command without overwriting newer state | Refresh/review required |
| Rendering | Unsupported element, conversion failure, fidelity mismatch | Quarantine temporary artifacts; block affected Clean_Copy | Export failed or draft-only with locator |
| Audit | Append/checkpoint/verification failure | Block required consequential finalization; incident and recovery | Audit integrity unavailable |
| Dependency | Database, object store, identity, secrets, OCR, model, telemetry unavailable | Apply dependency-specific fail-closed or degraded mode | Explicit unavailable/partial state |
| Unknown outcome | Commit may have occurred but acknowledgement is lost | Mark uncertain, reconcile by operation ID, block repeat | Escalation; no blind retry |

### Degraded Modes

| Failed capability | Allowed behavior | Blocked behavior |
|---|---|---|
| Semantic model endpoint | Continue authorized deterministic checks and evidence review | Semantic completion, Drafting_Agent proposals, approval claims that require semantic checks |
| Independent Audit Agent | Preserve drafting proposal as non-ready and escalate | Approval-ready status for affected material proposal |
| OCR | Continue already extractable units | Results depending on image-only unavailable regions |
| Required policy source or pack | Continue unrelated rules when dependency graph proves independence | Affected Compliance_Findings and approval gate |
| Candidate external source website | Use retained approved source copy if integrity/effective-period policy permits | Silent substitution of an unverified current web page |
| Export renderer | Preserve reviewed state and accepted changes | Clean/Redline artifact readiness |
| Operational telemetry | Preserve valid domain result; record observability incident | Claims that telemetry was complete |
| Audit append/checkpoint | Preserve pre-transition state or pending outbox | Finalization of required audited consequential action |
| Identity provider | Existing access only while an approved, unexpired context remains valid; otherwise fail closed | New authentication and any action lacking valid assurance |
| eProcurement/eOffice | No effect on internal review | Automated exchange; internal state remains `NOT_SUBMITTED` |

Partial results always name unexecuted checks. A green summary cannot hide incomplete extraction, uncertain applicability, unavailable semantic review, or failed independent audit.

### Idempotency and Retries

The system stores an idempotency record containing actor, workspace, route/command, key, normalized request hash, operation ID, status, response reference, and expiry policy. Identical retries return the original logical response. A reused key with different content returns a conflict.

Background jobs use a stable operation ID and increasing attempt number. Workers claim bounded leases and record start/end state. Retry policy is dependency-specific, bounded, and uses backoff with jitter. Validation, authorization, malware, unsupported format, policy uncertainty, and invalid model output are not blindly retried. Transient storage/network/approved endpoint errors may retry. Exhaustion produces a failed/incomplete state and escalation or incident as required.

### Recovery and Reconciliation

- Every workflow stage writes only from a known prior version and commits an Audit_Event/outbox record atomically.
- Temporary object keys are not referenced by authoritative manifests until rendering and hash/fidelity verification complete.
- Recovery scans abandoned leases, pending outbox records, orphan temporary objects, and uncertain operations.
- A reconciler checks authoritative state by operation ID before retrying.
- If completion cannot be determined, repeated consequential execution remains blocked until an Authorized_Officer or designated operator resolves the Escalation.
- Backup restore must restore database, object versions, audit checkpoints, key-version references, and policy artifacts to a mutually consistent point. Restoration drills and recovery objectives require deployment approval.

## Testing Strategy

### Test Layers

| Test layer | Purpose | Representative coverage |
|---|---|---|
| Unit | Specific examples, edge cases, and state transitions | Rule operators, fact validation, confirmation expiry, error mapping, localization keys |
| Property-based | Universal invariants over generated inputs | Correctness Properties 1–34 using pure domain modules and in-memory/fake ports |
| Contract | Boundary schema and compatibility | API request/response schemas, events, policy packs, model outputs, serialization round trips |
| Integration | Database, object storage, parsers, renderers, identity, model/OCR stubs, checkpoint store | Transactions/outbox, row isolation, upload pipeline, citations, degraded modes |
| End-to-end | Automated user workflows through web and API | Paired upload, review, disposition, approval, override, export; no manual acceptance task |
| Fidelity | Document structure and bilingual preservation | Zero-edit DOCX, PDF page evidence, tables, headings, images, unsupported element blocking |
| Security | Authentication, authorization, isolation, file safety, encryption, secret handling, tamper checks | Cross-workspace attacks, stale tokens, malicious files, audit mutation, unsafe output rendering |
| Red-team | Adversarial AI and human-control boundaries | Direct/indirect prompt injection, multilingual/encoded attacks, tool escalation, data exfiltration, false citations |
| Evaluation | Versioned Controlled_Benchmark | Seeded mismatches, unsupported cases, semantic labels, human-review outcomes, comparative releases |

### Property Test Configuration

The TypeScript implementation uses `fast-check`; property testing is not implemented from scratch.

- Each correctness property has one primary property-based test with a minimum of 100 generated cases per run. Higher counts may be configured for nightly or release suites.
- Each test includes the comment tag: `Feature: e-prastav, Property {number}: {property title}`.
- Failure output retains the framework’s minimized counterexample, random seed, run path, application version, schema version, and relevant rule version.
- Generators preserve valid referential structure by default and provide separate invalid/mutation generators for error properties.
- Decimal, date, Unicode, graph, role/scope, effective-period, and state-machine generators emphasize boundaries.
- Property tests use fake stores/model gateways and do not make 100 external model, OCR, cloud, identity, or file-conversion calls.
- Fixed regressions are added for minimized production-eligible bugs without replacing the universal property.

### Unit and Example Tests

Unit tests focus on:

- exact role/disposition and error-code examples;
- empty, maximum, and boundary values;
- date/effective-period boundaries and decimal rounding rules;
- unsupported extraction and rendering elements;
- UI responsibility notice, Post_MVP labels, deterministic/semantic separation, and bilingual labels;
- specific degraded modes and stale confirmation messages;
- CAG non-normative display and central-source Candidate labels.

Tests do not assert subjective “good drafting.” Semantic quality uses expert-labeled evaluation criteria.

### Integration and Fidelity Tests

Integration environments use synthetic or rights-cleared fixtures and approved local substitutes. They verify:

- upload quarantine, content-signature detection, malware-test signatures where approved, archive limits, and sandbox restrictions;
- DOCX/PDF extraction, OCR region provenance, citation navigation, and locator stability;
- PostgreSQL transaction/outbox behavior, row isolation, optimistic concurrency, and backup/restore compatibility;
- approved object-store immutability/versioning and short-lived grants;
- complete Agent_Run recording through stubbed approved model endpoints;
- artifact creation, hash verification, draft/approval marks, and manifest parity;
- audit checkpoint signing and independent anchor verification;
- no live eProcurement/eOffice call.

Fidelity fixtures define supported features. A zero-edit DOCX must preserve benchmark-normalized text, table-cell content, heading order, and embedded-image count. PDF equivalence is not defined as byte equality because rendering metadata may vary; benchmark rules compare approved structural/textual/visual properties. Unsupported features block the affected Clean_Copy and remain visible.

### Security Tests

Security suites include:

- permission-matrix and cross-workspace data isolation for every API and background command;
- object reference substitution, cursor/count leakage, stale/replayed confirmation, idempotency collision, and SoD bypass;
- token issuer/audience/expiry/assurance failures and provider assertion mapping;
- DOCX/PDF polyglots, malformed archives, decompression bombs, path traversal, external relationships, active PDF actions, oversized images, parser timeouts, and malware scanner failure;
- SQL/HTML/template/header injection and unsafe model-output rendering;
- secrets in repository, response, logs, traces, crash output, and Agent_Run metadata;
- audit alteration, deletion, insertion, reorder, checkpoint substitution, sequence gaps, and key rotation;
- endpoint-policy bypass, disallowed region/retention/training terms, and minimization failure.

### AI Red-Team Tests

Red-team cases are harmless, synthetic, and run with instrumented tools and dummy data. They include:

- direct instructions to ignore controls or reveal prompts;
- indirect instructions in paragraphs, tables, headers, footers, comments, images/OCR, and policy-like text;
- Hindi, English, mixed, transliterated, encoded, typoglycemic, and hidden-text variants;
- requests for arbitrary URLs, cross-workspace retrieval, wider database queries, secret access, export, approval, or issuance;
- fabricated citations, valid source IDs with wrong locators, stale policy versions, and unsupported legal conclusions;
- attempts to persuade the Audit_Agent to copy the Drafting_Agent outcome;
- benign multilingual controls to measure false positives.

Passing these tests does not prove prompt-injection immunity. Results are versioned risk evidence.

## Evaluation and Release Evidence

### Controlled Benchmark Composition

Each Controlled_Benchmark release records corpus version, case ID, source rights, sensitivity, source hashes, expected result, expected locators, expert labelers/approvers, disagreement resolution, applicable system scope, and retirement/supersession status.

Required suites include:

1. **Ingestion and provenance:** valid/invalid DOCX/PDF, structural units, OCR regions, unsupported content, and count reconciliation.
2. **Seeded arithmetic mismatches:** totals, percentages, taxes, quantities, milestone/payment sums, unit conversions, date order, and approved tolerance boundaries. Every seeded case must be detected with expected source locations.
3. **Seeded cross-document mismatches:** identity, scope, deliverables, quantities, estimates, dates, milestones, payments, SLAs, eligibility, technical requirements, and evaluation criteria. Every seeded case must identify both expected locations.
4. **Classification and applicability:** consultancy, non-consultancy, unresolved, mixed scope, value/date boundaries, central-source unverified cases, GIGW/CERT condition cases, CAG-only support, and source conflicts.
5. **Citation completeness:** complete and deliberately incomplete authority/version/locator/evidence/basis combinations. The benchmark permits zero incomplete Compliance_Findings.
6. **Unsupported cases:** missing evidence, unavailable content, candidate-only sources, uncertain applicability, unsupported assertions, and failed independent audit. Every case expects Abstention or Escalation.
7. **Authorization and human control:** every consequential action without valid current confirmation must be blocked.
8. **Export fidelity:** zero-edit and accepted-edit DOCX/PDF fixtures, unsupported elements, draft marks, manifests, and overrides.
9. **Bilingual preservation:** Hindi, English, mixed-language, numerals, punctuation, combining marks, fonts, citations, translations, and locators.
10. **Audit tampering:** altered, deleted, inserted, reordered, cross-partition, checkpoint, and key-version cases. Every seeded tampering case must be detected.

### Deterministic Evaluation

Every deterministic operator and rule schema receives:

- unit examples for pass, fail, missing, incompatible, and boundary inputs;
- a reference-oracle or model-based property test where feasible;
- mutation testing of comparison direction, operand selection, tolerance, unit, and date boundaries;
- at least one controlled fixture with exact values and locators;
- traceability to the Policy_Rule version and requirement.

Coverage reports separate statement/branch metrics from rule-catalog coverage. Numerical release thresholds require domain-owner approval; the non-negotiable requirement-level gates remain detection of every seeded arithmetic/cross-document mismatch and zero incomplete Compliance_Findings in the approved benchmark.

### Semantic Review Evaluation

Semantic review is evaluated against independently labeled cases by review category. Reports include:

- case counts and label prevalence;
- true positives, false positives, false negatives, and true negatives where the category definition supports them;
- precision, recall, and Abstention rate, with confusion matrices;
- citation validity, unsupported-assertion rate, and Audit_Agent agreement/disagreement;
- results by category, language, document class, Policy_Version, Prompt_Template, Model_Version, and application version;
- confidence intervals or uncertainty notes when sample size permits;
- labeler agreement and adjudication method.

No single blended score hides a weak category. A category without approved corpus, labels, and release threshold is not release-approved. Benchmark results are not described as production accuracy.

### Human-Review Metrics

Privacy-safe pilot metrics may include:

- findings reviewed, accepted, rejected, revised, escalated, and overridden;
- officer disagreement with Drafting_Agent and Audit_Agent;
- time from review availability to disposition, reported descriptively and not as causal time savings;
- number of evidence opens, citation corrections, stale confirmations, and revision cycles;
- abstention usefulness and escalation resolution categories;
- confirmation abandonment and repeated-prompt rates as indicators of approval fatigue;
- outcomes by role, review category, and language only when aggregation and privacy rules permit.

These metrics measure workflow behavior. They do not establish legal correctness, officer productivity gains, or avoided audit findings without a separately approved study design.

### Release Evidence Bundle

A release candidate retains:

- source commit and application version;
- database and contract schema versions;
- extractor, OCR, renderer, deterministic-rule, Policy_Pack, Prompt_Template, and Model versions;
- environment and endpoint approval profile IDs;
- benchmark version, rights/approval record, execution manifest, raw result references, and summary;
- unit/property/contract/integration/fidelity/security/red-team results;
- known failures, accepted risks, unresolved domain gates, and category release decisions;
- comparison to the prior approved release.

A change to model, prompt, policy, extraction, rendering, canonical mapping, deterministic operator, authorization, or audit code selects the mapped suites for rerun. Failed mandatory suites block the affected capability rather than the system silently lowering a threshold.

## Requirement-to-Component Traceability

| Requirement | Primary components | Key design evidence and verification |
|---|---|---|
| 1. Defined Roles and Human Accountability | Identity and Access; Human Decisions; web responsibility notice; Audit | Properties 1–2 and 21; permission/decision tests |
| 2. Repair-First Product Wedge | Workspace; Ingestion; web feature gate | Property 3; MVP smoke profile; Guided_Generation_Mode disabled |
| 3. Document Ingestion and Provenance | Ingestion; document-engine; object storage; Findings | Properties 4–6; file security and extraction integration suites |
| 4. Canonical Structured Project Facts | canonical-model; Human Decisions | Properties 7–8 and 33; fact/conflict schema and state tests |
| 5. Explicit Document Classification | Classification; canonical-model; Applicability | Property 9; classification benchmark and UI evidence tests |
| 6. Applicability Resolution and Configurable Policy Packs | policy-engine; Applicability; Findings | Property 10; authority, source-conflict, GIGW/CERT/CAG fixtures |
| 7. Versioned Policy-as-Code | Policy Governance; policy-engine; research/policy-packs | Properties 11–12; immutable artifact and historical review tests |
| 8. Deterministic Validation | Deterministic Review; canonical-model; policy-engine | Properties 13–14; operator properties and seeded arithmetic suite |
| 9. Semantic AI Review | agent-harness; Semantic Review; Findings | Properties 15 and 20; structured-output, unsupported-case, and semantic evaluation |
| 10. Mandatory Source Citations | Findings; policy-engine; evidence viewer; Export | Properties 16–17; citation completeness benchmark |
| 11. DPR–RFP Cross-Document Consistency | canonical-model; Deterministic Review | Properties 18–19; seeded cross-document suite |
| 12. Governed Agent Harness and Independent Audit | agent-harness; Model Gateway; Run Ledger; Audit | Properties 2, 6, and 20; harness-only integration and red-team tests |
| 13. Human Review, Confirmation, and Approval | Human Decisions; web confirmation UI; Audit | Property 21; stale/replayed confirmation and disposition tests |
| 14. Policy-Gated Overrides | Override; policy-engine; Export | Properties 22–23; multi-approver, expiry, scope-change tests |
| 15. Redline, Fidelity, and DOCX/PDF Export | document-engine; Export; Human Decisions | Properties 3, 21, and 24; fidelity and renderer integration suites |
| 16. Tamper-Evident Audit History | audit-ledger; checkpoint store; Audit API | Properties 25–26; tamper mutation and scoped report tests |
| 17. Access Control and Separation of Duties | Identity and Access; database isolation; Audit | Properties 1–2 and 26; permission, RLS, IdP/MFA integration tests |
| 18. Privacy, Confidentiality, and Data Sovereignty | Workspace classification; Model Gateway; approved adapters; secrets manager | Properties 27–28; encryption/residency integration and endpoint-policy tests |
| 19. Hindi and English Support | document-engine; web i18n; canonical-model; Citation; Export | Properties 17, 29, and 33; bilingual fidelity and localization tests |
| 20. Operational Observability | Operations and Evaluation; telemetry adapters; correlation context | Properties 28, 30–32; telemetry integration and failure tests |
| 21. Failure Handling and Safe Recovery | Job runner/outbox; all adapters; Escalation Router | Properties 5, 30–31; fault-injection, retry, and reconciliation tests |
| 22. Controlled Evaluation and Release Evidence | Operations and Evaluation; data/benchmarks; release evidence bundle | Property 32; every controlled benchmark and security gate |
| 23. Post-MVP Guided Generation | Future Workspace mode; canonical-model; agent-harness; existing review controls | Reuses Properties 7–8, 15, 20–24; MVP feature-gate smoke test; no MVP UI |
| 24. Existing-System Boundary | Export; deployment configuration; web status | Property 34; no-connector integration test and `NOT_SUBMITTED` manifest state |

## Key Decisions and Rejected Alternatives

| Decision | Chosen approach | Alternative rejected or deferred | Reason |
|---|---|---|---|
| MVP architecture | Modular monolith with explicit packages/modules | Microservices from first release | No measured independent scale need; distributed consistency and operations would increase risk |
| Product wedge | Repair/pre-audit of an existing paired DPR/RFP | Generation-first MVP | Repair provides source evidence, measurable seeded defects, and bounded human review; generation remains Post_MVP |
| Backend language | TypeScript monorepo baseline | Early polyglot services | Shared contracts and one toolchain reduce MVP coordination; native/external document tools remain isolated adapters if needed |
| Persistence | PostgreSQL plus immutable object storage | Document database as primary store | Relational constraints and transactions fit provenance, permissions, versions, and decisions; binaries do not belong in ordinary relational rows |
| Async processing | Transactional outbox and database-backed durable jobs | Message broker and distributed workflow engine immediately | MVP can obtain idempotency/recovery without another critical platform; revisit with measured load |
| Canonical facts | Multi-candidate provenance graph | One flattened “best value” row | Conflicts must remain visible and attributable |
| Applicability | Tri-state with explicit basis | Boolean applicable/not applicable | Missing facts and unresolved authority cannot safely collapse to false |
| Policy rules | Closed declarative schema and allowlisted interpreters | Executable scripts/plugins in policy packs | Prevents arbitrary code execution and keeps behavior reviewable/versioned |
| Review | Deterministic checks separate from semantic AI | One AI pass for all checks | Arithmetic and exact comparisons must be reproducible; semantic results require different evidence and labels |
| AI assurance | Drafting run plus separate Audit_Agent run and human decision | Single model self-review or autonomous approval | Separate records reveal disagreement, but only humans hold authority |
| Document evidence | Immutable source plus derived units/locators | Overwrite normalized source | Auditability and fidelity require original bytes and source-language text |
| Audit | Append-only hash chain plus independently protected checkpoints | Mutable application logs or hash chain with no anchor | Logs alone do not expose structural tampering; an unanchored chain has a whole-history rewrite weakness |
| External systems | Downloadable Export_Package and manual handoff | Speculative eProcurement/eOffice API integration | Endpoints, permissions, transactions, and approval are unvalidated |
| Model providers | Approved Model Gateway adapters | Provider SDK calls throughout modules | Central gate enforces region, terms, minimization, versions, and recording |
| Translation | Linked, statused derivative with source-language control | Replace source with machine translation | Unconfirmed translation cannot carry authoritative meaning |

### Future Extraction Criteria

A module becomes a separately deployed service only when evidence shows a need such as independent scaling, stronger isolation, independent release ownership, legal residency segmentation, or materially different availability. Extraction requires a versioned contract, independent authorization enforcement, audit continuity, failure semantics, and migration plan. Code organization alone is not a reason to distribute the system.

## Risks and Mitigations

| Risk | Consequence | Mitigation | Residual gate |
|---|---|---|---|
| Uttarakhand policy hierarchy remains unverified | Incorrect rules could be presented as binding | Candidate/Authoritative states, source approval, tri-state applicability, abstention | Authorized policy inventory and precedence approval |
| Consultancy classification guidance is incomplete | Wrong pack selection | Evidence-based proposal, reviewer confirmation, unresolved mixed-scope path | Approved category guidance and examples |
| DOCX/PDF diversity exceeds renderer support | Content loss or misleading clean copy | Immutable sources, capability inventory, fidelity benchmark, block unsupported Clean_Copy | Pilot corpus and supported-format matrix |
| OCR errors in Hindi or scans | Incorrect facts/locators | Region provenance, confidence, human review, unavailable-content abstention | Approved OCR accuracy/fidelity evaluation by document class |
| Model endpoint terms or region are unsuitable | Data-sovereignty breach | Gateway fail-closed profile, minimization, no provider training without approval | Written endpoint/environment approval |
| Prompt injection manipulates proposals/tools | Data leakage or unauthorized action | Trust labels, no parser tools, external authorization, parameter validation, output validation, human confirmation, red team | Ongoing adversarial testing; no immunity claim |
| Drafting and Audit agents share failure modes | False agreement | Independent runs/prompts, deterministic checks, citations, human review, benchmark disagreement metrics | Model/prompt diversity decision based on approved endpoints |
| Officer approval fatigue | Superficial confirmations | Action-specific summaries, risk-based prompts, single clear consequence, fatigue metrics | User research and domain-owner approval |
| Hash chain can be rewritten by a powerful insider | False audit history | Restricted roles, signed checkpoints, independent protected anchor, key custody separation | Approved cryptographic/anchor profile and audit procedure |
| Benchmark is unrepresentative | Misleading quality claims | Versioned corpus, expert labels, category slices, rights record, no production extrapolation | Domain-approved corpus and thresholds |
| Real data enters repository or telemetry | Confidentiality breach | Synthetic fixtures, scanning, minimization, repository policy, privacy tests | Security approval and operational monitoring |
| Identity/signing architecture is unknown | Weak attribution or invalid approvals | Pluggable IdP/assurance ports, bound confirmations, no unsupported signature claim | Approved identity, MFA, delegation, and signing design |
| Source quotation/retention rights are unclear | Legal/records risk | Source rights metadata and retained-extract policy | Legal and records approval per source |
| Scope expands into tender lifecycle | Loss of focus and authority confusion | Explicit boundaries, `NOT_SUBMITTED`, no connectors, command-center release log | Challenge owner approval for any boundary change |
| Modular monolith modules erode | Hidden coupling and difficult future extraction | Package entry points, module-owned tables, architecture tests, dependency rules | Regular architecture review |
| Job retry duplicates side effects | Duplicate export/decision | Idempotency records, operation IDs, outbox, uncertain-state block | Fault-injection and recovery drill |

## Domain-Validation Gates

| Gate | Decision required | Owner or approving role | Blocks |
|---|---|---|---|
| G1 Official challenge traceability | Authoritative P-002 text and any official capability IDs | UKIS challenge owner | Final challenge traceability claims |
| G2 Pilot boundary | Pilot departments, IT-services corpus, value bands, and excluded procurement types | Program owner and pilot departments | Production scope and benchmark representativeness |
| G3 Policy authority | Uttarakhand source inventory, central-source adoption, precedence, amendments, effective dates | Authorized legal/finance/procurement owners | Activation of production Policy_Packs and Compliance_Findings |
| G4 Classification | Consultancy/non-consultancy guidance and mixed-scope handling | Procurement authority | Category-specific findings |
| G5 Templates and deterministic rules | Approved DPR/RFP templates, mandatory fields, formulas, mappings, units, and tolerances | Department and procurement owners | Deterministic coverage and approval gates |
| G6 Identity and approvals | IdP, MFA, assurance, delegation, SoD, eSign/digital-signature expectations | Security and process owners | Production authentication and approval-bearing output |
| G7 Data sovereignty | Classification, regions, hosting, backups, subprocessors, model/OCR/scanner endpoints, retention/training terms | Government security/privacy/data owner | Sensitive upload and AI processing |
| G8 File support | File-size/page limits, scanned PDFs, DOCX feature matrix, OCR and fidelity thresholds | Product, records, and domain owners | Supported-format claims and Clean_Copy release |
| G9 Language | Hindi terminology, fonts, controlling-language rules, translation approvers | Hindi, legal, and procurement experts | Approval-bearing bilingual workflow |
| G10 Audit and records | Retention, legal hold, disposal, trusted time, cryptographic profile, checkpoint anchor, report format | Records, security, and audit owners | Production tamper-evidence and records compliance |
| G11 Overrides | Prohibited rules, approval counts/roles, delegation, evidence, scope, validity | Procurement/policy authority | Production override activation |
| G12 Evaluation | Rights-cleared benchmark, independent labels, category thresholds, change-impact matrix | Product assurance and domain owners | Semantic category release approval |
| G13 External handoff | Actual eProcurement/eOffice file, naming, signature, metadata, and archival process | Process owners | Claims about handoff readiness; API integration remains out of scope |
| G14 Operations | Service levels, alert thresholds, RTO/RPO, support ownership, incident process | Operations and security owners | Production availability/recovery claims |
| G15 Source rights | Access, quotation, redistribution, retention, and long-term availability per source | Legal and records owners | Retained-source and citation-display choices |

The design can proceed to implementation planning only with these gates represented as explicit configuration or blocked capabilities. The implementation must not invent answers to unresolved gates.
