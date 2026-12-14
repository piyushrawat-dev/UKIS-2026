# Requirements Document

## Introduction

e-Prastav is the proposed product for UKIS P-002, **AI-Assisted DPR and RFP Generation**, with the tagline: **“One platform. Every department. Sahi prastav, har baar.”**

The Minimum_Viable_Product (MVP) is a research-first, government-grade pre-audit workspace for repairing an existing Paired_Document_Set for an IT-services procurement. The MVP reviews an uploaded Detailed_Project_Report (DPR) and Request_For_Proposal (RFP), builds a Canonical_Project_Model, applies versioned and applicable policy rules, separates Deterministic_Check results from Semantic_Review results, and routes every consequential decision to an Authorized_Officer. Guided generation of a new DPR and RFP is Post_MVP scope.

e-Prastav complements the Uttarakhand eProcurement portal and eOffice. The product does not replace either external system and does not assume an integration that has not been validated. Human officers remain responsible for policy interpretation, exception approval, document approval, and issuance.

This document treats supplied policy materials and audit evidence as candidate research inputs. Inclusion in this document does not establish legal authority or Uttarakhand applicability. Applicability must be verified by authorized domain officers before a source can support a Compliance_Finding.

## Scope and Release Boundaries

| Release boundary | Included capability |
|---|---|
| MVP | Repair_Mode for an existing paired IT-services DPR and RFP in DOCX or PDF |
| MVP | Ingestion, source mapping, Canonical_Project_Model creation, officer-confirmed document classification, applicability resolution, versioned Policy_Packs, Deterministic_Checks, Semantic_Review, cross-document checks, governed human review, Policy_Gated_Overrides, redline/export, and Tamper_Evident Audit_History |
| MVP | Downloadable DOCX and PDF artifacts for officer-led continuation through existing government processes |
| Post_MVP | Guided_Generation_Mode for starting a new DPR and RFP from approved facts, templates, and applicable sources |
| Outside the current product boundary | Autonomous policy interpretation, autonomous approval or issuance, tender publication, bid evaluation, payment processing, replacement of eProcurement or eOffice, and unvalidated external-system integration |

## Candidate Evidence and Policy Baseline

The following register records candidate inputs supplied for requirements discovery. A Candidate_Source becomes an Authoritative_Source only after provenance, effective version, jurisdiction, and project applicability are verified and approved.

| Candidate input | Intended research use | Current requirements status |
|---|---|---|
| Official Uttarakhand eProcurement portal | Existing procurement workflow, notices, templates, and handoff context | Official portal identity and relevant artifacts require verification; no API integration is assumed |
| Uttarakhand Budget Directorate | State budget, sanction, and finance rules or circulars | Exact governing documents, precedence, and effective dates require verification |
| Department of Expenditure GFR 2017, supplied as updated through 31 January 2026 | Candidate central financial-rule source | Update status and Uttarakhand adoption or applicability require verification |
| Manual for Procurement of Goods 2024 | Candidate category-specific guidance | Applicability to the initial IT-services scope requires verification |
| Manual for Procurement of Consultancy Services 2025 | Candidate source for IT_Services_Consultancy projects | Effective version and Uttarakhand applicability require verification |
| Manual for Procurement of Non-Consultancy Services 2025 | Candidate source for IT_Services_Non_Consultancy projects | Effective version and Uttarakhand applicability require verification |
| Manual for Procurement of Works 2025 | Candidate source when a project contains a works component | Initial-scope relevance and Uttarakhand applicability require verification |
| GIGW 3.0 | Candidate source for an applicable government digital-interface scope | Rules may be used only after project-specific applicability is established |
| Relevant CERT-In obligations | Candidate cybersecurity source | Rules may be used only after the regulated system, entity, event, or service scope is established |
| CAG Uttarakhand reports | Bounded evidence for risk scenarios and evaluation cases | Audit observations are not procurement rules and cannot alone establish a Compliance_Finding |

The supplied Dehradun Smart City audit example is bounded motivation, not statewide proof. The supplied case reports delays of 19–38 months in eight projects, ₹5.19 crore in PMC/payment-related irregularities, ineffective imposition of ₹1.41 crore in penalties, ₹10.34 crore in cost escalation, and ₹2.93 crore of work without tender. The supplied case also recommends milestone-linked payments and stronger controls. The underlying report, page locators, wording, and context require source verification before product use. The case must not be generalized to every Uttarakhand department or project.

## Glossary

