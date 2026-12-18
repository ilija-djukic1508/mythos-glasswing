# MYTHOS GLASSWING Architecture

## Status and scope

This document defines the **proposed conceptual architecture** for MYTHOS GLASSWING. It describes intended governance domains, information flows, and development direction; it does not describe an implemented software platform.

At the time of writing, the repository contains project documentation only. The modules, engine, workflows, data models, mappings, and roadmap in this document are proposals. No certification, regulatory compliance, independent assessment, partnership, or technical implementation is claimed.

MYTHOS GLASSWING is intended to provide a cross-domain governance and assurance framework for decisions involving AI, cybersecurity, cryptography, PKI, and digital trust. It should be usable as a documented method before any optional tooling is considered.

## Architectural principles

The proposed architecture follows these principles:

- **Modular, integrated governance:** Each domain has a defined focus, while shared context, risks, decisions, and evidence can be connected across domains.
- **Evidence-led decisions:** Assessments and approvals should be traceable to evidence, assumptions, criteria, and accountable owners.
- **Risk-proportionate action:** The depth of analysis and assurance should reflect the context, potential impact, uncertainty, and applicable obligations.
- **Human accountability:** People with appropriate authority make and own decisions; tools may support analysis but do not assume accountability.
- **Technology neutrality:** The framework should not require a particular vendor, deployment architecture, or data format.
- **Iterative lifecycle:** Review and verification can reopen analysis and decisions as systems, evidence, threats, and obligations change.
- **Explicit status:** Records distinguish proposed or planned work from implemented work and verified outcomes.

## Overall framework architecture

The framework is organised as six connected governance modules with a cross-cutting Evidence & Assurance Engine. The engine is a conceptual function, not an implemented service.

```text
                  HUMAN OVERSIGHT AND ACCOUNTABILITY
                                      |
  +-------------------+   +-------------------+   +-------------------+
  | 1. Context and    |-->| 2. AI Governance  |-->| 3. Cybersecurity  |
  | System Inventory |   | and Ethics        |   | and Resilience    |
  +-------------------+   +-------------------+   +-------------------+
           |                       |                       |
           +-----------------------+-----------------------+
                                   |
  +-------------------+   +-------------------+   +-------------------+
  | 4. PQC and        |<->| 5. PKI and        |<->| 6. Risk, Options, |
  | Crypto-Agility    |   | Digital Trust     |   | and Decisions     |
  +-------------------+   +-------------------+   +-------------------+
                                   |
               +----------------------------------------+
               | Evidence & Assurance Engine             |
               | requirements, evidence, traceability,   |
               | review, verification, and reporting     |
               +----------------------------------------+
```

The diagram shows conceptual relationships rather than required execution order or software interfaces. Governance context and risk information may flow between modules. The Evidence & Assurance Engine is intended to provide common assurance practices across all six modules.

### Module 1 — Governance context and system inventory

Establishes the scope and operating context for analysis. Intended records may identify systems, services, data, AI components, cryptographic dependencies, stakeholders, owners, jurisdictions, third parties, lifecycle state, and criticality.

This module provides the context needed by the other modules. Inventory depth should be proportionate to the decision and be improved iteratively; the framework does not assume that a complete inventory exists at the outset.

### Module 2 — AI governance and ethics

Provides a structured place to consider AI purpose, affected stakeholders, intended and prohibited uses, data and model dependencies, impact, human oversight, transparency, performance limitations, and lifecycle changes.

The module is intended to help frame questions and decisions. It does not itself assess a system, establish that a system is safe, or determine compliance with an AI law or standard.

### Module 3 — Cybersecurity and resilience

Connects system context to cyber threats, vulnerabilities, control choices, incident preparation, continuity, recovery, and resilience objectives. It is intended to consider dependencies on AI services, cryptographic assets, PKI, suppliers, and operational processes.

Risk acceptance, control implementation, and response planning remain the responsibility of designated people and organisations.

### Module 4 — PQC and crypto-agility

Supports discovery and governance of cryptographic dependencies, assessment of post-quantum exposure, prioritisation of migration candidates, and planning for algorithm or implementation change.

The proposed approach is inventory- and risk-led. It should consider data confidentiality lifetime, system lifetime, cryptographic use, dependency criticality, interoperability, migration constraints, and the availability and maturity of replacement options. It should not prescribe universal replacement dates or imply that any cryptographic migration has been completed.

### Module 5 — PKI and digital trust

Considers trust relationships and PKI dependencies across certificate and key lifecycles. Relevant areas may include trust anchors, issuance, validation, renewal, revocation, key custody, certificate discovery, relying parties, service dependencies, and ownership.

