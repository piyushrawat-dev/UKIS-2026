# Implementation Plan: e-Prastav Foundation

## Overview

This plan is limited to research governance, public-source verification, problem framing, product definition, conceptual diagrams, evaluation definitions, and team decision material. It does not authorize application engineering. Tasks may create or edit Markdown, JSON research records, CSV research templates, Mermaid source, repository navigation, and documentation-validation scripts inside the existing `e-prastav/` scaffold.

The plan preserves the completed scaffold task and replaces the prior executable engineering backlog. Every public factual claim must resolve through the claim and source registers. Unknown, inferred, hypothetical, competitor-published, bounded, and product-target statements must remain visibly distinct from verified public facts and official requirements.

## Tasks

- [x] 1. Preserve the completed repository scaffold
  - [x] 1.1 Create the designed directory tree and minimum technical README placeholders
    - **Targets:** `e-prastav/repository-tree.json`, `e-prastav/scripts/validate-tree.mjs`, and the existing README and `.gitkeep` paths enumerated by `repository-tree.json`.
    - **Expected information:** Retain the existing directory ownership boundaries and placeholder files without adding application behavior. This exact leaf title and completion state are retained for `tasks.meta.json` compatibility.
    - **Validate:** Use the historical scaffold check, `node scripts/validate-tree.mjs repository-tree.json`, from `e-prastav/`; Task 16 refreshes the manifest for the completed foundation document set.
    - _Requirements: 2.1, 2.4, 22.1, 23.7_

- [ ] 2. Establish the command center
  - [x] 2.1 Create foundation navigation, mission, and project status
    - **Depends on:** 1.1
    - **Targets:** `e-prastav/docs/00-command-center/README.md`, `e-prastav/docs/00-command-center/mission-and-status.md`.
    - **Expected information:** A concise mission, foundation-only scope, current phase, completed and pending deliverables, document owners, update dates, formal-spec links, and navigation to every planned foundation area. State that application implementation is deferred.
    - **Validate:** Follow every internal link from the command-center index, confirm each destination is either present or explicitly labeled planned, and confirm the status page contains no claim that an MVP, integration, policy pack, or production capability exists.
    - _Requirements: 1.5, 2.1, 2.4, 23.7, 24.1_

  - [~] 2.2 Define evidence rules, source status, unknowns, decisions, and validation gates
    - **Depends on:** 2.1, 3.2
    - **Targets:** `e-prastav/docs/00-command-center/source-status-legend.md`, `e-prastav/docs/00-command-center/evidence-rules.md`, `e-prastav/docs/00-command-center/assumptions-and-unknowns.md`, `e-prastav/docs/00-command-center/decision-log.md`, `e-prastav/docs/00-command-center/validation-gates.md`.
    - **Expected information:** Use the closed status vocabulary from Task 3; define claim-to-source rules, locator and access-date requirements, licensing-safe paraphrase rules, unknown handling, decision owners, reversible decision records, and gates for P-002 traceability, policy authority, state roles, data sovereignty, file support, language, evaluation, and external-system boundaries.
    - **Validate:** Confirm all eight evidence statuses have one definition and one allowed-use rule; every assumption has an owner, validation action, and consequence; every decision has status and date; and no gate is marked passed without a supporting claim ID.
    - _Requirements: 6.3, 6.4, 6.9, 6.10, 7.2, 22.1, 22.8, 22.10, 24.3_

- [ ] 3. Create research and claim governance
  - [ ] 3.1 Define source-record and claim-record schemas with a closed evidence vocabulary
    - **Depends on:** 1.1
    - **Targets:** `e-prastav/research/source-register/README.md`, `e-prastav/research/source-register/evidence-statuses.md`, `e-prastav/research/source-register/source-record.schema.json`, `e-prastav/research/source-register/claim-record.schema.json`.
    - **Expected information:** Define stable `SRC-*` and `CLM-*` identifiers; publisher, title, URL, document/version date, access date, exact locator, jurisdiction, rights/paraphrase note, verification method, scope limitation, and supersession fields. Both schemas must use the closed statuses `VERIFIED_PUBLIC_FACT`, `BOUNDED_EVIDENCE`, `OFFICIAL_REQUIREMENT`, `COMPETITOR_CLAIM`, `INFERENCE`, `HYPOTHESIS`, `PRODUCT_TARGET`, and `UNKNOWN`.
    - **Validate:** JSON-parse both schemas; confirm the status enum contains exactly the eight required values; confirm URL, date/access-date, locator, scope, and rights fields cannot be silently omitted for public evidence; and confirm an official source cannot imply Uttarakhand applicability without an explicit jurisdiction/applicability field.
    - _Requirements: 6.2, 6.4, 6.9, 7.2, 10.1, 10.4, 22.1_

  - [~] 3.2 Create partitioned source and claim registers with usage examples
    - **Depends on:** 3.1
    - **Targets:** `e-prastav/research/source-register/registry-usage.md`, `e-prastav/research/source-register/records/governance.sources.json`, `e-prastav/research/source-register/records/governance.claims.json`.
    - **Expected information:** Explain topic-partitioned `*.sources.json` and `*.claims.json` registers, uniqueness rules, source-to-claim cardinality, supersession, conflicting evidence, inaccessible-source handling, paragraph-level `[CLM-*]` citations, and examples for all eight statuses. Examples must be fictional or about the governance format itself.
    - **Validate:** Resolve every example claim to an existing example source or an allowed source-free status; reject duplicate IDs; verify that inference, hypothesis, product target, and unknown examples cannot be rendered as verified fact; and verify that bounded evidence carries an explicit population/time/scope limit.
    - _Requirements: 6.2, 6.3, 6.9, 10.1, 10.2, 22.1, 22.10_