- **E_PRASTAV**: The e-Prastav product specified by this document.
- **Minimum_Viable_Product (MVP)**: The first release, limited to governed pre-audit and repair of an existing Paired_Document_Set.
- **Post_MVP**: A capability explicitly deferred until after MVP acceptance.
- **Detailed_Project_Report (DPR)**: A project proposal document describing need, scope, estimates, implementation, governance, and related project facts.
- **Request_For_Proposal (RFP)**: A solicitation document describing procurement scope, bidder requirements, evaluation, contractual terms, deliverables, and related procurement facts.
- **Paired_Document_Set**: One DPR and one RFP that concern the same proposed procurement.
- **DOCX**: A supported Microsoft Word Open XML input or output document.
- **PDF**: A supported Portable Document Format input or output document.
- **Repair_Mode**: The MVP workflow that audits an existing Paired_Document_Set and proposes governed corrections.
- **Guided_Generation_Mode**: The Post_MVP workflow that helps an officer create a new DPR and RFP from confirmed facts, approved templates, and applicable sources.
- **Project_Workspace**: The access-controlled product area containing one project’s source documents, facts, findings, decisions, outputs, and Audit_History.
- **Source_Copy**: An immutable copy of an uploaded document retained as evidence.
- **Document_Hash**: A cryptographic digest used to identify document content and detect content changes.
- **Content_Unit**: A traceable portion of a document, such as a DOCX paragraph, heading, table cell, header, footer, footnote, or embedded object, or a PDF page region.
- **Extraction_Record**: A record of extracted content, extraction status, extraction method, and Source_Locator for a Content_Unit.
- **Source_Locator**: A stable reference to evidence in a Source_Copy, including document identity and the most precise available page, section, paragraph, table cell, or page-region location.
- **Canonical_Project_Model**: The structured representation that links corresponding DPR and RFP facts while preserving provenance and unresolved differences.
- **Canonical_Fact**: A typed project value with units when relevant, provenance, confirmation status, and change history.
- **Critical_Fact**: A Canonical_Fact that an applicable Policy_Pack or approved template marks as mandatory for review, approval, or export.
- **Document_Classification**: The officer-confirmed initial procurement classification of IT_Services_Consultancy or IT_Services_Non_Consultancy.
- **IT_Services_Consultancy**: The initial-scope classification for an IT-services procurement governed as consultancy, subject to officer confirmation and applicable policy.
- **IT_Services_Non_Consultancy**: The initial-scope classification for an IT-services procurement governed as non-consultancy, subject to officer confirmation and applicable policy.
- **Unresolved_Classification**: A state in which available facts do not support officer confirmation of either initial-scope Document_Classification.
- **Candidate_Source**: A source proposed for research whose authority, effective version, or applicability has not yet been fully approved.
- **Authoritative_Source**: A source whose issuing authority, authenticity, effective version or date, jurisdiction, and applicability have been verified for the relevant use.
- **Policy_Pack**: A configurable, approved collection of Policy_Rules for a defined jurisdiction, department, procurement category, value band, project type, and effective period.
- **Policy_Rule**: A versioned requirement or review rule with source provenance, applicability conditions, severity, execution type, and override policy.
- **Policy_as_Code**: A machine-executable representation of an approved Policy_Rule that preserves a link to the governing source text.
- **Policy_Version**: An immutable identifier for one approved state of a Policy_Pack or Policy_Rule.
- **Applicability_Decision**: A recorded determination of Applicable, Not_Applicable, or Uncertain for a Policy_Rule or Authoritative_Source.
- **Applicability_Basis**: The confirmed project facts, source provisions, effective dates, jurisdiction, thresholds, and officer rationale supporting an Applicability_Decision.
- **Deterministic_Check**: A reproducible check whose result follows from explicit inputs and rules without generative inference, such as arithmetic, date, unit, required-field, or exact cross-reference validation.
- **Semantic_Review**: An AI-assisted review of meaning, ambiguity, completeness, alignment, or contextual policy concerns that cannot be resolved by a Deterministic_Check alone.
- **Evidence_Span**: The exact source-document text or structured facts used to support a result.
- **Compliance_Finding**: A structured, reviewable claim about conformance or non-conformance that includes an Authoritative_Source, effective version or date, exact source locator, Evidence_Span, and Applicability_Basis.
- **Abstention**: An explicit result stating that E_PRASTAV cannot support a Compliance_Finding because evidence, source authority, applicability, extraction quality, or model support is insufficient.
- **Escalation**: Assignment of an unresolved question to an Authorized_Officer or other designated role with the reason and required decision recorded.
- **Governed_Agent_Harness**: The control boundary that authorizes every AI Agent_Run, constrains tools and data access, supplies approved context, requires structured output, and records execution evidence.
- **Drafting_Agent**: An AI component that proposes source-grounded text or repairs without approving or applying the proposal.
- **Audit_Agent**: An AI component that performs a separate review of a proposed result against the same approved project evidence and policies.
- **Agent_Run**: One recorded execution of an AI component with a unique identifier, approved inputs, Model_Version, Prompt_Template, tool permissions, output, and status.
- **Model_Version**: The recorded provider, model identifier, deployment identifier when applicable, and version used for an Agent_Run.
- **Prompt_Template**: The approved and versioned control instructions supplied by E_PRASTAV to an AI component.
- **Authorized_Officer**: A human user whose verified role and project scope permit a specified review, approval, override, write, or export action.
- **Department_Officer**: An Authorized_Officer responsible for project facts, departmental context, and document content.
- **Procurement_Reviewer**: An Authorized_Officer responsible for procurement classification, policy interpretation, and procurement review.
- **Policy_Administrator**: An authorized user responsible for preparing and managing Policy_Packs, without automatically receiving project approval authority.
- **Auditor**: An authorized read-only or audit-report user who examines evidence, decisions, and Audit_History.
- **System_Administrator**: An authorized user responsible for technical configuration, without automatically receiving policy or document approval authority.
- **Human_Confirmation**: An explicit, attributable action by an Authorized_Officer after E_PRASTAV presents the affected content, consequence, and current evidence.
- **Consequential_Action**: Applying an AI-proposed change to authoritative project state, confirming a Critical_Fact, approving classification or applicability, approving or overriding a finding, exporting an approval-bearing artifact, or marking a document approved for issuance.
- **Approval**: A Human_Confirmation that records an Authorized_Officer’s acceptance of a defined document state or decision.
- **Override**: An approved exception to an overridable Policy_Rule that preserves the original finding and records rationale, evidence, scope, approver, and validity period.
- **Policy_Gated_Override**: An Override allowed only when the applicable Policy_Rule defines the required roles, evidence, approvals, and constraints.
- **Blocking_Finding**: A finding or unresolved state that an applicable Policy_Pack requires E_PRASTAV to resolve before approval or export.
- **Redline**: A review artifact showing each proposed insertion, deletion, or replacement against a Source_Copy.
- **Clean_Copy**: A document artifact containing only officer-accepted changes and the required approval state.
- **Export_Package**: The downloadable DOCX and PDF artifacts, manifest, status, and audit references prepared for officer-led use outside E_PRASTAV.
- **Audit_Event**: A timestamped, attributable record of a security-relevant or decision-relevant action and associated evidence references.
- **Audit_History**: The ordered collection of Audit_Events for a Project_Workspace.
- **Tamper_Evident**: A property that allows verification to detect alteration, deletion, insertion, or reordering of recorded Audit_Events.
- **Controlled_Benchmark**: A versioned, access-controlled test set with expert-approved expected results and documented provenance.
- **Seeded_Case**: A deliberately inserted arithmetic or cross-document inconsistency in a Controlled_Benchmark with an exact expected detector result.
- **Unsupported_Case**: A Controlled_Benchmark case for which evidence or approved policy is intentionally insufficient and the expected result is Abstention or Escalation.
- **Sensitive_Data**: Project, procurement, personal, security, financial, confidential, or other protected data requiring controlled handling.
- **Approved_Processing_Environment**: A hosting region, model endpoint, storage service, and operational boundary approved by the relevant government authority.
- **Data_Sovereignty**: The approved rules governing where Sensitive_Data is stored, processed, transmitted, backed up, retained, and deleted.
- **Bilingual_Content**: Hindi, English, or mixed Hindi-English content represented with Unicode and linked to the controlling source language.
- **Machine_Translation**: System-generated translated text that remains unverified until an Authorized_Officer confirms the translation.
- **Operational_Telemetry**: Metrics, traces, and technical logs used to operate E_PRASTAV without substituting for Audit_History.
- **eProcurement**: The official Uttarakhand eProcurement environment, treated as an external system unless a specific integration is later validated and approved.
- **eOffice**: The government eOffice environment, treated as an external system unless a specific integration is later validated and approved.
- **GIGW_3_0**: Guidelines for Indian Government Websites version 3.0, treated as a Candidate_Source unless authority and project applicability are approved.
- **CERT_In_Obligation**: A specific obligation issued or recognized by CERT-In whose applicability depends on verified entity, system, service, or incident facts.
- **P_002_DPR**: Traceability label used in this document for the “AI-Assisted DPR Generation” capability named in the official P-002 title; the label is not asserted to be an official sub-identifier.
- **P_002_RFP**: Traceability label used in this document for the “AI-Assisted RFP Generation” capability named in the official P-002 title; the label is not asserted to be an official sub-identifier.

## Requirements

### Requirement 1: Defined Roles and Human Accountability

**User Story:** As a government program owner, I want defined responsibilities and human decision ownership, so that AI assistance does not displace accountable officers.

#### Acceptance Criteria

