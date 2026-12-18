# MYTHOS GLASSWING

**An independent cross-domain governance and assurance framework for trustworthy AI, cyber resilience, and digital trust.**

MYTHOS GLASSWING is an open-source project by **Ilija Đukić** that brings together technical, organisational, and assurance perspectives across artificial intelligence, cybersecurity, post-quantum cryptography, and public key infrastructure.

The project is designed to help decision-makers and practitioners examine how technologies create value and exposure, choose proportionate responses, document the rationale for decisions, and track implementation and evidence over time.

> **Project status:** This repository is at an initial documentation stage. The capabilities described below represent the intended scope of the framework; they do not indicate that software, certifications, assessments, partnerships, or compliance attestations have been implemented.

## Vision

Digital systems increasingly combine adaptive AI, connected infrastructure, cryptographic dependencies, and long-lived PKI assets. Governance that treats these domains separately can overlook the relationships between them.

MYTHOS GLASSWING envisions a practical framework in which governance and assurance teams can:

- connect AI and cybersecurity decisions to real risk;
- understand cryptographic dependencies before they become single points of failure;
- prepare for post-quantum transition without assuming a one-size-fits-all migration;
- maintain evidence that explains decisions, controls, assumptions, and outcomes;
- support review and revision as systems, threats, and requirements change.

## Core principles

- **Cross-domain thinking:** AI governance, cybersecurity, cryptography, and PKI are analysed as an interconnected system.
- **Evidence over assertion:** decisions should reference traceable data, analysis, and documented assumptions.
- **Proportionate risk management:** controls and effort should reflect context, impact, likelihood, and available options.
- **Crypto-agility:** cryptographic components should be replaceable and capable of evolving without unnecessary disruption.
- **Accountability:** decision ownership, rationale, constraints, and review points should be explicit.
- **Continuous review:** governance is maintained through implementation and verification, not only at approval time.

## Integrated scope

### AI governance and AI ethics

The framework is intended to support responsible and accountable use of AI systems by addressing purpose, stakeholders, permitted use, risk, human oversight, transparency, impacts, and lifecycle review.

### Cybersecurity and cyber resilience

MYTHOS GLASSWING is intended to connect governance decisions with threat analysis, asset context, attack surface, control selection, incident readiness, recovery, and continuous assurance.

### Post-quantum cryptography

The framework provides a conceptual foundation for assessing exposure to quantum-era cryptographic risks and planning migration where cryptographic assets or data have sufficiently long lifetimes.

### Crypto-agility and cryptographic inventory

The project includes the principles of a Cryptographic Bill of Materials (CBOM): identifying cryptographic algorithms, protocols, implementations, dependencies, keys, certificates, policies, and owners so that change can be planned and governed.

### PKI and digital trust

PKI scope covers certificate lifecycles, trust anchors, issuance, validation, key management, revocation, service dependencies, and the governance of digital trust relationships.

### Evidence-based governance and assurance

Assurance decisions should be supported by reproducible evidence, clearly defined criteria, traceable actions, documented exceptions, and periodic review.

## Core methodology

MYTHOS GLASSWING uses a structured decision lifecycle:

```text
IDEA
  ↓
ANALYSIS
  ↓
RISK
  ↓
OPTION
  ↓
DECISION
  ↓
DOCUMENT
  ↓
REVIEW
  ↓
IMPLEMENT
  ↓
VERIFY
```

1. **IDEA:** Define the proposal, question, or change under consideration.
2. **ANALYSIS:** Establish context, dependencies, stakeholders, assets, requirements, and constraints.
3. **RISK:** Identify relevant risks, consequences, uncertainties, existing controls, and residual exposure.
4. **OPTION:** Develop and compare viable alternatives, including trade-offs and non-action.
5. **DECISION:** Record the selected option, accountable owner, conditions, and rationale.
6. **DOCUMENT:** Preserve assumptions, evidence, obligations, controls, and decision records in a traceable form.
7. **REVIEW:** Validate interpretation, reconsider assumptions, and obtain appropriate challenge before implementation.
8. **IMPLEMENT:** Apply approved changes through controlled, owned actions.
9. **VERIFY:** Collect evidence that the change was implemented as intended and remains effective over time.