- [ ] 4. Build the official problem foundation
  - [~] 4.1 Verify the official UKIS P-002 capability and acceptance context
    - **Depends on:** 3.2
    - **Targets:** `e-prastav/research/policy-notes/ukis-p002-official-foundation.md`, `e-prastav/research/source-register/records/ukis-p002.sources.json`, `e-prastav/research/source-register/records/ukis-p002.claims.json`.
    - **Expected information:** Record the official portal/page identity, P-002 identifier, exact published capability title, acceptance/publication context, source date, access date, stable link, and page/section locator. Separate exact official wording from licensing-safe paraphrase and mark any unavailable acceptance detail `UNKNOWN`.
    - **Validate:** Open each public link, match the P-002 identifier and title to the cited locator, resolve every factual paragraph to a claim ID, and confirm the note does not infer winning status, implementation quality, or unstated acceptance criteria.
    - _Requirements: 2.1, 2.4, 22.1, 22.10, 23.7_

  - [~] 4.2 Verify Uttarakhand public institution and external-system boundaries
    - **Depends on:** 3.2
    - **Targets:** `e-prastav/research/policy-notes/uttarakhand-public-boundaries.md`, `e-prastav/research/source-register/records/uttarakhand-boundaries.sources.json`, `e-prastav/research/source-register/records/uttarakhand-boundaries.claims.json`.
    - **Expected information:** Document only publicly stated functions and boundaries of Uttarakhand eProcurement and the Budget Directorate, with source dates, links, access dates, locators, and limitations. Record eOffice only to the extent an official public source supports the statement. Keep API availability, document handoff, internal routing, and approval behavior unknown unless verified.
    - **Validate:** Confirm each institutional statement uses an official public source where available, each unsupported operational detail is absent or `UNKNOWN`, and no passage claims a live eProcurement/eOffice integration or that E_PRASTAV replaces either external system.
    - _Requirements: 18.2, 24.1, 24.2, 24.3, 24.4, 24.5_

  - [~] 4.3 Verify central guidance categories and conditional digital obligations
    - **Depends on:** 3.2
    - **Targets:** `e-prastav/research/policy-notes/central-and-conditional-guidance.md`, `e-prastav/research/source-register/records/central-guidance.sources.json`, `e-prastav/research/source-register/records/central-guidance.claims.json`.
    - **Expected information:** Identify official Department of Expenditure GFR and procurement-manual categories and dates; record GIGW and CERT-In source identities only as conditionally relevant. Include links, publication/version dates, access dates, exact locators, and licensing-safe paraphrases. Treat Uttarakhand adoption, precedence, project applicability, and effective version as separate unresolved questions unless verified by an authorized state source.
    - **Validate:** Confirm each central publication is labeled by actual category and date; search the note and records for any claim of automatic Uttarakhand authority; and require every GIGW/CERT-In statement to name its condition or carry `UNKNOWN`/`HYPOTHESIS` status.
    - _Requirements: 6.1, 6.3, 6.4, 6.5, 6.6, 6.7, 6.8, 7.2, 7.8_

  - [~] 4.4 Synthesize the official problem foundation without upgrading evidence status
    - **Depends on:** 2.2, 4.1, 4.2, 4.3
    - **Targets:** `e-prastav/docs/02-domain/official-problem-foundation.md`.
    - **Expected information:** A concise, traceable synthesis of P-002, the public state-system boundary, the Budget Directorate’s stated role, central guidance categories, conditional GIGW/CERT-In relevance, confirmed facts, bounded statements, and open applicability questions. Preserve source and claim IDs from the research records.
    - **Validate:** Trace each factual paragraph to a registered claim; confirm no status is stronger than its source record; confirm central rules are not labeled Uttarakhand-authoritative; and confirm source wording is paraphrased except for short necessary titles or identifiers.
    - _Requirements: 6.3, 6.4, 6.5, 6.7, 10.1, 10.4, 22.1, 24.1_