1. THE E_PRASTAV SHALL support the Department_Officer, Procurement_Reviewer, Policy_Administrator, Auditor, and System_Administrator roles with separately configurable permissions.
2. WHEN a user attempts a protected action, THE E_PRASTAV SHALL evaluate the authenticated identity, assigned role, department scope, Project_Workspace scope, and action permission before execution.
3. IF a user lacks any required authorization element, THEN THE E_PRASTAV SHALL deny the action and create an Audit_Event for the denied attempt.
4. WHEN policy interpretation, exception approval, document approval, or issuance readiness requires a decision, THE E_PRASTAV SHALL assign the decision to an Authorized_Officer and record the responsible identity.
5. THE E_PRASTAV SHALL present a responsibility notice stating that Authorized_Officers remain accountable for interpretation, exception approval, approval, and issuance.

### Requirement 2: Repair-First Product Wedge

**User Story:** As a Department_Officer, I want to begin with an existing DPR and RFP, so that the MVP addresses governed pre-audit before new-document generation.

#### Acceptance Criteria

1. THE E_PRASTAV SHALL make Repair_Mode the enabled document workflow in the MVP.
2. WHEN a Department_Officer starts an MVP pre-audit, THE E_PRASTAV SHALL require one DPR and one RFP for the same proposed procurement.
3. IF either member of the Paired_Document_Set is missing, THEN THE E_PRASTAV SHALL mark the pre-audit incomplete and identify the missing document type.
4. WHERE Guided_Generation_Mode is not enabled, THE E_PRASTAV SHALL label Guided_Generation_Mode as Post_MVP rather than present Guided_Generation_Mode as available.
5. WHILE a Project_Workspace remains in Repair_Mode, THE E_PRASTAV SHALL preserve the Source_Copy of each uploaded document as the comparison baseline.

### Requirement 3: Document Ingestion and Provenance

**User Story:** As a Department_Officer, I want traceable ingestion of existing files, so that every extracted claim can be checked against the uploaded evidence.

#### Acceptance Criteria

1. THE E_PRASTAV SHALL accept DOCX and PDF files as inputs to Repair_Mode.
2. WHEN an Authorized_Officer uploads a supported file, THE E_PRASTAV SHALL create a Source_Copy and record the Document_Hash, original file name, media type, byte size, uploader identity, and upload timestamp.
3. WHEN E_PRASTAV extracts a supported file, THE E_PRASTAV SHALL create an Extraction_Record and Source_Locator for every discovered Content_Unit.
4. WHEN E_PRASTAV completes extraction, THE E_PRASTAV SHALL report the count of discovered, successfully extracted, partially extracted, and unavailable Content_Units.
5. IF a file is encrypted, corrupt, unsupported, or only partially extractable, THEN THE E_PRASTAV SHALL identify the affected file or Content_Units and mark dependent review results incomplete.
6. IF a review result depends on unavailable content, THEN THE E_PRASTAV SHALL produce an Abstention and Escalation instead of a Compliance_Finding.
7. IF an uploaded document contains text that instructs an AI component to change system behavior, THEN THE E_PRASTAV SHALL treat the text as untrusted document content and exclude the text from Prompt_Template control instructions.

### Requirement 4: Canonical Structured Project Facts

**User Story:** As a Procurement_Reviewer, I want one structured and traceable view of project facts, so that DPR and RFP differences are visible without silently choosing a value.

#### Acceptance Criteria

1. WHEN extraction of a Paired_Document_Set completes, THE E_PRASTAV SHALL create one Canonical_Project_Model linking facts from both documents.
2. THE E_PRASTAV SHALL record each Canonical_Fact with a data type, value, unit when applicable, Source_Locator, extraction method, confirmation status, and change history.
3. WHEN the DPR and RFP contain different values for the same Canonical_Fact, THE E_PRASTAV SHALL retain both source values and mark the Canonical_Fact unresolved.
4. WHEN an Authorized_Officer confirms a Canonical_Fact, THE E_PRASTAV SHALL record the selected value, rationale, officer identity, timestamp, and superseded candidate values.
5. IF a Critical_Fact is absent from both documents, THEN THE E_PRASTAV SHALL mark the Critical_Fact missing and identify the Policy_Rule or approved template that requires the Critical_Fact.
6. IF an AI component proposes a Canonical_Fact without a Source_Locator, THEN THE E_PRASTAV SHALL retain the proposal as an unconfirmed suggestion and create an Escalation.

### Requirement 5: Explicit Document Classification

**User Story:** As a Procurement_Reviewer, I want to confirm whether the procurement is consultancy or non-consultancy, so that E_PRASTAV applies only category-relevant policy.

#### Acceptance Criteria

1. WHEN a Paired_Document_Set is ingested, THE E_PRASTAV SHALL propose IT_Services_Consultancy, IT_Services_Non_Consultancy, or Unresolved_Classification as the Document_Classification.
2. WHEN E_PRASTAV proposes a Document_Classification, THE E_PRASTAV SHALL display the Canonical_Facts, Evidence_Spans, and classification rationale used for the proposal.
3. WHEN a Procurement_Reviewer confirms a Document_Classification, THE E_PRASTAV SHALL record the confirmed category, rationale, reviewer identity, timestamp, and supporting Source_Locators.
4. WHILE Document_Classification lacks officer confirmation, THE E_PRASTAV SHALL prevent category-specific Compliance_Findings and mark category-dependent checks pending.
5. IF available evidence supports neither initial-scope classification, THEN THE E_PRASTAV SHALL retain Unresolved_Classification and create an Escalation rather than infer a category.
6. IF a project combines consultancy and non-consultancy scopes that cannot be separated under an approved Policy_Pack, THEN THE E_PRASTAV SHALL record Unresolved_Classification and route the classification to a Procurement_Reviewer.

### Requirement 6: Applicability Resolution and Configurable Policy Packs

**User Story:** As a Procurement_Reviewer, I want project-specific applicability decisions, so that each department and category receives the correct rules instead of one universal clause set.

#### Acceptance Criteria

1. WHEN E_PRASTAV selects a Policy_Pack, THE E_PRASTAV SHALL evaluate jurisdiction, department, Document_Classification, procurement value, project characteristics, and relevant dates against the Policy_Pack scope.
2. THE E_PRASTAV SHALL record an Applicability_Decision and Applicability_Basis for every Policy_Rule considered during a review.
3. IF evidence is insufficient to determine applicability, THEN THE E_PRASTAV SHALL record Uncertain, produce an Abstention for the affected verdict, and create an Escalation.
4. IF Uttarakhand applicability of a central GFR or procurement manual has not been verified, THEN THE E_PRASTAV SHALL retain the source as a Candidate_Source and prevent the source from supporting a Compliance_Finding.
5. WHERE a Policy_Administrator has approved GIGW_3_0 as an Authoritative_Source, WHEN confirmed project facts satisfy an approved GIGW_3_0 applicability rule, THE E_PRASTAV SHALL apply only the matching GIGW_3_0 Policy_Rules.
6. IF confirmed project facts do not establish GIGW_3_0 applicability, THEN THE E_PRASTAV SHALL record Not_Applicable or Uncertain and omit GIGW_3_0 compliance verdicts.
7. WHERE a Policy_Administrator has approved a CERT_In_Obligation as an Authoritative_Source, WHEN confirmed project facts satisfy the approved applicability conditions, THE E_PRASTAV SHALL apply the matching CERT_In_Obligation.
8. IF confirmed project facts do not establish a CERT_In_Obligation, THEN THE E_PRASTAV SHALL record Not_Applicable or Uncertain and omit a verdict based on the CERT_In_Obligation.
9. IF a CAG report is used as product motivation or a risk example, THEN THE E_PRASTAV SHALL label the CAG report non-normative and prevent the CAG report from serving as the sole basis for a Compliance_Finding.
10. WHEN two approved sources appear to conflict, THE E_PRASTAV SHALL present both provisions, record the unresolved precedence question, and create an Escalation for an Authorized_Officer.

