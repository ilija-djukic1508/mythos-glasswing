# MYTHOS GLASSWING Control Catalogue

## Status and use

This is the initial **proposed** control catalogue for MYTHOS GLASSWING. It translates the project’s conceptual architecture and [Governance & Control Model](../docs/governance-control-model.md) into reusable control statements that an adopting organisation can scope, implement, evidence, and assess.

All control definitions in this initial catalogue have **Definition status: Proposed**. This status belongs to the versioned definition; it does not describe an organisation’s implementation or assessment results. The catalogue itself does not implement controls, assess an organisation, establish certification, or demonstrate compliance with any law, regulation, standard, or contractual obligation. Applicability and authoritative requirement mappings must be determined for the relevant organisation, system, product, service, and jurisdiction.

The proposed audit hash chain can detect modification, deletion, or reordering when subsequent linked events remain, but cannot detect truncation of the final events without an independent trusted checkpoint. Independent signed checkpoints are a future enhancement and out of scope for MVP v0.1.

Controls should be tailored to the defined scope and risk. The reference field points to relevant MYTHOS GLASSWING concepts and, where relevant, leaves external requirements for organisation-specific mapping. A reference is not a compliance conclusion.

### Separate status concepts

- **Definition status** belongs to a versioned control definition: **Proposed** (not yet approved for the catalogue baseline), **Approved** (accepted into a published catalogue baseline), or **Deprecated** (not recommended for new assessments but retained for historical records).
- **Implementation status** belongs to an organisation-specific control instance: **Not assessed**, **Not implemented**, **Partially implemented**, or **Implemented**. **Implemented** records a stated deployment condition; it is not evidence of effectiveness or a passing test.
- **Test outcome** belongs to an individual test run: **Not tested**, **Pass**, **Fail**, or **Not applicable**. **Pass** means the documented test criteria were met for the test’s scope and period; it is not proof of regulatory compliance or continuing effectiveness. **Not applicable** requires a documented rationale and review and is not a pass.

The catalogue’s **Pass/fail criteria** field defines assessment criteria only; it is not an outcome. Test outcomes and implementation status do not change the versioned definition.

These concepts must not be inferred from one another. Assessment and test history is recorded separately and preserved. In this initial catalogue, every control definition has **Definition status: Proposed**.

## Control catalogue

### MG-AI-001 — AI system governance record

- **Control ID:** MG-AI-001
- **Domain:** AI Governance
- **Control name:** AI system governance record
- **Objective:** Maintain a current, accountable record of each in-scope AI system and its approved purpose, intended use, owner, affected stakeholders, dependencies, and lifecycle state.
- **Requirement or reference:** Proposed architecture, Module 2 — AI governance and ethics; Governance & Control Model, Cross-domain alignment — AI governance. Map applicable internal, contractual, legal, or other requirements separately.
- **Implementation guidance:** For each in-scope AI system, document its business purpose, intended and prohibited uses, system boundary, material data/model/service dependencies, accountable owner, affected parties, known limitations, approval route, and review triggers. Record uncertainty rather than assuming the inventory is complete.
- **Expected evidence:** Dated AI system register entry; approved purpose and use description; owner assignment; dependency and stakeholder notes; lifecycle or review record.
- **Evidence owner:** AI system owner, with support from the relevant governance or product team.
- **Verification method:** Sample in-scope AI systems and compare register entries with current service or product records and owner confirmation. Check required fields, approval, and review date.
- **Pass/fail criteria:** **Pass** when sampled in-scope systems have current, owned records covering purpose, intended use, material dependencies, affected stakeholders, lifecycle state, and review triggers. **Fail** when a sampled system is missing, unowned, materially incomplete, or lacks an approval/review record.
- **Risk if not implemented:** AI use may exceed its approved purpose; impacts, dependencies, limitations, and accountability may be missed.
- **Remediation guidance:** Establish scope and ownership, complete or correct the register, record limitations, obtain required approval, and schedule periodic and change-triggered reviews.
- **Definition status:** Proposed

### MG-CY-001 — Cyber risk and resilience treatment