- [ ] 5. Establish bounded CAG Dehradun Smart City evidence
  - [~] 5.1 Verify the audit report identity, period, public access, and locator map
    - **Depends on:** 3.2
    - **Targets:** `e-prastav/research/policy-notes/cag-dehradun-source-verification.md`, `e-prastav/research/source-register/records/cag-dehradun.sources.json`.
    - **Expected information:** Record the official CAG report title, report number/year where published, audited entity, audit/report period, issuing body, publication date, public URL, access date, report structure, and page/paragraph/table locators relevant to the supplied figures and recommendations. Do not commit a report copy unless redistribution rights are documented.
    - **Validate:** Open the official report or official report index; verify identity and period against the retained metadata; record inaccessible or ambiguous pages as `UNKNOWN`; and ensure every locator distinguishes printed page number from PDF page index when both exist.
    - _Requirements: 6.9, 10.4, 22.1_

  - [~] 5.2 Verify the reported figures and recommendations as bounded, non-normative evidence
    - **Depends on:** 2.2, 5.1
    - **Targets:** `e-prastav/research/policy-notes/cag-dehradun-smart-city-evidence.md`, `e-prastav/research/source-register/records/cag-dehradun.claims.json`.
    - **Expected information:** Verify and cite, where publicly available, eight projects delayed 19–38 months, ₹5.19 crore in PMC/payment irregularities, ineffective ₹1.41 crore penalties, ₹10.34 crore escalation, ₹2.93 crore of work without tender, and relevant recommendations. Give exact report/page locators, wording-safe paraphrases, context, units, and limitations. Label every item `BOUNDED_EVIDENCE`, non-normative, entity/period-specific, and not statewide proof.
    - **Validate:** Reconcile all six requested evidence items against the source locator map; fail the review if any number is presented as verified without a locator; and confirm the conclusion explicitly prohibits using the audit alone as a Compliance_Finding or statewide prevalence claim.
    - _Requirements: 6.9, 10.1, 10.2, 22.1, 22.10_

- [ ] 6. Analyze the current system and document movement
  - [~] 6.1 Map the evidence-aware DPR/RFP and procurement lifecycle
    - **Depends on:** 4.4
    - **Targets:** `e-prastav/docs/02-domain/current-system-analysis.md`, `e-prastav/research/source-register/records/current-lifecycle.sources.json`, `e-prastav/research/source-register/records/current-lifecycle.claims.json`.
    - **Expected information:** Describe known lifecycle stages, documents, handoffs, decision outputs, and likely review points. Tag each stage or transition `VERIFIED_PUBLIC_FACT`, `INFERENCE`, or `UNKNOWN`; distinguish public procurement flow from department-specific DPR preparation; and avoid asserting one universal Uttarakhand workflow.
    - **Validate:** Require a status and claim ID for every lifecycle stage and transition, ensure inferred review points state the inference basis, and verify that no unknown internal routing step is written as established practice.
    - _Requirements: 1.4, 2.2, 5.3, 6.2, 13.2, 24.1_

  - [~] 6.2 Map tools, systems, boundaries, and likely review points
    - **Depends on:** 4.2, 6.1
    - **Targets:** `e-prastav/docs/02-domain/tool-and-system-map.md`, `e-prastav/research/source-register/records/current-systems.sources.json`, `e-prastav/research/source-register/records/current-systems.claims.json`.
    - **Expected information:** Inventory verified public systems, document or human tools, unknown internal tools, likely review actors, and evidence gaps. Show eProcurement and eOffice as external boundaries; distinguish upload/download or manual handoff hypotheses from verified integrations; and identify where field research must confirm actual movement.
    - **Validate:** Check every system row for owner, purpose, boundary, evidence status, and source/claim ID; confirm no API, credential, transaction, or automated exchange is labeled available without validation evidence.
    - _Requirements: 17.6, 24.1, 24.2, 24.3, 24.4, 24.5_

- [ ] 7. Define stakeholders and decision rights
  - [~] 7.1 Create the stakeholder map
    - **Depends on:** 6.1
    - **Targets:** `e-prastav/docs/01-product/stakeholder-map.md`, `e-prastav/research/source-register/records/stakeholders.claims.json`.
    - **Expected information:** Cover department officer, project/technical wing, finance, procurement, legal/security reviewers, approving authority, auditor, bidder/vendor, and system operators. Describe needs, inputs, outputs, risks, incentives, evidence access, and unanswered questions. Mark every state-specific role or title not supported by public evidence as `UNKNOWN` or `HYPOTHESIS`.
    - **Validate:** Confirm every required stakeholder appears once in the primary map, role descriptions do not grant unverified legal authority, and all state-specific assertions resolve to a claim record with an appropriate status.
    - _Requirements: 1.1, 1.4, 13.2, 17.1, 17.4_

  - [~] 7.2 Create the decision-rights and accountability map
    - **Depends on:** 6.2, 7.1
    - **Targets:** `e-prastav/docs/01-product/decision-rights-map.md`, `e-prastav/research/source-register/records/decision-rights.claims.json`.
    - **Expected information:** Map who proposes, supplies evidence, reviews, confirms, approves, overrides, issues, operates, and audits for project facts, classification, applicability, policy, exceptions, document state, export readiness, and external processing. Keep product-proposed rights distinct from verified government authority and surface unresolved separation-of-duties questions.
    - **Validate:** Ensure every consequential decision has one accountable human role or an explicit unknown; confirm system operators receive no automatic policy/document authority; and verify all unconfirmed assignments are labeled `PRODUCT_TARGET`, `HYPOTHESIS`, or `UNKNOWN`.
    - _Requirements: 1.1, 1.2, 1.4, 12.4, 13.4, 13.5, 13.7, 14.4, 17.4_