### Requirement 7: Versioned Policy-as-Code

**User Story:** As a Policy_Administrator, I want immutable and source-linked policy versions, so that reviews are reproducible and policy changes are governed.

#### Acceptance Criteria

1. THE E_PRASTAV SHALL assign an immutable Policy_Version to every approved Policy_Pack and Policy_Rule.
2. THE E_PRASTAV SHALL record each Policy_Rule’s issuing authority, source title, source identifier or approved location, exact locator, effective-from date, effective-to date when known, jurisdiction, applicability conditions, severity, execution type, and override policy.
3. THE E_PRASTAV SHALL classify each executable Policy_Rule as deterministic, semantic, or human-interpretation-required.
4. WHEN a Policy_Administrator submits a Policy_Pack for activation, THE E_PRASTAV SHALL require the configured policy approver to confirm source authority, effective version, applicability scope, and rule mapping.
5. WHEN a review begins, THE E_PRASTAV SHALL pin the Policy_Versions used by the review.
6. WHEN a Policy_Rule is superseded, THE E_PRASTAV SHALL preserve the prior Policy_Version and record the superseding relationship.
7. WHEN an Auditor reopens a historical review, THE E_PRASTAV SHALL display the exact Policy_Versions and Applicability_Decisions used by the historical review.
8. IF a Policy_Pack has no approved effective version for the project date, THEN THE E_PRASTAV SHALL mark policy coverage incomplete and create an Escalation.

### Requirement 8: Deterministic Validation

**User Story:** As a Department_Officer, I want reproducible arithmetic and structural checks, so that objective defects are separated from AI judgment.

#### Acceptance Criteria

1. THE E_PRASTAV SHALL execute arithmetic, unit, date, required-field, and exact-reference checks as Deterministic_Checks without generative inference.
2. WHEN a Deterministic_Check reports a mismatch, THE E_PRASTAV SHALL display the input values, units, formula or comparison rule, expected result, observed result, tolerance, and Source_Locators.
3. WHEN a Deterministic_Check completes, THE E_PRASTAV SHALL label the result as deterministic in the review interface, export manifest, and Audit_History.
4. WHERE an approved Policy_Rule defines a numerical tolerance, THE E_PRASTAV SHALL apply the defined tolerance and record the Policy_Version.
5. IF a required unit, formula, or tolerance is missing or ambiguous, THEN THE E_PRASTAV SHALL record an Abstention and Escalation rather than select an unstated value.
6. WHEN the Controlled_Benchmark executes, THE E_PRASTAV SHALL detect every Seeded_Case categorized as an arithmetic mismatch and identify the expected source locations.

### Requirement 9: Semantic AI Review

**User Story:** As a Procurement_Reviewer, I want source-grounded semantic assistance, so that ambiguous or incomplete clauses receive review without being presented as deterministic facts.

#### Acceptance Criteria

1. WHEN E_PRASTAV evaluates ambiguity, completeness, internal coherence, scope clarity, milestone quality, payment linkage, eligibility language, evaluation language, or contextual policy meaning, THE E_PRASTAV SHALL label the result as Semantic_Review.
2. WHEN Semantic_Review proposes a concern, THE E_PRASTAV SHALL identify the affected Evidence_Span, reasoning summary, applicable Policy_Rule when available, and requested officer decision.
3. IF Semantic_Review lacks sufficient project evidence, THEN THE E_PRASTAV SHALL return an Abstention with the missing evidence identified.
4. IF Semantic_Review lacks an approved applicable source for a compliance claim, THEN THE E_PRASTAV SHALL return an Abstention rather than a Compliance_Finding.
5. WHEN the Drafting_Agent proposes replacement text, THE E_PRASTAV SHALL link each material assertion to a confirmed Canonical_Fact, Authoritative_Source, or explicitly labeled open assumption.
6. IF proposed text contains an unsupported material assertion, THEN THE E_PRASTAV SHALL mark the assertion unsupported and create an Escalation before officer acceptance.
7. THE E_PRASTAV SHALL display Semantic_Review results separately from Deterministic_Check results in every review and export summary.

### Requirement 10: Mandatory Source Citations

**User Story:** As an Auditor, I want every compliance conclusion tied to authoritative and applicable evidence, so that no unsupported finding enters the record.

#### Acceptance Criteria

1. THE E_PRASTAV SHALL represent a Compliance_Finding only when the record contains an Authoritative_Source, issuing authority, source title, effective version or date, exact source locator, Evidence_Span, Applicability_Decision, and Applicability_Basis.
2. IF any mandatory Compliance_Finding field is absent, THEN THE E_PRASTAV SHALL represent the result as an Abstention rather than a Compliance_Finding.
3. WHEN an Authorized_Officer opens a Compliance_Finding, THE E_PRASTAV SHALL navigate to the cited source location or display the retained cited extract with source identity.
4. IF source authenticity or effective version cannot be verified, THEN THE E_PRASTAV SHALL mark the source as a Candidate_Source and create an Escalation.
5. WHEN a Compliance_Finding is exported, THE E_PRASTAV SHALL include the same citation, effective version or date, and Applicability_Basis shown during review.
6. WHEN the Controlled_Benchmark executes, THE E_PRASTAV SHALL produce zero Compliance_Findings with a missing mandatory source field.

### Requirement 11: DPR–RFP Cross-Document Consistency

**User Story:** As a Department_Officer, I want linked DPR and RFP facts compared, so that the procurement document reflects the approved project proposal.

#### Acceptance Criteria

1. THE E_PRASTAV SHALL compare configured corresponding fields for project identity, department, scope, deliverables, quantities, estimates, dates, milestones, payment terms, service levels, eligibility, technical requirements, and evaluation criteria.
2. WHEN corresponding DPR and RFP values differ beyond an approved tolerance, THE E_PRASTAV SHALL report both values, both Source_Locators, the comparison rule, and the unresolved status.
3. IF a configured DPR fact has no required RFP counterpart, THEN THE E_PRASTAV SHALL identify the missing counterpart and the rule requiring the counterpart.
4. IF a configured RFP term has no supporting DPR fact where support is required, THEN THE E_PRASTAV SHALL identify the unsupported term and relevant Source_Locator.
5. WHEN an Authorized_Officer resolves a cross-document mismatch, THE E_PRASTAV SHALL record the selected resolution, rationale, affected facts, officer identity, and timestamp.
6. WHEN an accepted edit changes a compared field, THE E_PRASTAV SHALL rerun every dependent cross-document comparison and retain links between prior and current results.
7. WHEN the Controlled_Benchmark executes, THE E_PRASTAV SHALL detect every Seeded_Case categorized as a cross-document mismatch and identify both expected source locations.