- **Control ID:** MG-CY-001
- **Domain:** Cybersecurity
- **Control name:** Cyber risk and resilience treatment
- **Objective:** Ensure material cyber risks for in-scope systems are assessed, assigned, treated or explicitly accepted, and reviewed when conditions change.
- **Requirement or reference:** Proposed architecture, Module 3 — Cybersecurity and resilience; Governance & Control Model, Risk management lifecycle and Cross-domain alignment — Cybersecurity. Applicable external obligations require separate mapping.
- **Implementation guidance:** Define the system boundary and critical dependencies; document relevant risk scenarios, impact, existing safeguards, treatment options, accountable risk owner, actions, deadlines, and review triggers. Include incident handling, continuity, and recovery considerations proportionate to the system.
- **Expected evidence:** Dated risk assessment; system/dependency scope; treatment plan with owners and due dates; approval for accepted residual risk; review or exercise records where applicable.
- **Evidence owner:** System or service owner, supported by the designated cybersecurity risk owner.
- **Verification method:** Select material in-scope systems and trace at least one identified risk from assessment through treatment, approval, or documented acceptance. Confirm review triggers and overdue actions are visible.
- **Pass/fail criteria:** **Pass** when sampled material risks have an owner, documented treatment or authorised acceptance, due dates for actions, and a review trigger. **Fail** when material risks are unassigned, lack a disposition, or are recorded as accepted without authorised evidence.
- **Risk if not implemented:** Significant exposure may remain unknown, untreated, or accepted without authority; recovery needs may be overlooked.
- **Remediation guidance:** Confirm scope and dependencies, assess material scenarios, assign owners and proportionate actions, escalate acceptance decisions, and track treatment through verification.
- **Definition status:** Proposed

### MG-CBOM-001 — Cryptographic inventory and CBOM

- **Control ID:** MG-CBOM-001
- **Domain:** Cryptographic Inventory and CBOM
- **Control name:** Cryptographic inventory and CBOM
- **Objective:** Maintain a scoped, owned inventory of known cryptographic use and dependencies to support risk assessment, change planning, and assurance.
- **Requirement or reference:** README, Integrated scope — Crypto-agility and cryptographic inventory; proposed architecture, Modules 1 and 4; Governance & Control Model, Cross-domain alignment — Crypto-agility.
- **Implementation guidance:** Define discovery scope and record known algorithms or mechanisms, protocols, libraries or components, versions where known, purpose, dependent system/service, data or system lifetime considerations, owner, source, and confidence or discovery limitations. Link records to available software or product component inventories where useful; do not imply that a partial inventory is complete.
- **Expected evidence:** Dated cryptographic inventory or CBOM-compatible record; scope and discovery method; owner assignments; dependency links; documented gaps and review history.
- **Evidence owner:** Cryptographic inventory owner or designated technology/service owner.
- **Verification method:** Select a sample of in-scope systems and compare inventory entries with available architecture, configuration, supplier, and build records. Verify that discrepancies and unknowns are logged.
- **Pass/fail criteria:** **Pass** when the declared scope, discovery approach, owner, known cryptographic dependencies, sources, and limitations are recorded and sampled discrepancies are tracked. **Fail** when the inventory has no defined scope or owner, or sampled known dependencies are omitted without a documented limitation.
- **Risk if not implemented:** Cryptographic dependencies may remain undiscovered, delaying response to vulnerabilities, policy changes, or post-quantum migration.
- **Remediation guidance:** Define inventory scope, identify owners and discovery sources, reconcile a risk-prioritised sample, record uncertainty, and schedule refreshes after relevant changes.
- **Definition status:** Proposed

### MG-PQC-001 — Post-quantum readiness assessment