The module is intended to connect PKI decisions with system criticality, incident response, and cryptographic agility. It does not provide a certificate authority, key-management service, or trust validation implementation.

### Module 6 — Risk, options, and decisions

Coordinates the framework’s risk and decision lifecycle. It brings together context and domain analysis, records uncertainties and existing safeguards, compares options, and documents decisions, owners, conditions, exceptions, and review triggers.

The module should support consistent reasoning without reducing materially different risks to a single score. Any scoring approach, scale, or acceptance threshold would need to be defined and validated separately before use.

## Evidence & Assurance Engine

The proposed Evidence & Assurance Engine is a cross-cutting set of practices for connecting requirements and decision criteria to evidence, actions, and review outcomes. It is not currently a software engine or automated evaluator.

The proposed operational lifecycle and record expectations are described in the [Governance & Control Model](governance-control-model.md).
The proposed local CLI and data-handling design for the first implementation milestone is described in the [Evidence & Assurance Engine MVP v0.1 Technical Design](evidence-assurance-engine-mvp-v0.1-design.md). It is a design document; no engine functionality is currently implemented.

The proposed audit hash chain can detect modification, deletion, or reordering when subsequent linked events remain, but cannot detect truncation of the final events without an independent trusted checkpoint. Independent signed checkpoints are a future enhancement and out of scope for MVP v0.1.

Its intended responsibilities are to:

- identify applicable requirements, criteria, policies, and decision conditions;
- register evidence with a source, owner, scope, date, and status;
- link evidence to risks, controls, requirements, decisions, and implementation activities;
- record evidence limitations, assumptions, exceptions, and review dates;
- support human review of evidence sufficiency and relevance;
- track approved actions through implementation and verification;
- communicate assurance status with clear provenance and caveats.

Evidence may include documents, configuration records, test results, logs, inventories, interviews, approvals, or other artefacts appropriate to a criterion. The framework should not treat the presence of an artefact as proof of control effectiveness; reviewers assess its scope, reliability, currency, and relevance.

The engine should preserve the distinction between:

1. **Requirement or criterion:** What should be satisfied and why.
2. **Evidence:** What has been observed or supplied.
3. **Assessment:** How the evidence relates to the criterion, including limitations.
4. **Decision:** What an accountable person concludes or approves.
5. **Verification:** What follow-up confirms about an implemented action or continuing control.

## Risk management lifecycle

Risk management follows the project’s decision methodology:

```text
IDEA → ANALYSIS → RISK → OPTION → DECISION
     → DOCUMENT → REVIEW → IMPLEMENT → VERIFY
```

The lifecycle is intended to operate as follows:

1. **Initiate (IDEA):** State the proposed change, system, question, or concern and identify a sponsor or owner.
2. **Establish context (ANALYSIS):** Define scope, objectives, stakeholders, dependencies, operating conditions, and relevant requirements.
3. **Assess risk (RISK):** Identify threat or harm scenarios, affected assets and people, potential consequences, uncertainty, existing safeguards, and residual exposure.
4. **Compare options (OPTION):** Consider feasible treatments, including reducing, avoiding, sharing, accepting, or further analysing risk. Record trade-offs and constraints.
5. **Make and own the decision (DECISION):** Obtain approval from the appropriate authority; record rationale, conditions, and any accepted residual risk.
6. **Create the record (DOCUMENT):** Link analysis, evidence, requirements, decision, owner, actions, and review triggers.
7. **Challenge and review (REVIEW):** Check completeness and assumptions, with independent or specialist review where proportionate.
8. **Carry out approved actions (IMPLEMENT):** Assign actions, resources, dependencies, and target dates.
9. **Verify (VERIFY):** Gather appropriate evidence that actions were completed and intended outcomes or controls are present. Reassess when results or conditions differ.

Risk is revisited when material changes occur, evidence becomes stale or contradictory, an incident reveals new information, or a scheduled review is due. Risk acceptance is an explicit human decision, not an automated result.

## Requirements-to-evidence traceability

The framework proposes a traceability chain that enables reviewers to follow the rationale from an obligation or objective to the evidence and decision:

```text
Source / obligation
        ↓
Requirement or criterion
        ↓
System, process, or scope
        ↓
Risk and selected control / action
        ↓
Evidence and assessment
        ↓
Decision, exception, or finding
        ↓
Owner, implementation, and verification
```

Each traceability record should, where applicable, identify:

- a stable identifier and concise description;
- the source, version, jurisdiction, and applicability rationale;
- the system or organisational scope;
- related risks, controls, decisions, and actions;
- evidence references, collection dates, owners, and limitations;
- assessment status, reviewer, and rationale;
- exceptions, remediation status, and review triggers.

Traceability is intended to support analysis and assurance, not to imply that every external requirement has been identified or satisfied. Mappings should record uncertainty and applicability decisions rather than silently treating every reference as mandatory.