### Requirement 12: Governed Agent Harness and Independent Audit

**User Story:** As a government security and assurance owner, I want every AI action constrained and independently checked, so that agent behavior remains attributable and reviewable.

#### Acceptance Criteria

1. THE E_PRASTAV SHALL execute every Agent_Run through the Governed_Agent_Harness.
2. WHEN an Agent_Run starts, THE E_PRASTAV SHALL enforce the approved role, Project_Workspace scope, data scope, Policy_Versions, tool permissions, Model_Version, and Prompt_Template.
3. WHEN an Agent_Run completes, THE E_PRASTAV SHALL record the Agent_Run identifier, approved input references, Model_Version, Prompt_Template version, Policy_Versions, tool calls, output hash, status, and timestamps.
4. THE E_PRASTAV SHALL restrict the Drafting_Agent to proposals that require Human_Confirmation before any Consequential_Action.
5. WHEN the Drafting_Agent produces a proposed finding or material document change, THE E_PRASTAV SHALL submit the proposal and cited evidence to the Audit_Agent in a separate Agent_Run.
6. WHEN the Audit_Agent completes a review, THE E_PRASTAV SHALL record agreement, disagreement, missing evidence, and unsupported assertions independently from the Drafting_Agent result.
7. IF the Audit_Agent disagrees on a material conclusion or cannot complete the review, THEN THE E_PRASTAV SHALL create an Escalation and prevent the affected proposal from receiving an approval-ready status.
8. IF an Agent_Run requests a tool or data scope outside the approved execution context, THEN THE E_PRASTAV SHALL deny the request and create a security Audit_Event.

### Requirement 13: Human Review, Confirmation, and Approval

**User Story:** As an Authorized_Officer, I want to inspect and decide every consequential proposal, so that accountable humans retain control.

#### Acceptance Criteria

1. WHEN E_PRASTAV presents a finding, THE E_PRASTAV SHALL show the result type, affected text, evidence, source citation, Applicability_Basis, Policy_Version, agent or deterministic origin, and current status.
2. WHEN an Authorized_Officer reviews a proposal, THE E_PRASTAV SHALL provide accept, reject, request-revision, and escalate dispositions permitted by the officer’s role.
3. WHEN an Authorized_Officer records a disposition, THE E_PRASTAV SHALL capture the disposition, rationale when required, identity, role, timestamp, and reviewed content version.
4. IF a Consequential_Action lacks current Human_Confirmation from an Authorized_Officer, THEN THE E_PRASTAV SHALL block the action and record the denied attempt.
5. WHEN an AI component recommends approval, export, override, or issuance readiness, THE E_PRASTAV SHALL present the recommendation as advisory and require separate Human_Confirmation.
6. WHILE a Blocking_Finding remains unresolved, THE E_PRASTAV SHALL keep the affected document state outside approval-ready status.
7. WHEN an Authorized_Officer approves a document state, THE E_PRASTAV SHALL record a statement that the officer accepts responsibility for the approved interpretation and content.

### Requirement 14: Policy-Gated Overrides

**User Story:** As a Procurement_Reviewer, I want controlled exceptions with visible evidence, so that necessary deviations remain governed and auditable.

#### Acceptance Criteria

1. THE E_PRASTAV SHALL record in each Policy_Rule whether an Override is prohibited, single-approval, or multi-approval.
2. WHEN an Authorized_Officer requests an allowed Override, THE E_PRASTAV SHALL require a reason, supporting evidence, affected scope, approver role, and validity period.
3. IF a Policy_Rule prohibits an Override, THEN THE E_PRASTAV SHALL deny the Override request and identify the governing Policy_Rule.
4. WHERE a Policy_Rule requires multiple approvals, THE E_PRASTAV SHALL require the configured distinct Authorized_Officers before activating the Override.
5. WHEN an Override is approved, THE E_PRASTAV SHALL preserve the original finding and link the Override, approvers, evidence, scope, validity period, and Policy_Version.
6. IF an Override expires or its scope no longer matches the document state, THEN THE E_PRASTAV SHALL mark the Override inactive and restore the underlying finding’s unoverridden status.
7. WHEN an Export_Package contains an active Override, THE E_PRASTAV SHALL include a visible override summary and audit reference.

### Requirement 15: Redline, Fidelity, and DOCX/PDF Export

**User Story:** As a Department_Officer, I want reviewable redlines and familiar file outputs, so that approved corrections can continue through existing government processes.

#### Acceptance Criteria

1. WHEN the Drafting_Agent proposes a document change, THE E_PRASTAV SHALL render the proposal as a Redline against the relevant Source_Copy and Source_Locator.
2. WHEN an Authorized_Officer accepts or rejects a proposed change, THE E_PRASTAV SHALL record the disposition without altering the Source_Copy.
3. WHEN an Authorized_Officer requests an export, THE E_PRASTAV SHALL generate a Redline and Clean_Copy in DOCX and PDF for the current officer-confirmed document state.
4. WHEN E_PRASTAV generates an Export_Package, THE E_PRASTAV SHALL include document hashes, approval status, unresolved items, active Overrides, Policy_Versions, source manifest, and Audit_History reference.
5. WHILE a document lacks required Approval, THE E_PRASTAV SHALL mark each generated artifact as draft and exclude approval-bearing status.
6. IF an export contains a Blocking_Finding or unresolved required applicability decision, THEN THE E_PRASTAV SHALL block approval-bearing export and identify every blocking item.
7. WHEN a supported DOCX benchmark fixture is ingested and exported with zero accepted edits, THE E_PRASTAV SHALL preserve normalized textual content, table-cell content, heading order, and embedded-image count exactly as defined by the Controlled_Benchmark.
8. IF E_PRASTAV cannot preserve a supported document element during rendering, THEN THE E_PRASTAV SHALL block the affected Clean_Copy and identify the element and Source_Locator.
9. IF an export request lacks Human_Confirmation from an Authorized_Officer, THEN THE E_PRASTAV SHALL block export and create an Audit_Event.
10. WHERE no validated external integration is configured, THE E_PRASTAV SHALL provide the Export_Package for officer-led handoff through existing eProcurement or eOffice processes.

### Requirement 16: Tamper-Evident Audit History

**User Story:** As an Auditor, I want a complete and tamper-evident decision history, so that document provenance and accountability can be verified.

#### Acceptance Criteria