- **Control ID:** MG-PQC-001
- **Domain:** PQC Readiness
- **Control name:** Post-quantum readiness assessment
- **Objective:** Identify and prioritise cryptographic dependencies that may require post-quantum transition planning, based on system context and risk.
- **Requirement or reference:** Proposed architecture, PQC and crypto-agility integration; Governance & Control Model, Cross-domain alignment — PQC. Use current authoritative cryptographic guidance when selected by the adopting organisation.
- **Implementation guidance:** Use available cryptographic inventory and system criticality to consider data confidentiality lifetime, system/service lifetime, cryptographic function, dependency and supplier constraints, migration lead time, interoperability, safety, and uncertainty. Record a priority and decision rationale; do not prescribe blanket replacement or assume a migration is complete.
- **Expected evidence:** Dated PQC exposure assessment; inventory references; prioritisation rationale; accountable owner; recorded migration, mitigation, further-discovery, or acceptance decision and review trigger.
- **Evidence owner:** Cryptography or security risk owner, with system owners validating dependencies and lifetimes.
- **Verification method:** Sample prioritised systems and confirm the assessment uses documented inventory/context, addresses relevant lifetime and dependency factors, and has an approved disposition.
- **Pass/fail criteria:** **Pass** when the defined assessment scope and method are recorded, sampled systems have a reasoned priority/disposition, and unknowns have owners or review actions. **Fail** when prioritisation is unsupported, material dependencies are ignored, or decisions lack accountable ownership.
- **Risk if not implemented:** Long-lived data or systems may retain cryptographic exposure without sufficient time to assess and plan a transition.
- **Remediation guidance:** Improve inventory coverage, document lifetime and dependency assumptions, prioritise further analysis, evaluate feasible options, and assign reviewable actions.
- **Definition status:** Proposed

### MG-CA-001 — Cryptographic change readiness

- **Control ID:** MG-CA-001
- **Domain:** Crypto-Agility
- **Control name:** Cryptographic change readiness
- **Objective:** Ensure material cryptographic changes are governed, tested, traceable, and reversible or recoverable where practical.
- **Requirement or reference:** README, Core principles — Crypto-agility; proposed architecture, Module 4 and PQC and crypto-agility integration; Governance & Control Model, Cross-domain alignment — Crypto-agility.
- **Implementation guidance:** For planned cryptographic changes, document affected systems and dependencies, options and compatibility constraints, approvals, test and acceptance criteria, deployment sequence, rollback or recovery considerations, supplier dependencies, and inventory updates. Tailor change controls to system criticality.
- **Expected evidence:** Approved change record; affected dependency list; test plan and results; deployment/recovery plan; change approval; updated inventory or documented reason it is unchanged.
- **Evidence owner:** Change owner or cryptographic service owner.
- **Verification method:** Sample a completed material cryptographic change and trace its approval, dependency assessment, test results, deployment evidence, recovery considerations, and inventory update.
- **Pass/fail criteria:** **Pass** when the sampled change has an approved scope, documented dependencies, test criteria/results, accountable approval, and updated or confirmed inventory. **Fail** when a material change is unapproved, untested against stated criteria, or leaves affected dependencies and recovery considerations undocumented.
- **Risk if not implemented:** Cryptographic changes may cause outages, trust failures, interoperability problems, or unmanaged residual exposure.
- **Remediation guidance:** Introduce a proportionate change record and review gate, identify affected dependencies, define acceptance and recovery criteria, test before rollout where feasible, and update records.
- **Definition status:** Proposed

### MG-PKI-001 — PKI lifecycle and trust dependency inventory

- **Control ID:** MG-PKI-001
- **Domain:** PKI and Digital Trust
- **Control name:** PKI lifecycle and trust dependency inventory
- **Objective:** Maintain accountable, reviewable records of material PKI assets, certificate lifecycles, trust relationships, and dependent services.
- **Requirement or reference:** README, Integrated scope — PKI and digital trust; proposed architecture, Module 5 — PKI and digital trust; Governance & Control Model, Cross-domain alignment — PKI and digital trust.
- **Implementation guidance:** Record relevant trust anchors, certificate hierarchies or profiles, issuance/validation paths, expiry and renewal responsibilities, revocation processes, key-management ownership, relying services, and supplier or external trust dependencies. Record public metadata and controlled references only; never place private key material in the catalogue or general evidence store.
- **Expected evidence:** Scoped PKI/trust inventory; owner and lifecycle records; renewal/revocation procedures; dependency references; sample certificate lifecycle evidence; documented gaps.
- **Evidence owner:** PKI or trust-service owner, with dependent service owners confirming relationships.
- **Verification method:** Sample active trust dependencies and trace owner, certificate lifecycle process, dependent service, and evidence of timely review or renewal.
- **Pass/fail criteria:** **Pass** when sampled material dependencies have an owner, lifecycle responsibilities, dependent-service link, and current review evidence. **Fail** when a material trust dependency is unowned, lifecycle responsibilities are unclear, or required review evidence is absent.
- **Risk if not implemented:** Expired, mismanaged, or misunderstood trust relationships may disrupt services or undermine identity and communications assurance.
- **Remediation guidance:** Establish scope and ownership, reconcile material trust dependencies, document lifecycle and incident procedures, and track inventory gaps to closure.
- **Definition status:** Proposed