- [ ] 8. Analyze the problem without invented statistics
  - [~] 8.1 Write the evidence-linked problem statement and problem tree
    - **Depends on:** 5.2, 6.1, 7.1
    - **Targets:** `e-prastav/docs/01-product/problem-statement-and-tree.md`, `e-prastav/docs/01-product/problem-tree.mmd`, `e-prastav/research/source-register/records/problem-tree.claims.json`.
    - **Expected information:** Define affected actors, work being attempted, observable failure conditions, consequences, and evidence limits. Separate root-cause hypotheses from observed symptoms and bounded CAG examples. Include no prevalence, duration, cost, or productivity number without a verified claim and matching scope.
    - **Validate:** Trace every factual node to a claim ID, label every causal edge `INFERENCE` or `HYPOTHESIS` unless directly supported, and confirm bounded CAG evidence is not generalized to all departments or projects.
    - _Requirements: 3.5, 4.3, 6.9, 8.1, 9.1, 11.1, 21.1_

  - [~] 8.2 Define jobs, pains, outcomes, failure modes, root causes, risks, and assumptions
    - **Depends on:** 7.2, 8.1
    - **Targets:** `e-prastav/docs/01-product/jobs-pains-and-outcomes.md`, `e-prastav/docs/02-domain/failure-mode-taxonomy.md`, `e-prastav/docs/05-security-and-operations/risk-and-impact-matrix.md`, `e-prastav/docs/00-command-center/problem-assumptions-to-validate.md`, `e-prastav/research/source-register/records/problem-analysis.claims.json`.
    - **Expected information:** Cover document completeness, arithmetic, cross-document mismatch, source authority/applicability, ambiguity, unsupported claims, review coordination, approval, exception, export, bilingual handling, security, and auditability. Rate impact and evidence confidence separately; list validation actions and avoid fabricated frequency or severity baselines.
    - **Validate:** Confirm each failure mode links to an actor/job and control need, each root cause has a status, each risk score documents its qualitative basis, and every quantitative field is blank or explicitly marked unmeasured unless sourced.
    - _Requirements: 3.5, 6.3, 8.5, 9.3, 10.2, 11.2, 13.4, 15.6, 18.3, 21.1_

- [ ] 9. Define opportunity measures and field research
  - [~] 9.1 Create the opportunity-metric dictionary and data-collection templates
    - **Depends on:** 8.2
    - **Targets:** `e-prastav/docs/06-evaluation/opportunity-metrics.md`, `e-prastav/research/domain-interviews/cycle-time-observation-template.csv`, `e-prastav/research/domain-interviews/document-review-log-template.csv`, `e-prastav/research/domain-interviews/objection-and-corrigendum-template.csv`, `e-prastav/research/source-register/records/opportunity-metrics.claims.json`.
    - **Expected information:** Define numerator, denominator, unit, start/stop event, segmentation, source, owner, and caveats for cycle time, waiting time, revision rounds, objections, mismatches, missing fields, policy-search time, review effort, corrigenda, abstentions, escalations, and override/approval outcomes. Leave baselines empty.
    - **Validate:** Confirm every metric has an operational definition and collection field, no template contains a fabricated observation, and every target or proposed threshold is labeled `PRODUCT_TARGET` rather than baseline fact.
    - _Requirements: 20.2, 20.3, 22.2, 22.7, 22.10_

  - [~] 9.2 Create the field-research, interview, sampling, consent, and anonymization plan
    - **Depends on:** 7.1, 8.2, 9.1
    - **Targets:** `e-prastav/research/domain-interviews/field-research-plan.md`, `e-prastav/research/domain-interviews/interview-guide.md`, `e-prastav/research/domain-interviews/sampling-plan.md`, `e-prastav/research/domain-interviews/consent-and-anonymization.md`.
    - **Expected information:** Define research questions, role-based sampling, pilot size as a proposal rather than fact, recruitment constraints, interview prompts, document-walkthrough protocol, consent, withdrawal, minimization, anonymization, secure notes, retention questions, analysis method, and bias controls.
    - **Validate:** Confirm no real participant or sensitive procurement data is included, each question maps to an assumption or metric, consent precedes collection, and the plan states that no baseline or statewide estimate exists until approved fieldwork is completed.
    - _Requirements: 18.1, 18.7, 18.8, 22.1, 22.7, 22.10_