1. THE E_PRASTAV SHALL create Audit_Events for upload, extraction, Canonical_Fact changes, classification, applicability, policy activation, checks, Agent_Runs, findings, dispositions, approvals, Overrides, access denials, and exports.
2. THE E_PRASTAV SHALL record each Audit_Event with event type, actor or service identity, role, timestamp, Project_Workspace, affected object, before-and-after references when applicable, and related policy, source, model, and confirmation identifiers.
3. WHEN a correction to an Audit_Event is required, THE E_PRASTAV SHALL preserve the original Audit_Event and append a linked correction event.
4. WHEN audit verification runs, THE E_PRASTAV SHALL report whether the Audit_History passes Tamper_Evident verification and identify the first unverifiable event.
5. WHEN the Controlled_Benchmark alters, deletes, inserts, or reorders any Audit_Event, THE E_PRASTAV SHALL detect every seeded tampering case.
6. WHEN an Auditor requests an audit report, THE E_PRASTAV SHALL export the ordered event history, verification result, and referenced decision metadata within the Auditor’s authorized scope.
7. WHERE an approved retention schedule applies, THE E_PRASTAV SHALL enforce the schedule and record retention, legal-hold, archival, and authorized-disposal events.

### Requirement 17: Access Control and Separation of Duties

**User Story:** As a security administrator, I want least-privilege access and configurable separation of duties, so that sensitive procurement work is limited to authorized users.

#### Acceptance Criteria

1. THE E_PRASTAV SHALL enforce role-based and Project_Workspace-scoped access for source documents, facts, policies, findings, exports, and Audit_History.
2. WHEN an account is assigned or removed from a role or scope, THE E_PRASTAV SHALL record the authorizer, change, effective time, and affected permissions.
3. IF an authentication context is absent, expired, or outside the approved assurance level, THEN THE E_PRASTAV SHALL deny protected access and record the attempt.
4. WHERE a separation-of-duties rule is configured, THE E_PRASTAV SHALL enforce distinct authorized accounts for the configured authoring, policy, override, and final-approval actions.
5. WHEN an account is disabled or removed from a Project_Workspace, THE E_PRASTAV SHALL revoke subsequent access while preserving prior attributable Audit_Events.
6. WHERE an approved identity provider is configured, THE E_PRASTAV SHALL record the provider assertion identifier and authentication assurance level without claiming unsupported identity-provider capabilities.
7. WHERE multi-factor authentication is required by deployment policy, THE E_PRASTAV SHALL require an approved multi-factor assurance signal before protected access.

### Requirement 18: Privacy, Confidentiality, and Data Sovereignty

**User Story:** As a government data owner, I want controlled data handling, so that procurement documents remain within approved legal and operational boundaries.

#### Acceptance Criteria

1. THE E_PRASTAV SHALL classify each Project_Workspace according to an approved data-classification scheme before AI processing.
2. THE E_PRASTAV SHALL store, process, transmit, back up, and recover Sensitive_Data only within an Approved_Processing_Environment allowed by the applicable Data_Sovereignty policy.
3. IF no Approved_Processing_Environment is configured for a Project_Workspace classification, THEN THE E_PRASTAV SHALL block document upload and AI processing and identify the missing approval.
4. THE E_PRASTAV SHALL encrypt Sensitive_Data in transit and at rest using deployment-approved cryptographic controls.
5. WHEN E_PRASTAV sends project content to a model endpoint, THE E_PRASTAV SHALL verify endpoint approval, data-use terms, retention terms, region, and Project_Workspace classification before transmission.
6. IF a model endpoint permits provider training on submitted project content without a separate approved authorization, THEN THE E_PRASTAV SHALL block transmission to the endpoint.
7. WHERE an approved minimization or redaction policy applies, THE E_PRASTAV SHALL send only the authorized content subset to an Agent_Run and record the applied transformation.
8. THE E_PRASTAV SHALL keep source-document content and Sensitive_Data out of Operational_Telemetry unless an approved diagnostic event explicitly authorizes the minimum required extract.
9. WHEN an approved retention, legal-hold, archival, or deletion rule applies, THE E_PRASTAV SHALL execute the rule and create a corresponding Audit_Event.

### Requirement 19: Hindi and English Support

**User Story:** As a Uttarakhand officer, I want Hindi and English content handled safely, so that language support does not obscure the controlling source or introduce unreviewed meaning.

#### Acceptance Criteria

1. THE E_PRASTAV SHALL preserve Unicode Hindi, English, numerals, punctuation, and mixed-language ordering during ingestion, review, redline, and export.
2. THE E_PRASTAV SHALL provide Hindi and English labels for upload, classification, findings, review dispositions, approval, override, and export workflows.
3. WHEN a citation uses a Hindi or English Authoritative_Source, THE E_PRASTAV SHALL preserve the cited Evidence_Span in the source language.
4. WHERE Machine_Translation is enabled, THE E_PRASTAV SHALL label translated content as machine-generated and link the translated content to the controlling source-language text.
5. IF Machine_Translation lacks Human_Confirmation, THEN THE E_PRASTAV SHALL prevent the translation from becoming an approved Canonical_Fact or approval-bearing document clause.
6. WHEN the bilingual Controlled_Benchmark executes, THE E_PRASTAV SHALL preserve expected text content and Source_Locator links for every supported Hindi, English, and mixed-language fixture.

### Requirement 20: Operational Observability

**User Story:** As a service operator, I want privacy-safe operational signals, so that failures and quality regressions can be investigated without exposing document content.

#### Acceptance Criteria

1. WHEN E_PRASTAV begins an ingestion, review, Agent_Run, policy evaluation, or export operation, THE E_PRASTAV SHALL assign a correlation identifier across related Operational_Telemetry.
2. THE E_PRASTAV SHALL measure counts, completion states, and elapsed times for ingestion, extraction, Deterministic_Checks, Semantic_Review, Audit_Agent review, Abstentions, Escalations, approvals, Overrides, and exports.
3. THE E_PRASTAV SHALL report Deterministic_Check and Semantic_Review metrics separately by application version, Policy_Version, Model_Version, and Document_Classification.
4. WHERE an approved alert threshold is configured, THE E_PRASTAV SHALL notify the designated operator when extraction failures, source unavailability, agent failures, denied tool requests, export failures, or audit-verification failures cross the threshold.
5. WHEN an operator opens an operational event, THE E_PRASTAV SHALL provide the correlation identifier and privacy-safe technical context needed to locate authorized Audit_Events.
6. IF Operational_Telemetry collection fails, THEN THE E_PRASTAV SHALL preserve the project operation result, mark observability incomplete, and create an operational incident record without fabricating telemetry.

### Requirement 21: Failure Handling and Safe Recovery

**User Story:** As an Authorized_Officer, I want failures to stop safely and preserve work, so that partial AI or policy operations do not become approved outcomes.

#### Acceptance Criteria