### MG-SUP-001 — Supplier and component security oversight

- **Control ID:** MG-SUP-001
- **Domain:** Supply-chain Security
- **Control name:** Supplier and component security oversight
- **Objective:** Identify and manage material supplier and third-party dependencies that may affect the security, resilience, or trustworthiness of in-scope systems.
- **Requirement or reference:** Proposed architecture, Modules 1 and 3; Governance & Control Model, Cross-domain alignment — Cybersecurity and NIS2 (where applicable). Applicable contractual and legal sources must be mapped separately.
- **Implementation guidance:** Define criteria for material suppliers and dependencies; record service/component, owner, data or system access, criticality, security obligations, assurance information available, incident contacts, change/exit considerations, and review frequency. Apply proportionate due diligence and avoid treating supplier attestations as sufficient evidence without scope review.
- **Expected evidence:** Supplier/dependency register; documented criticality or tiering rationale; contract/security requirement references; review records; exception and remediation tracking.
- **Evidence owner:** Supplier or service owner, supported by procurement and cybersecurity roles as appropriate.
- **Verification method:** Sample material suppliers and confirm a current dependency record, assigned owner, documented security expectations, and a completed review or tracked exception.
- **Pass/fail criteria:** **Pass** when sampled material suppliers have scope, owner, criticality rationale, security expectations, and review evidence or an approved exception. **Fail** when a material supplier is omitted, unowned, or lacks a disposition for known assurance gaps.
- **Risk if not implemented:** Third-party weaknesses or service changes may introduce unmanaged security, continuity, data, or cryptographic risks.
- **Remediation guidance:** Define materiality criteria, identify dependencies with system owners, assign accountable owners, assess gaps proportionately, and track contractual or risk-treatment actions.
- **Definition status:** Proposed

### MG-EVID-001 — Evidence provenance and integrity

- **Control ID:** MG-EVID-001
- **Domain:** Evidence Integrity and Provenance
- **Control name:** Evidence provenance and integrity
- **Objective:** Ensure assurance evidence can be identified, contextualised, accessed appropriately, and assessed for integrity and limitations.
- **Requirement or reference:** Proposed architecture, Evidence & Assurance Engine; Governance & Control Model, Evidence collection, provenance, and integrity.
- **Implementation guidance:** Assign each evidence item an identifier and capture a safe source reference (not a local path or credential-bearing URL), collector, collection date, scope, period, transformations/redactions, storage reference, data classification, purpose, limitations, and retention deadline. Do not ingest secrets, private keys, credentials, authentication tokens, or unnecessary personal data. Minimise sensitive metadata, restrict storage access, document legal holds, and delete files by their retention deadline while preserving appropriate traceability records. Use checksums, signed records, or other integrity metadata where proportionate and available; do not treat integrity metadata alone as proof of authenticity or relevance.
- **Expected evidence:** Evidence index; sampled evidence metadata; classification and access/handling rules; prohibited-content screening records; integrity verification records where used; retention, legal-hold, and disposition records.
- **Evidence owner:** Evidence custodian or control owner supplying the evidence.
- **Verification method:** Select evidence items and confirm required provenance and privacy fields are present, access is appropriate, retention/disposition is controlled, references resolve, and any claimed integrity check can be repeated or reviewed.
- **Pass/fail criteria:** **Pass** when sampled evidence has sufficient safe source, time, scope, custody/reference, classification, and limitation information for a reviewer to assess it; prohibited content is excluded; access and retention are controlled; and integrity checks verify where claimed. **Fail** when evidence cannot be tied to a source or scope, prohibited content is ingested, sensitive data is unnecessarily retained or exposed, material transformations are undisclosed, or claimed integrity metadata does not verify.
- **Risk if not implemented:** Assurance conclusions may rely on stale, altered, out-of-scope, or unverifiable evidence.
- **Remediation guidance:** Establish evidence metadata and handling requirements, record missing provenance, re-collect or corroborate material evidence, and restrict or withdraw unsupported conclusions.
- **Definition status:** Proposed