## Human oversight and accountability

Human oversight is a cross-cutting requirement of the proposed architecture. Roles should be assigned according to organisational authority and expertise; the framework does not prescribe a universal organisation chart.

At minimum, a governance process should make clear who:

- owns the system, service, or decision scope;
- provides domain analysis and evidence;
- evaluates impacts and risk;
- approves options and accepts residual risk;
- reviews decisions or challenges assumptions;
- implements actions and supplies verification evidence.

One person may hold more than one role in a small organisation, but conflicts of interest and limits on independent review should be visible. Automated tools, including future tooling, may help collect, organise, or analyse information; they should not silently approve decisions, accept risk, or substitute for accountable human judgment.

## PQC and crypto-agility integration

PQC and crypto-agility are treated as lifecycle concerns spanning inventory, risk, architecture, procurement, operations, and assurance:

1. Discover cryptographic use and dependencies, including embedded or externally managed components where feasible.
2. Record purpose, algorithms or mechanisms where known, versions, protocols, data lifetime, system criticality, owners, and dependency relationships.
3. Identify uncertainty and prioritise further discovery based on exposure and consequence.
4. Assess post-quantum considerations alongside confidentiality lifetime, migration lead time, interoperability, safety, and operational constraints.
5. Compare migration and mitigation options, including testing and staged transition where appropriate.
6. Record decisions, dependencies, acceptance criteria, rollback considerations, and accountable owners.
7. Verify changes and update the cryptographic inventory and evidence.

The framework may later reference relevant standards and authoritative migration guidance. Selection and versioning of those references are future work. This document does not endorse a particular algorithm, implementation, provider, migration plan, or completion state.

## PKI and Digital Trust

PKI is considered both an inventory domain and a dependency in wider system assurance. The proposed model includes:

- trust anchors and certificate hierarchies;
- certificate profiles, issuance paths, and relying services;
- key generation, storage, access, rotation, and destruction responsibilities;
- certificate discovery, expiry, renewal, and revocation processes;
- trust dependencies between internal services, suppliers, devices, and external parties;
- operational ownership, incident handling, continuity, and migration constraints.

PKI records should connect certificates and keys to their owners and dependent services where possible, while avoiding unnecessary disclosure of sensitive key material. The framework will not collect private keys as evidence. Future guidance should distinguish public metadata and lifecycle evidence from secrets that must remain protected.

Digital trust decisions should document the parties, trust assumptions, validation criteria, dependencies, and consequences of trust failure. The framework does not itself establish trust or validate identities.

## Standards and regulatory mapping

The proposed mapping function will relate selected framework criteria to relevant standards, guidance, contractual requirements, and legal or regulatory obligations. It should support cross-referencing and gap analysis while keeping the source requirement distinct from the project’s interpretation.

Any future mapping should:

- identify the authoritative source, version, publication date, and jurisdiction;
- explain applicability and any scope limitations;
- preserve links to source clauses or control identifiers where permitted;
- document the rationale for a mapping and its reviewer;
- state whether a relationship is direct, partial, informative, or not assessed;
- be maintained as references change.

Candidate references may include recognised AI governance and risk-management guidance, cybersecurity and resilience frameworks, cryptographic standards and transition guidance, PKI standards, and applicable laws or regulations. Specific references and mappings have not yet been selected or implemented. A mapping, template, or self-assessment must not be presented as certification, regulatory approval, or proof of compliance.

## Initial implementation roadmap

The roadmap is proposed and subject to review. It prioritises useful, reviewable documentation before software.

### Phase 1 — Architecture and terminology

- review and refine this conceptual architecture;
- define shared terms, boundaries, and governance principles;
- specify the minimum decision, risk, requirement, and evidence record concepts.

### Phase 2 — Practical guidance and templates

- create lightweight templates for context, risk, options, decisions, evidence, and review;
- develop worked examples across AI, cybersecurity, cryptography, and PKI;
- document how evidence quality, uncertainty, exceptions, and accountability are represented.

### Phase 3 — Reference mappings and models

- select candidate standards and regulatory sources with clear scope and versioning;
- develop traceability examples and mapping review criteria;
- evaluate interoperable data formats for inventories and assurance records without requiring a specific implementation.

### Phase 4 — Validation and optional tooling

- seek independent technical feedback and test the method against realistic scenarios;
- revise guidance based on documented findings;
- consider small open-source reference tools only where validated needs justify them;
- define security, privacy, maintenance, and assurance expectations before accepting operational data into any tool.

Progress through a phase should be based on reviewable outputs, not assumed from the roadmap. Any future implementation will be documented separately and distinguished from this proposed architecture.