- [ ] 10. Establish the competitor foundation
  - [~] 10.1 Register all 11 accepted P-002 entries from the official portal
    - **Depends on:** 3.2, 4.1
    - **Targets:** `e-prastav/research/competitor-analysis/p002-accepted-entry-register.md`, `e-prastav/research/competitor-analysis/accepted-entry-inventory.json`, `e-prastav/research/source-register/records/competitor-inventory.sources.json`, `e-prastav/research/source-register/records/competitor-inventory.claims.json`.
    - **Expected information:** Capture exactly 11 accepted/publicly listed entries, stable source IDs, portal identifiers, names, links, publication/access dates, locators, and verbatim-short or paraphrased published positioning. Distinguish acceptance/public listing from winning, deployment, validation, adoption, or measured performance.
    - **Validate:** Count exactly 11 unique portal entries and 11 unique source IDs; resolve every entry to an official-portal locator; and search for unsupported words such as winner, deployed, proven, or successful unless a separate source supports the term.
    - _Requirements: 22.1, 22.10_

  - [~] 10.2 Profile accepted entries 1–6 with evidence-bounded strengths and weaknesses
    - **Depends on:** 10.1
    - **Targets:** `e-prastav/research/competitor-analysis/accepted-entries-01-06.md`, `e-prastav/research/source-register/records/competitors-01-06.claims.json`.
    - **Expected information:** For the first six entries in official portal order, summarize published problem framing, proposed capability, target user, workflow, claimed differentiators, stated evidence, apparent strengths, apparent weaknesses, unanswered questions, and evidence status. Published assertions are `COMPETITOR_CLAIM`; analyst judgments are `INFERENCE`.
    - **Validate:** Confirm all six inventory IDs appear once, every strength/weakness states its evidence status, and no competitor claim is rewritten as verified execution or outcome.
    - _Requirements: 22.1, 22.10_

  - [~] 10.3 Profile accepted entries 7–11 with evidence-bounded strengths and weaknesses
    - **Depends on:** 10.1
    - **Targets:** `e-prastav/research/competitor-analysis/accepted-entries-07-11.md`, `e-prastav/research/source-register/records/competitors-07-11.claims.json`.
    - **Expected information:** Apply the same profile fields and status rules as Task 10.2 to the remaining five entries, preserving official portal order and source IDs.
    - **Validate:** Confirm all five remaining inventory IDs appear once, the union of Tasks 10.2 and 10.3 covers all 11 entries without duplication, and no publication status is represented as a win or validated implementation.
    - _Requirements: 22.1, 22.10_

  - [~] 10.4 Synthesize competitor convergence and the comparison matrix
    - **Depends on:** 10.2, 10.3
    - **Targets:** `e-prastav/docs/01-product/competitor-foundation.md`, `e-prastav/docs/01-product/competitor-comparison-matrix.md`, `e-prastav/docs/01-product/competitor-convergence-patterns.md`, `e-prastav/research/source-register/records/competitor-synthesis.claims.json`.
    - **Expected information:** Compare all 11 entries on source-grounded dimensions such as drafting, retrieval, compliance checking, lifecycle coverage, human review, citations, cross-document consistency, policy applicability, auditability, and external-system claims. Identify convergence and gaps without ranking unsupported quality.
    - **Validate:** Ensure the matrix has 11 rows, every cell is sourced or marked unknown, convergence counts can be recomputed from the profiles, and weaknesses/white-space observations remain `INFERENCE` rather than verified superiority claims.
    - _Requirements: 6.2, 9.7, 10.1, 11.1, 12.4, 22.1, 22.10_

- [ ] 11. Define differentiation and opportunity without superiority claims
  - [~] 11.1 Compare solution archetypes
    - **Depends on:** 8.2, 10.4
    - **Targets:** `e-prastav/docs/01-product/solution-archetype-comparison.md`, `e-prastav/research/source-register/records/solution-archetypes.claims.json`.
    - **Expected information:** Compare generic LLM drafting, RAG assistant, compliance validator, and canonical-project compiler/pre-audit across inputs, outputs, evidence model, policy applicability, cross-document consistency, human authority, failure modes, and validation burden. Treat the archetypes as analytical models, not claims about every product.
    - **Validate:** Confirm every archetype uses the same comparison dimensions, limitations are explicit, and no row asserts universal superiority or unverified market prevalence.
    - _Requirements: 4.1, 6.2, 8.1, 9.1, 10.1, 11.1, 12.4_

  - [~] 11.2 Create the differentiation and opportunity map
    - **Depends on:** 9.1, 11.1
    - **Targets:** `e-prastav/docs/01-product/differentiation-and-opportunity-map.md`, `e-prastav/research/source-register/records/differentiation.claims.json`.
    - **Expected information:** Identify evidence-backed convergence, inferred white space, product hypotheses, required proof, disconfirming evidence, and decision implications. Frame canonical project facts, repair-first pre-audit, governed maker-checker review, and applicability-aware policy as hypotheses or targets until validated.
    - **Validate:** Require each opportunity to cite competitor/problem evidence, name an uncertainty and validation method, and use `INFERENCE`, `HYPOTHESIS`, or `PRODUCT_TARGET`; reject unsupported best/only/first/most-accurate language.
    - _Requirements: 2.1, 4.1, 6.2, 11.1, 12.4, 22.10, 23.7_