### MG-AC-001 — Access authorization and review

- **Control ID:** MG-AC-001
- **Domain:** Access Control
- **Control name:** Access authorization and review
- **Objective:** Ensure access to in-scope systems and sensitive information is authorised, appropriate to role, and reviewed or revoked when no longer needed.
- **Requirement or reference:** Governance & Control Model, Cross-domain alignment — Cybersecurity; applicable internal access policies and external obligations as mapped by the adopting organisation.
- **Implementation guidance:** Define access approval authority, role or entitlement criteria, privileged access handling, periodic review frequency based on risk, and timely change/termination procedures. Include access to AI systems/data, cryptographic management functions, PKI administration, and assurance evidence where relevant.
- **Expected evidence:** Access policy or procedure; approved access requests; current user/role or entitlement listing; review records; removal/change records; exception approvals.
- **Evidence owner:** System access owner or identity/access management control owner.
- **Verification method:** Select a risk-based sample of users and privileged roles; compare current access with approval and role need, confirm review evidence, and trace a sample of changed or ended access to removal or adjustment.
- **Pass/fail criteria:** **Pass** when sampled access is approved, consistent with documented role need, reviewed within the defined period, and changed/removed when no longer justified. **Fail** when sampled access lacks approval, exceeds documented need without an exception, or lacks required review/removal evidence.
- **Risk if not implemented:** Unauthorised or excessive access may expose data, systems, keys, certificates, or governance evidence to misuse or error.
- **Remediation guidance:** Reconcile current access, remove or justify exceptions, assign review owners and dates, and improve joiner/mover/leaver and privileged-access evidence.
- **Definition status:** Proposed

### MG-VULN-001 — Vulnerability intake, prioritisation, and remediation

- **Control ID:** MG-VULN-001
- **Domain:** Vulnerability Management
- **Control name:** Vulnerability intake, prioritisation, and remediation
- **Objective:** Ensure relevant vulnerability information is triaged, assigned, treated within risk-based timeframes, and verified or explicitly escalated.
- **Requirement or reference:** Proposed architecture, Module 3 — Cybersecurity and resilience; Governance & Control Model, Cross-domain alignment — Cybersecurity and EU CRA (where applicable). Confirm current legal and contractual reporting obligations separately.
- **Implementation guidance:** Define intake sources, scope, triage factors, severity rationale, ownership, target response times, exception authority, remediation verification, and escalation. Consider affected assets, exploitability information from trusted sources, exposure, impact, dependency criticality, and available mitigations without relying solely on a numeric score.
- **Expected evidence:** Vulnerability intake and triage records; affected asset links; prioritisation rationale; assigned actions and due dates; exception approvals; remediation and verification results; applicable reporting decision records.
- **Evidence owner:** Vulnerability management owner, with affected system owners responsible for remediation evidence.
- **Verification method:** Sample reported or identified vulnerabilities across relevant severity/age categories and trace intake, affected scope, rationale, owner, due date, disposition, and verification or authorised exception.
- **Pass/fail criteria:** **Pass** when sampled items are in scope, triaged against defined criteria, assigned, tracked to verified remediation or authorised exception, and reporting decisions are recorded where applicable. **Fail** when material items are untracked, lack disposition or owner, miss defined response targets without escalation, or are closed without verification/approval.
- **Risk if not implemented:** Known weaknesses may remain exposed, response may be delayed, and applicable reporting or customer commitments may be missed.
- **Remediation guidance:** Establish intake and escalation paths, reconcile known backlogs, prioritise by context and impact, assign accountable owners, and verify remediation or obtain authorised risk decisions.
- **Definition status:** Proposed