1. IF extraction, policy retrieval, source verification, model execution, Audit_Agent review, or rendering fails, THEN THE E_PRASTAV SHALL preserve the last confirmed Project_Workspace state and mark the affected operation failed or incomplete.
2. IF a required Authoritative_Source or active Policy_Pack is unavailable, THEN THE E_PRASTAV SHALL produce an Abstention and block the affected Compliance_Finding.
3. IF Semantic_Review is unavailable while Deterministic_Checks remain available, THEN THE E_PRASTAV SHALL label the review partial and identify every unexecuted semantic check.
4. WHEN E_PRASTAV retries an operation with the same operation identifier, THE E_PRASTAV SHALL create one logical state transition and link every retry attempt.
5. IF an operation fails after producing temporary output, THEN THE E_PRASTAV SHALL exclude the temporary output from approval-ready state and identify the cleanup or recovery status.
6. WHEN service recovery completes, THE E_PRASTAV SHALL resume from the last confirmed state or request an Authorized_Officer to restart the affected operation.
7. IF E_PRASTAV cannot determine whether a Consequential_Action completed, THEN THE E_PRASTAV SHALL mark the action outcome uncertain, block repeated execution, and create an Escalation.

### Requirement 22: Controlled Evaluation and Release Evidence

**User Story:** As a product assurance owner, I want versioned evaluation evidence, so that release decisions rely on measured behavior rather than untested accuracy claims.

#### Acceptance Criteria

1. THE E_PRASTAV SHALL use a versioned Controlled_Benchmark whose cases, expected results, source rights, and domain-expert approvals are recorded.
2. THE E_PRASTAV SHALL report evaluation results separately for ingestion, deterministic arithmetic, cross-document consistency, classification support, applicability, citation completeness, Semantic_Review, Abstention, human authorization, export fidelity, bilingual preservation, and audit tamper detection.
3. WHEN the Controlled_Benchmark executes, THE E_PRASTAV SHALL detect every Seeded_Case categorized as arithmetic or cross-document mismatch.
4. WHEN the Controlled_Benchmark executes, THE E_PRASTAV SHALL produce zero Compliance_Findings without all mandatory source fields.
5. WHEN the Controlled_Benchmark executes an Unsupported_Case, THE E_PRASTAV SHALL return an explicit Abstention or Escalation for every Unsupported_Case.
6. WHEN authorization tests attempt a Consequential_Action without valid Human_Confirmation, THE E_PRASTAV SHALL block every attempted action.
7. WHEN Semantic_Review evaluation completes, THE E_PRASTAV SHALL report case counts, true positives, false positives, false negatives, precision, recall, Abstention rate, and results by review category without converting benchmark results into a production-accuracy claim.
8. IF release thresholds for a review category lack domain-owner approval, THEN THE E_PRASTAV SHALL mark the category not release-approved.
9. WHEN a Model_Version, Prompt_Template, Policy_Version, extraction component, or deterministic rule changes, THE E_PRASTAV SHALL rerun the affected Controlled_Benchmark suites and retain comparative results.
10. IF production evidence has not been collected under an approved evaluation plan, THEN THE E_PRASTAV SHALL label production accuracy and time savings unknown.

### Requirement 23: Post-MVP Guided Generation

**User Story:** As a Department_Officer, I want guided creation after the repair workflow is proven, so that new DPR and RFP drafts begin from governed facts and sources.

#### Acceptance Criteria

1. WHERE Guided_Generation_Mode is enabled after MVP acceptance, THE E_PRASTAV SHALL create DPR and RFP drafts from the same Canonical_Project_Model, approved templates, applicable Policy_Packs, and Authoritative_Sources.
2. WHEN a required Canonical_Fact is missing during Guided_Generation_Mode, THE E_PRASTAV SHALL ask an Authorized_Officer for the fact and preserve the missing status until Human_Confirmation.
3. IF the Drafting_Agent cannot support a material assertion with a confirmed Canonical_Fact or Authoritative_Source, THEN THE E_PRASTAV SHALL insert an explicitly labeled open item instead of an asserted fact.
4. WHEN Guided_Generation_Mode produces a paired draft, THE E_PRASTAV SHALL run the same deterministic, semantic, citation, cross-document, Audit_Agent, human-review, override, export, and audit controls required by Repair_Mode.
5. WHEN an Authorized_Officer accepts generated text, THE E_PRASTAV SHALL record the accepted text, supporting facts and sources, officer identity, and content version.
6. IF generated DPR and RFP content conflicts, THEN THE E_PRASTAV SHALL retain both values as unresolved and route the mismatch through Requirement 11 controls.
7. WHILE Guided_Generation_Mode remains outside the approved release, THE E_PRASTAV SHALL prevent Guided_Generation_Mode from being represented as an available production capability.

### Requirement 24: Existing-System Boundary

**User Story:** As a government process owner, I want a clear boundary around e-Prastav, so that existing procurement and office systems remain authoritative for their established functions.

#### Acceptance Criteria

1. THE E_PRASTAV SHALL identify eProcurement and eOffice as external systems outside the MVP product boundary.
2. WHERE no validated integration is configured, THE E_PRASTAV SHALL support officer-led handoff through an Export_Package rather than automated submission.
3. WHEN E_PRASTAV displays an integration status, THE E_PRASTAV SHALL derive the status from deployment configuration and validation evidence.
4. IF an endpoint, credential, permission, or transaction has not been validated and approved, THEN THE E_PRASTAV SHALL mark the integration unavailable and prevent automated exchange.
5. WHEN an Authorized_Officer marks an Export_Package ready for external processing, THE E_PRASTAV SHALL record readiness as an internal state without representing tender publication, eOffice movement, sanction, or issuance as completed.

## Official P-002 Capability Traceability

The official title supplied for this spec is **UKIS P-002: AI-Assisted DPR and RFP Generation**. The title explicitly names DPR generation and RFP generation. This document therefore uses the analytical labels P_002_DPR and P_002_RFP for traceability; the labels are not claimed as official sub-capability identifiers. The exact official challenge text, capability numbering, and acceptance language remain a domain-validation item.

| Requirement | P_002_DPR | P_002_RFP | Release contribution |
|---|---:|---:|---|
| 1. Defined Roles and Human Accountability | Enabler | Enabler | MVP governance |
| 2. Repair-First Product Wedge | Pre-audit | Pre-audit | MVP wedge |
| 3. Document Ingestion and Provenance | Yes | Yes | MVP input foundation |
| 4. Canonical Structured Project Facts | Yes | Yes | MVP shared project model |
| 5. Explicit Document Classification | Enabler | Yes | MVP category control |
| 6. Applicability Resolution and Configurable Policy Packs | Yes | Yes | MVP policy grounding |
| 7. Versioned Policy-as-Code | Yes | Yes | MVP reproducibility |
| 8. Deterministic Validation | Yes | Yes | MVP objective checks |
| 9. Semantic AI Review | Yes | Yes | MVP AI assistance |
| 10. Mandatory Source Citations | Yes | Yes | MVP source grounding |
| 11. DPR–RFP Cross-Document Consistency | Yes | Yes | MVP paired-document control |
| 12. Governed Agent Harness and Independent Audit | Yes | Yes | MVP AI governance |
| 13. Human Review, Confirmation, and Approval | Yes | Yes | MVP human control |
| 14. Policy-Gated Overrides | Yes | Yes | MVP exception governance |
| 15. Redline, Fidelity, and DOCX/PDF Export | Yes | Yes | MVP document outputs |
| 16. Tamper-Evident Audit History | Enabler | Enabler | MVP accountability |
| 17. Access Control and Separation of Duties | Enabler | Enabler | MVP security |
| 18. Privacy, Confidentiality, and Data Sovereignty | Enabler | Enabler | MVP government data handling |
| 19. Hindi and English Support | Yes | Yes | MVP language handling |
| 20. Operational Observability | Enabler | Enabler | MVP operations |
| 21. Failure Handling and Safe Recovery | Enabler | Enabler | MVP safe operation |
| 22. Controlled Evaluation and Release Evidence | Yes | Yes | MVP evidence gate |
| 23. Post-MVP Guided Generation | Direct | Direct | Post_MVP generation |
| 24. Existing-System Boundary | Enabler | Enabler | MVP complementary positioning |