The sequence is iterative. Verification or review findings may return the process to analysis, risk assessment, or option selection.

## Objectives

The initial project objectives are to:

- define a consistent cross-domain governance vocabulary;
- establish a lightweight decision and evidence model;
- provide a repeatable methodology for AI, cybersecurity, and cryptographic decisions;
- develop practical guidance for cryptographic inventory and crypto-agility;
- promote clear separation between fact, assessment, assumption, and decision;
- produce reusable templates and reference material without imposing a specific vendor or certification regime;
- invite independent review and community contribution.

## Intended architecture

The framework is conceptually organised around four connected layers:

| Layer | Purpose |
|---|---|
| **Context** | Systems, assets, stakeholders, jurisdictions, obligations, and operating environment |
| **Assessment** | AI, cyber, cryptographic, PKI, and trust-risk analysis |
| **Decision** | Options, rationale, approvals, ownership, exceptions, and action planning |
| **Assurance** | Evidence, implementation records, verification, review, and lifecycle updates |

Supporting artefacts may include:

- governance and decision records;
- cryptographic inventories and CBOM-compatible models;
- risk and control mappings;
- implementation and verification plans;
- review schedules and traceability records;
- domain-specific guidance and templates.

The proposed initial data models and formats are described in the linked MVP technical design; no runtime implementation or structured catalogue file exists yet.
See [the architecture document](docs/architecture.md) for the proposed modules, evidence model, traceability, and implementation roadmap.
See the proposed [Governance & Control Model](docs/governance-control-model.md) for the operational lifecycle connecting requirements, controls, evidence, assessment, remediation, and closure.
See the initial [Control Catalogue](controls/control-catalogue.md) for 12 reusable control specifications, all currently with Definition status **Proposed**.
See the proposed [Evidence & Assurance Engine MVP v0.1 Technical Design](docs/evidence-assurance-engine-mvp-v0.1-design.md) for the implementation proposal; no engine functionality is currently implemented.

The proposed audit hash chain can detect modification, deletion, or reordering when subsequent linked events remain, but cannot detect truncation of the final events without an independent trusted checkpoint. Independent signed checkpoints are a future enhancement and out of scope for MVP v0.1.

## Development roadmap

### Phase 1 — Foundation

- refine the shared methodology and terminology;
- define scope boundaries and contribution principles;
- publish initial governance and decision templates;
- establish document and evidence traceability conventions.

### Phase 2 — Domain guidance

- add practical guidance for AI governance and lifecycle oversight;
- add cyber resilience and threat-context considerations;
- add cryptographic discovery, CBOM, and migration patterns;
- add PKI, certificate lifecycle, and digital trust guidance.

### Phase 3 — Reference implementation

- evaluate suitable open standards and interoperable formats;
- develop models for decision, risk, asset, control, and evidence records;
- publish examples that demonstrate methodology use;
- introduce tooling only where it provides clear independent value.

### Phase 4 — Community assurance

- improve review and contribution processes;
- maintain worked examples and implementation guidance;
- evaluate the framework against real-world feedback;
- extend validation, translation, and integrations where adoption warrants it.

The roadmap is directional and may be revised based on evidence, community input, and available resources.

## Contributing

Contributions should improve clarity, technical accuracy, traceability, or practical usability. Constructive contributions may include:

- terminology and methodology refinements;
- examples and worked assurance scenarios;
- open standards research;
- templates and documentation;
- independent technical review.

Please keep contributions factual, cite authoritative sources where relevant, and distinguish proposed capabilities from implemented functionality.

## Author

MYTHOS GLASSWING was created by **Ilija Đukić** as an independent framework for cross-domain governance and assurance.