### MG-HUM-001 — Human oversight and accountable decisions

- **Control ID:** MG-HUM-001
- **Domain:** Human Oversight
- **Control name:** Human oversight and accountable decisions
- **Objective:** Ensure consequential governance and system decisions have an identifiable human owner with appropriate authority, information, and escalation options.
- **Requirement or reference:** Proposed architecture, Human oversight and accountability; Governance & Control Model, Human oversight, accountability, and approval; applicable AI governance requirements where relevant.
- **Implementation guidance:** Define decision types requiring human review, approver authority, information needed, escalation and override paths, conflicts or independence limitations, and records required. For AI-supported decisions, specify the boundaries of automated recommendations and how the human reviewer can challenge or defer them.
- **Expected evidence:** Role/authority definition; decision records identifying approver, rationale, date, and scope; oversight or escalation procedure; sampled review and challenge records where applicable.
- **Evidence owner:** Governance decision owner or accountable system owner.
- **Verification method:** Sample consequential decisions and confirm a named authorised human reviewed relevant information, recorded the decision and rationale, and had an available escalation route.
- **Pass/fail criteria:** **Pass** when sampled decisions have an accountable authorised human, documented rationale and scope, and evidence of required review or escalation. **Fail** when approval is inferred from silence or automation, authority is unclear, or required review cannot be evidenced.
- **Risk if not implemented:** Material decisions may be made without accountable judgment, meaningful challenge, or appropriate recourse.
- **Remediation guidance:** Define decision and escalation rules, assign accountable roles, document system/automation boundaries, and review affected decisions where evidence is incomplete.
- **Definition status:** Proposed

### MG-RISK-001 — Risk register, treatment, and acceptance

- **Control ID:** MG-RISK-001
- **Domain:** Risk Management
- **Control name:** Risk register, treatment, and acceptance
- **Objective:** Maintain traceable risk records connecting context and requirements to treatment, accountable decisions, residual risk, and review.
- **Requirement or reference:** Proposed architecture, Module 6 — Risk, options, and decisions; Governance & Control Model, Risk management lifecycle and Residual risk and risk acceptance.
- **Implementation guidance:** For each material risk, record scope, scenario, affected assets/people, cause and consequence, evidence and uncertainty, existing safeguards, treatment options, owner, selected action, deadlines, residual exposure, acceptance authority if applicable, and review triggers. Do not use a score without a defined method and rationale.
- **Expected evidence:** Dated risk register; linked requirements, controls, and findings; treatment/option rationale; approvals; residual-risk acceptance and expiry/review records.
- **Evidence owner:** Risk owner for the relevant system or service, with a designated risk/governance coordinator maintaining the register.
- **Verification method:** Sample material risks and trace each from context and assessment through option selection, action or acceptance, approval, and review schedule.
- **Pass/fail criteria:** **Pass** when sampled material risks have an owner, evidence-informed assessment, disposition, tracked actions or authorised time-bounded acceptance, and review trigger. **Fail** when risks are unowned, lack a recorded disposition, or are accepted without delegated authority and review conditions.
- **Risk if not implemented:** Risk treatment may be inconsistent, residual exposure obscured, or decisions made without clear authority or traceability.
- **Remediation guidance:** Establish a scoped risk register, reconcile material open risks and findings, assign owners, document treatment options, and obtain authorised decisions with expiry or review dates.
- **Definition status:** Proposed

## Catalogue maintenance

Control owners and assessors should use the [Governance & Control Model](../docs/governance-control-model.md) lifecycle for evidence, testing, findings, risk acceptance, and closure. Control changes should preserve identifier stability: revise a control in place for clarifications, and create a new identifier when its objective or scope materially changes. Record the version, rationale, reviewer, and effective date of catalogue changes.

This initial set is a starting point, not a complete control framework. Tailoring, mappings, evidence records, and any future implementation require defined ownership and review. Definition status describes the catalogue entry only; organisation-specific implementation status and individual test outcomes must be recorded separately. An implementation status of **Implemented** is not evidence of effectiveness; a test outcome of **Pass** is limited to its documented scope and criteria and is not proof of regulatory compliance, certification, or continuing effectiveness.