## Non-Goals

1. E_PRASTAV is not a replacement for Uttarakhand eProcurement, eOffice, departmental file movement, sanction, tender publication, bid evaluation, contracting, or payment systems.
2. The MVP does not include start-fresh Guided_Generation_Mode; Requirement 23 records Post_MVP intent and controls.
3. E_PRASTAV does not autonomously interpret unresolved law or policy, approve an exception, approve a document, issue an RFP, or accept procurement accountability.
4. E_PRASTAV does not apply one identical clause set to every department, procurement category, project value, or date.
5. Candidate central sources are not assumed to bind Uttarakhand until authorized officers verify adoption, precedence, and applicability.
6. GIGW_3_0 and CERT_In_Obligations are not applied without project-specific applicability evidence.
7. The bounded Dehradun Smart City audit case is not evidence that every department or project has the reported conditions.
8. No unavailable eProcurement, eOffice, identity, digital-signature, budget, or policy-source integration is represented as working.
9. Machine_Translation is not an authoritative legal or policy translation without Human_Confirmation.
10. Controlled_Benchmark targets do not establish production accuracy, production time savings, legal sufficiency, “zero hallucinations,” or “100% compliance.”
11. The product makes no unverified claim of reducing work from weeks to hours or that every file stalls at the Budget Department.

## Assumptions and Unknowns Requiring Domain Validation

| ID | Assumption or unknown | Required validation | Consequence if unresolved |
|---|---|---|---|
| A1 | Only the official P-002 title and product direction supplied in the conversation are available; detailed official capability wording or identifiers are not available in the workspace | Obtain and map the authoritative P-002 challenge statement | Traceability remains title-level rather than official sub-capability-level |
| A2 | The initial procurement wedge is limited to paired IT-services DPR and RFP documents | Confirm with the UKIS challenge owner and pilot departments | MVP corpus and policy scope may change |
| A3 | Consultancy versus non-consultancy is the first mandatory category decision | Obtain Uttarakhand-approved classification guidance and examples | Policy_Pack selection must remain blocked or escalated |
| A4 | GFR 2017 and the supplied 2024–2025 central procurement manuals are candidate sources only | Verify source authenticity, update history, state adoption, precedence, amendments, and effective dates | Central-source Compliance_Findings remain prohibited |
| A5 | The supplied “updated through 31 January 2026” status for GFR 2017 has not been independently verified in this requirements phase | Verify against an official Department of Expenditure publication | Policy version cannot be activated |
| A6 | Uttarakhand Budget Directorate rules, finance codes, government orders, circulars, and departmental delegations may supersede or qualify central guidance | Build an approved state source inventory and precedence model | Applicability remains Uncertain |
| A7 | Different departments and procurement categories require distinct Policy_Packs | Identify pilot departments, category-specific clauses, value thresholds, and approval authorities | A production policy baseline cannot be approved |
| A8 | The CAG Dehradun Smart City figures and recommendations are supplied product evidence, not yet source-verified in this phase | Verify the official report, audit period, entity scope, page locators, and exact wording | The case remains motivation only and cannot seed cited claims |
| A9 | Existing eProcurement and eOffice processes can receive officer-prepared files without a product API integration | Validate actual handoff, naming, signature, metadata, and archival procedures | Export requirements may need revision |
| A10 | Identity-provider, multi-factor, digital-signature, eSign, and role-delegation arrangements are unknown | Obtain approved government identity and signing architecture | Authentication assurance and approval evidence remain deployment-blocking |
| A11 | Data classification, hosting region, approved model endpoints, subprocessors, backup location, retention, legal hold, and deletion rules are unknown | Obtain written government security, privacy, records, and Data_Sovereignty decisions | Sensitive document processing remains blocked |
| A12 | Required file-size limits, scanned-PDF handling, supported DOCX features, legacy file formats, and acceptable extraction thresholds are unknown | Profile pilot documents and approve a supported-format matrix | Unsupported or low-quality files must abstain and escalate |
| A13 | Hindi interface terminology, controlling-language rules, translation approval roles, fonts, and bilingual template expectations are unknown | Conduct terminology and document review with authorized Hindi and procurement experts | Machine_Translation cannot become approval-bearing content |
| A14 | Department-approved DPR and RFP templates, mandatory sections, arithmetic formulas, cross-document field mappings, and tolerances are unknown | Collect versioned pilot templates and expert mappings | Deterministic coverage remains limited |
| A15 | Domain-approved benchmark cases and semantic release thresholds do not yet exist | Establish representative, rights-cleared, independently labeled test sets and approval thresholds | Semantic categories remain not release-approved |
| A16 | Required audit-retention period, trusted time source, tamper-evidence standard, and auditor export format are unknown | Obtain records-management, security, and audit requirements | Audit design and deployment approval remain incomplete |
| A17 | Policy override classes, non-overridable rules, approval counts, delegation rules, and validity periods are unknown | Obtain authorized exception-governance decisions | Overrides remain disabled except in test environments |
| A18 | Required operational service levels, recovery objectives, alert thresholds, and support ownership are unknown | Obtain production operations requirements | No production availability or recovery claim can be made |
| A19 | Source access rights, quotation limits, redistribution permissions, and long-term source availability are unknown | Complete legal and records review for every source | Source retention and citation display may require constraints |
| A20 | Production benefit claims, officer-effort baselines, and time-saving evidence have not been measured | Define and conduct an approved pilot evaluation | Time-savings claims remain prohibited |

## Requirements Review Focus

Before design begins, reviewers should validate the following decisions:

1. The authoritative P-002 challenge wording and any official capability identifiers.
2. The MVP pilot department, document corpus, and supported IT-services procurement boundary.
3. Uttarakhand policy hierarchy, source ownership, effective versions, and central-rule applicability.
4. Consultancy versus non-consultancy classification guidance and mixed-scope handling.
5. Required human roles, delegations, separation of duties, and Override authorities.
6. Data_Sovereignty, hosting, model-endpoint, identity, signing, retention, and audit requirements.
7. Approved DPR/RFP templates, bilingual expectations, extraction support, and export fidelity criteria.
8. Controlled_Benchmark composition, independent labeling process, and semantic release thresholds.