- [ ] 12. Define the product foundation
  - [~] 12.1 Write the product brief, value proposition, and wedge decision
    - **Depends on:** 4.4, 8.2, 11.2
    - **Targets:** `e-prastav/docs/01-product/product-brief.md`, `e-prastav/docs/01-product/value-proposition-and-wedges.md`, `e-prastav/research/source-register/records/product-brief.claims.json`.
    - **Expected information:** Define mission, target context, problem, value proposition, repair-first pre-audit wedge, canonical project thread, expected evidence, alternative wedges considered, trade-offs, assumptions, and why generation remains later. Product benefits must be hypotheses or targets until measured.
    - **Validate:** Trace problem claims to existing IDs, label outcome statements `HYPOTHESIS` or `PRODUCT_TARGET`, compare at least repair-first, generation-first, and narrow-validator wedges, and state the reversible decision and evidence needed to revisit it.
    - _Requirements: 2.1, 2.2, 2.4, 2.5, 22.10, 23.1, 23.7_

  - [~] 12.2 Define personas and jobs to be done
    - **Depends on:** 7.2, 8.2, 12.1
    - **Targets:** `e-prastav/docs/01-product/personas-and-jtbd.md`, `e-prastav/research/source-register/records/personas-jtbd.claims.json`.
    - **Expected information:** Create evidence-aware proto-personas for the main officer/reviewer/auditor/operator roles, with context, jobs, pains, desired outcomes, decisions, evidence needs, constraints, and research questions. Do not invent demographics, staffing patterns, or authority.
    - **Validate:** Map each persona to the stakeholder and decision-rights documents, mark unvalidated behavior as `HYPOTHESIS`, and ensure no persona is presented as field-validated before interviews occur.
    - _Requirements: 1.1, 1.4, 9.2, 10.3, 13.1, 16.6, 20.5_

  - [~] 12.3 Define MVP boundary, non-goals, authority, and responsible claims
    - **Depends on:** 4.2, 4.3, 12.1, 12.2
    - **Targets:** `e-prastav/docs/01-product/mvp-boundary-and-claims.md`, `e-prastav/docs/00-command-center/release-boundaries.md`, `e-prastav/research/source-register/records/product-boundary.claims.json`.
    - **Expected information:** Define included foundation/MVP concepts, excluded and Post_MVP capabilities, human authority, abstention/escalation posture, external-system boundary, policy-authority caveats, and approved/prohibited claim wording. Explicitly prohibit autonomous approval, issuance, live integration, guaranteed compliance, zero hallucinations, statewide generalization, and unmeasured time-savings claims.
    - **Validate:** Cross-check every boundary against requirements/non-goals, confirm eProcurement/eOffice remain external, confirm central rules remain candidates until state applicability is verified, and confirm no sentence implies a built or production-ready system.
    - _Requirements: 1.4, 2.1, 2.4, 6.4, 13.5, 13.7, 22.10, 23.7, 24.1, 24.5_

- [ ] 13. Create conceptual product models and diagrams only
  - [~] 13.1 Create current-state and target-state conceptual views
    - **Depends on:** 6.2, 12.3
    - **Targets:** `e-prastav/docs/04-architecture/current-and-target-state.md`, `e-prastav/docs/04-architecture/diagrams/current-state.mmd`, `e-prastav/docs/04-architecture/diagrams/target-state.mmd`, `e-prastav/research/source-register/records/current-target-concept.claims.json`.
    - **Expected information:** Show verified, inferred, and unknown current-state actors/documents/systems; show the target product concept as a human-governed workspace with manual external handoff. Use claim IDs in companion Markdown, a visual legend, and no technology stack, API, database, cloud, or implementation selection.
    - **Validate:** Render Mermaid if a renderer is available; otherwise perform structural review and record the limitation. Confirm every current-state edge has an evidence status and every target-state edge is labeled `PRODUCT_TARGET`.
    - _Requirements: 1.4, 2.1, 13.4, 24.1, 24.2, 24.5_

  - [~] 13.2 Create the service blueprint and canonical project thread
    - **Depends on:** 6.1, 12.1, 12.2
    - **Targets:** `e-prastav/docs/04-architecture/service-blueprint-and-project-thread.md`, `e-prastav/docs/04-architecture/diagrams/service-blueprint.mmd`, `e-prastav/docs/04-architecture/diagrams/canonical-project-thread.mmd`, `e-prastav/research/source-register/records/service-blueprint.claims.json`.
    - **Expected information:** Map user actions, frontstage concepts, backstage human/governance work, evidence artifacts, handoffs, open questions, and a conceptual thread linking DPR/RFP facts, conflicts, policy questions, findings, decisions, and exports. Keep the model implementation-neutral.
    - **Validate:** Confirm each blueprint stage maps to a persona/job and lifecycle stage, each handoff names evidence and decision ownership, and no component name commits to a technical stack.
    - _Requirements: 3.3, 4.1, 4.3, 6.2, 11.1, 13.1, 15.4_

  - [~] 13.3 Create governance, evidence-to-decision, and risk-control concepts
    - **Depends on:** 4.4, 7.2, 12.3
    - **Targets:** `e-prastav/docs/04-architecture/governance-and-evidence-flows.md`, `e-prastav/docs/04-architecture/diagrams/maker-checker-policy-as-code.mmd`, `e-prastav/docs/04-architecture/diagrams/evidence-to-decision.mmd`, `e-prastav/docs/04-architecture/diagrams/risk-controls.mmd`, `e-prastav/research/source-register/records/governance-concepts.claims.json`.
    - **Expected information:** Explain conceptual maker-checker separation, Policy-as-Code as versioned source-linked rules, deterministic versus semantic review, citation/abstention/escalation, human confirmation, overrides, audit history, and major controls. Present all system behavior as conceptual product targets, not implemented capabilities.
    - **Validate:** Confirm the diagrams preserve human decision authority, prevent candidate sources from becoming compliance findings, show conditional applicability, and include no autonomous approval or live external integration path.
    - _Requirements: 6.2, 7.1, 8.1, 9.1, 10.1, 12.4, 12.5, 13.4, 14.5, 16.1_

- [ ] 14. Define success, future evidence, and decision gates
  - [~] 14.1 Define problem-validation and product-hypothesis criteria
    - **Depends on:** 8.2, 9.1, 12.3
    - **Targets:** `e-prastav/docs/06-evaluation/problem-and-product-validation.md`, `e-prastav/research/source-register/records/validation-criteria.claims.json`.
    - **Expected information:** Define falsifiable criteria for problem existence, frequency measurement, actor priority, workflow fit, willingness to use evidence-linked review, repair-first wedge value, human-control acceptability, and reasons to stop, narrow, or pivot. Keep thresholds proposed and owner-approved rather than observed.
    - **Validate:** Confirm each criterion names data, collection method, decision owner, pass/fail interpretation, and disconfirming result; no criterion is labeled achieved without collected evidence.
    - _Requirements: 20.2, 22.1, 22.7, 22.8, 22.10_

  - [~] 14.2 Define future benchmarks and controlled target concepts
    - **Depends on:** 4.4, 5.2, 12.3
    - **Targets:** `e-prastav/docs/06-evaluation/future-benchmark-definitions.md`, `e-prastav/docs/06-evaluation/seeded-case-catalog.md`, `e-prastav/research/source-register/records/benchmark-targets.claims.json`.
    - **Expected information:** Define future benchmark governance, rights/approval metadata, seeded arithmetic and cross-document mismatch concepts, unsupported cases, citation-completeness target, abstention target, current-human-confirmation target, bilingual preservation, audit-tamper cases, semantic metrics, and version dimensions. Define concepts only; create no fixtures, test code, or claimed results.
    - **Validate:** Confirm every benchmark item has an expected result and evidence need, all numeric targets are `PRODUCT_TARGET`, CAG examples are not converted into procurement rules, and no benchmark result is fabricated.
    - _Requirements: 8.6, 10.6, 11.7, 16.5, 19.6, 22.1, 22.2, 22.3, 22.4, 22.5, 22.6, 22.7_

  - [~] 14.3 Define claim wording rules and foundation decision gates
    - **Depends on:** 2.2, 14.1, 14.2
    - **Targets:** `e-prastav/docs/06-evaluation/claim-wording-rules.md`, `e-prastav/docs/06-evaluation/foundation-decision-gates.md`.
    - **Expected information:** Provide allowed wording by evidence status, prohibited overclaims, examples of compliant paraphrases, and go/hold/pivot gates for problem validation, policy authority, field evidence, competitor understanding, product hypothesis, benchmark readiness, and technical-planning authorization.
    - **Validate:** Test sample statements for all eight statuses, ensure every gate has required evidence and owner, and confirm technical planning remains blocked until an explicit post-foundation decision.
    - _Requirements: 6.4, 6.9, 22.8, 22.10, 24.3_

- [ ] 15. Produce the executive team pack
  - [~] 15.1 Write the foundation summary and one-page decision brief
    - **Depends on:** 10.4, 11.2, 12.3, 13.1, 13.2, 13.3, 14.3
    - **Targets:** `e-prastav/docs/00-command-center/foundation-summary.md`, `e-prastav/docs/00-command-center/one-page-decision-brief.md`.
    - **Expected information:** Summarize verified context, bounded evidence, competitor convergence, problem hypothesis, proposed wedge, product boundary, conceptual flow, principal risks, top evidence gaps, decision options, and a recommended next decision. Reuse registered claim IDs and avoid introducing unsourced facts.
    - **Validate:** Trace every factual statement to an existing claim, keep the decision brief to one rendered page where practical, and confirm the recommendation states assumptions, alternatives, and what evidence could reverse it.
    - _Requirements: 2.1, 6.3, 13.4, 22.8, 22.10, 24.1_

  - [~] 15.2 Create onboarding, backlog, top-unknowns, and final navigation material
    - **Depends on:** 2.2, 9.2, 15.1
    - **Targets:** `e-prastav/docs/00-command-center/team-onboarding-map.md`, `e-prastav/docs/00-command-center/research-backlog.md`, `e-prastav/docs/00-command-center/top-unknowns-and-next-decision.md`, `e-prastav/docs/00-command-center/README.md`, `e-prastav/README.md`, `e-prastav/research/source-register/records/executive-pack.claims.json`.
    - **Expected information:** Give role-based reading paths, document ownership, a prioritized research backlog with dependencies and owners, top unknowns, the recommended next decision, and complete navigation to every foundation artifact. Keep deferred engineering visible but non-executable.
    - **Validate:** Follow every navigation link, confirm every backlog item maps to an unknown/gate, verify the recommended decision matches the decision brief, and confirm no application setup or implementation instruction appears in the onboarding path.
    - _Requirements: 1.5, 2.4, 22.8, 22.10, 23.7, 24.1_

- [ ] 16. Validate the complete foundation
  - [~] 16.1 Create documentation-only validation rules and the foundation manifest
    - **Depends on:** 3.2, 15.2
    - **Targets:** `e-prastav/foundation-document-manifest.json`, `e-prastav/scripts/validate-foundation.mjs`, `e-prastav/repository-tree.json`.
    - **Expected information:** Manifest every required foundation artifact and allowed modified path. Implement documentation-only checks for required files, internal/source-link presence, unique source/claim IDs, claim-to-source resolution, required dates/locators/rights fields, status vocabulary, paragraph claim markers, conditional central-rule wording, external-system boundary wording, Mermaid source/embed pairing, and prohibited changes under application/package implementation paths.
    - **Validate:** Run `node scripts/validate-foundation.mjs foundation-document-manifest.json` and `node scripts/validate-tree.mjs repository-tree.json`; both must be one-shot and non-zero on failure. Use an available Mermaid validator when toolable; otherwise report Mermaid syntax validation as not toolable rather than silently passing it.
    - _Requirements: 6.4, 6.9, 10.1, 10.2, 22.1, 22.8, 22.10, 24.2, 24.4_

  - [~] 16.2 Run the final evidence, scope, diagram, and claim audit
    - **Depends on:** 16.1
    - **Targets:** `e-prastav/docs/00-command-center/foundation-validation-report.md`, `e-prastav/docs/00-command-center/mission-and-status.md`, `e-prastav/docs/00-command-center/validation-gates.md`.
    - **Expected information:** Record document, source, claim, evidence-status, competitor-entry, diagram, link, unknown, and failed-check counts; validation commands and results; unresolved locator/access issues; Mermaid validation mode; and gate outcomes. Confirm no unverified claim is labeled fact, no central rule is labeled Uttarakhand-authoritative, no live API/integration is claimed, and no technical implementation file was added or modified.
    - **Validate:** Run the foundation validator to a clean result, manually spot-check every `OFFICIAL_REQUIREMENT` and `BOUNDED_EVIDENCE` claim, reconcile exactly 11 competitor entries and the six requested CAG evidence items, and update status/gates only from recorded results.
    - _Requirements: 6.4, 6.9, 8.6, 10.6, 11.7, 22.1, 22.2, 22.8, 22.10, 24.4_

## Notes

- Foundation execution may research current public sources and must prefer official or primary sources. Every source record includes a visible link, publication/version date when available, access date, exact locator, and rights/paraphrase note.
- Short official titles and identifiers may be quoted when necessary. Other source content is paraphrased and attributed; no task commits rights-restricted source copies without documented permission.
- The eight evidence statuses are not interchangeable. Acceptance/publication is not winning; competitor publication is not validated performance; bounded audit evidence is not a statewide rule; central guidance is not automatically Uttarakhand-authoritative; and product targets are not measured results.
- No task may add application code, package configuration, dependency installation, database/API/agent/UI work, CI, deployment, or live external integration. Task 16 may add only documentation-validation logic.
- The exact completed title `1.1 Create the designed directory tree and minimum technical README placeholders` is preserved for `tasks.meta.json`. Removed technical task titles are not reused. Every new leaf has a unique number and title.
- The dependency graph contains every incomplete leaf exactly once. The completed leaf `1.1` is intentionally omitted.

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["2.1", "3.1"] },
    { "id": 1, "tasks": ["3.2"] },
    { "id": 2, "tasks": ["2.2", "4.1", "4.2", "4.3", "5.1"] },
    { "id": 3, "tasks": ["4.4", "5.2", "10.1"] },
    { "id": 4, "tasks": ["6.1", "10.2", "10.3"] },
    { "id": 5, "tasks": ["6.2", "7.1", "10.4"] },
    { "id": 6, "tasks": ["7.2", "8.1"] },
    { "id": 7, "tasks": ["8.2"] },
    { "id": 8, "tasks": ["9.1", "11.1"] },
    { "id": 9, "tasks": ["9.2", "11.2"] },
    { "id": 10, "tasks": ["12.1"] },
    { "id": 11, "tasks": ["12.2"] },
    { "id": 12, "tasks": ["12.3"] },
    { "id": 13, "tasks": ["13.1", "13.2", "13.3", "14.1", "14.2"] },
    { "id": 14, "tasks": ["14.3"] },
    { "id": 15, "tasks": ["15.1"] },
    { "id": 16, "tasks": ["15.2"] },
    { "id": 17, "tasks": ["16.1"] },
    { "id": 18, "tasks": ["16.2"] }
  ]
}
```

## Deferred Technical Roadmap

Application engineering remains outside this execution plan. Package management, TypeScript applications and libraries, APIs, databases, document engines, AI agents, user interfaces, CI, automated product tests, deployment, and external integrations require a new implementation plan after the foundation gates pass and the user explicitly authorizes technical work.
