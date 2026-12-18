# MYTHOS GLASSWING Governance & Control Model

## Status and scope

This document defines an **initial proposed governance and control model** for MYTHOS GLASSWING. It describes a practical lifecycle and the records that an organisation may maintain to connect obligations, controls, evidence, assessment, remediation, risk decisions, and closure.

The repository is documentation-only. The lifecycle, roles, registers, and capabilities below are proposed guidance, not implemented functionality. This model does not provide legal advice or claim certification, regulatory compliance, independent assessment, or formal partnership. Applicability and interpretation of legal obligations must be determined by the relevant organisation with appropriately qualified advice.

The model is designed to align conceptually with the cross-domain architecture described in [architecture.md](architecture.md) and the project methodology in the [README](../README.md). It can be applied manually with proportionate records; no specific tool or data format is required.

An initial set of reusable control specifications is provided in the [Control Catalogue](../controls/control-catalogue.md). All control definitions have **Definition status: Proposed** and require organisation-specific implementation, evidence, and assessment.

## Governance principles

- **Traceable obligations:** Each requirement has a source, scope, applicability rationale, owner, and review point.
- **Outcome-oriented controls:** Controls describe intended outcomes and accountable activities, not just document existence.
- **Evidence with context:** Evidence is evaluated for relevance, scope, provenance, currency, integrity, and limitations.
- **Clear accountability:** Owners, assessors, approvers, and due dates are explicit.
- **Proportionate assurance:** Testing depth reflects risk, change, uncertainty, and potential impact.
- **Human decisions:** People with delegated authority approve control exceptions, residual risk, and closure.
- **Lifecycle review:** Controls and evidence are reconsidered when systems, threats, obligations, or operating conditions change.

## Governance lifecycle

```text
  Define scope and context
             |
             v
  Identify and assess requirements / obligations
             |
             v
  Set control objectives and describe controls
             |
             v
  Assign owners, reviewers, deadlines, and evidence plans
             |
             v
  Collect evidence with provenance and integrity context
             |
             v
  Test controls and record assessment results
             |
       +-----+------+
       |            |
  Satisfactory   Finding or gap
       |            |
       |            v
       |       Remediate and retest
       |            |
       |       +----+----+
       |       |         |
       |    Resolved   Unresolved
       |       |         |
       +-------+         v
                 Assess residual risk
                         |
              +----------+----------+
              |                     |
       Treat / defer further   Accept explicitly
              |                     |
              +----------+----------+
                         v
          Approve, document, and close
                         |
                         v
             Monitor and review; reopen
             when triggers or changes arise
```

The flow is iterative. A failed test, new obligation, material change, or unreliable evidence can return work to scope, requirements, or control design. A finding is not closed solely because an action was marked complete; closure requires appropriate retesting or a documented, authorised risk decision.

### Lifecycle stages

1. **Define scope and context.** Identify the system, product, service, process, organisation boundary, relevant data, stakeholders, dependencies, operating environment, and assessment period.
2. **Register obligations and requirements.** Record sources and applicability decisions. Distinguish legal or regulatory obligations from contractual commitments, internal policies, and voluntary guidance.
3. **Set control objectives.** State the outcome needed to address the requirement or risk. Link each objective to one or more controls and identify any requirements not yet addressed.
4. **Describe and assign controls.** Document what is expected to happen, who is accountable, who performs and reviews the work, when it is due or repeated, and what evidence can demonstrate operation.
5. **Collect evidence.** Gather evidence for a defined period and scope. Record provenance, handling, limitations, and the requirement or control it supports.
6. **Test and assess.** Compare observed evidence with defined criteria. Record the test method, sample or coverage, result, reviewer, and limitations.
7. **Manage findings.** Classify gaps, assign remediation and due dates, track progress, and retest against the original criteria or approved revised criteria.
8. **Decide residual risk.** Select further treatment or seek explicit risk acceptance from an authorised person when unresolved exposure remains.
9. **Approve and close.** Confirm traceability, evidence, testing, findings, risk decisions, approvals, and required follow-up are complete and recorded.
10. **Monitor and review.** Reassess at planned intervals and on material change, incident, new evidence, revised obligation, or other defined trigger.

## Requirements and obligations

An obligation or requirement record should include, where applicable:

| Field | Purpose |
|---|---|
| Identifier and statement | Unique reference and concise, faithful description |
| Source | Issuer, document, clause or control reference, version, and publication date |
| Type | Legal/regulatory, contractual, internal policy, risk treatment, or voluntary guidance |
| Applicability | Jurisdiction, entity, product or service scope, effective period, and rationale |
| Interpretation | Organisation-specific interpretation, assumptions, and reviewer |
| Accountable owner | Person responsible for maintaining the interpretation and related control coverage |
| Review trigger/date | Scheduled review and events that may change applicability |
| Trace links | Related objectives, controls, evidence, findings, decisions, and closure records |

Applicability should be assessed rather than presumed. If a source is uncertain, conflicting, or out of scope, record the question and its resolution path. A mapping to a source is not proof that the obligation is fully met.

## Control objectives and control descriptions

A **control objective** states the result the organisation intends to achieve. A **control description** explains the activities, responsibilities, timing, and evidence expected to support that result.

Each control record should identify:

- control identifier, title, catalogue version, and definition status;
- organisation-specific implementation status and assessment/test records, kept separate from the catalogue definition;
- linked requirement identifiers, risks, and objective;
- control description, scope, and intended outcome;
- whether the control is preventive, detective, corrective, or supporting (where useful);
- accountable control owner and operational performer;
- reviewer or approver, where required;
- operating frequency, target dates, and completion evidence;
- test criteria, test frequency, and relevant change triggers;
- dependencies, exceptions, and implementation limitations.

Controls should be specific enough to assess but not tied unnecessarily to a single product or technology. If a control is not applicable, record the rationale and approval rather than omitting it silently.

Use three separate status concepts:

- **Definition status** belongs to the versioned catalogue definition: **Proposed**, **Approved**, or **Deprecated**.
- **Implementation status** belongs to the organisation-specific control instance: **Not assessed**, **Not implemented**, **Partially implemented**, or **Implemented**. **Implemented** is not evidence of effectiveness or a passing test.
- **Test outcome** belongs to an individual test run: **Not tested**, **Pass**, **Fail**, or **Not applicable**. **Pass** means only that the defined test criteria were met for the documented scope and period; it is not proof of regulatory compliance or continuing effectiveness. **Not applicable** requires a documented rationale and review and is not a pass.

Do not infer one concept from another. Preserve prior definition versions, implementation-state changes, and test runs; record a retest as a new test run rather than overwriting history.

## Control ownership and deadlines

Every control and remediation action should have a named accountable owner, even when execution is delegated to a team or supplier. Records should distinguish:

- **Accountable owner:** Ensures the control is appropriately designed, operated, evidenced, and reviewed.
- **Performer:** Carries out the activity or supplies operational evidence.
- **Assessor:** Performs or coordinates testing and records findings.
- **Approver:** Authorises decisions, exceptions, risk acceptance, or closure within delegated authority.

One person may hold more than one role in a small organisation. Where independence is limited, note the limitation and use proportionate additional review for consequential decisions.

Deadlines should identify a due date, owner, priority rationale, and escalation path. Dates should reflect risk, dependencies, effort, and obligation timing. Extensions require a documented reason, revised date, interim treatment where appropriate, and approval by an authorised role. Overdue work should remain visible rather than being silently re-dated or closed.

## Evidence collection, provenance, and integrity

Evidence must be relevant to a stated requirement, control, period, and scope. Possible evidence includes approved records, system-generated reports, configuration summaries, test results, logs, inventories, interviews, observations, and supplier attestations. Evidence type alone does not establish reliability or effectiveness.

For each evidence item, record as appropriate:

- evidence identifier and description;
- source or originating system, collection method, collector, and collection date;
- covered system, control, requirement, sample, and time period;
- version, format, and any transformations or redactions;
- storage reference and access or handling classification;
- integrity context, such as a checksum or signed record where proportionate and available;
- limitations, known gaps, reliability concerns, and reviewer;
- retention or review date and disposal requirements.

For the proposed MVP, use four evidence classes: **Public**, **Internal**, **Confidential-minimized**, and **Prohibited**. Prohibited evidence must never be ingested; this includes secrets, private keys, credentials, authentication tokens, and unnecessary personal data. The evidence owner must inspect and redact material before intake. Classification does not replace legal or privacy review. Record only the minimum metadata needed, use stable actor/owner identifiers, and do not place local file paths, credential-bearing URLs, or evidence contents in general records or logs.

Store evidence in owner-restricted locations with permissions appropriate to the classification. Confidential-minimized material requires a documented purpose, retention deadline, authorized owner/reviewer, and host-provided encrypted storage. Define a latest deletion date, record any legal hold, and ensure backup retention does not extend the evidence deadline. The proposed MVP uses explicit retention reports and purge actions rather than automatic deletion; purge removes the evidence file while preserving a minimal disposition record and historical assessment references. Its technical design specifies these proposed handling rules; they are not currently implemented.

Integrity metadata can help detect later alteration, but does not by itself prove who created evidence, whether the source was trustworthy, or whether the evidence is relevant. Provenance, chain of custody where needed, access controls, and independent corroboration may also be necessary. The proposed local storage and integrity-handling design for MVP v0.1 is described in the [technical design](evidence-assurance-engine-mvp-v0.1-design.md); no storage or hashing software is implemented.

The proposed audit hash chain can detect modification, deletion, or reordering when subsequent linked events remain, but cannot detect truncation of the final events without an independent trusted checkpoint. Independent signed checkpoints are a future enhancement and out of scope for MVP v0.1.

## Testing and assessment results

Assessment criteria should be defined before testing where practical. The record should include:

- control and requirement under test;
- objective, scope, period, and test criteria;
- method, sample selection or coverage, and any tools used;
- tester, date, evidence references, and reviewer;
- expected result and observed result;
- outcome, rationale, confidence or limitations, and exceptions;
- resulting finding identifiers or explicit conclusion that no finding was raised.

Results should describe what was tested and what was not. An assessment is time- and scope-bounded; it should not be represented as proof of continuing effectiveness outside its defined scope.

The test outcome is **Not tested**, **Pass**, **Fail**, or **Not applicable**. A **Pass** applies only to the defined test criteria, evidence, scope, and period; it does not establish general effectiveness or regulatory compliance. **Not applicable** requires an approved applicability rationale and is not treated as a pass. Record confidence, coverage, exceptions, and limitations in the assessment rationale rather than adding unapproved test-outcome values.

## Findings, remediation, and retesting

A finding should have a unique identifier and include the affected requirement and control, condition observed, supporting evidence, impact or risk context, severity rationale, owner, and date raised.

For each finding, record:

- proposed corrective or risk-treatment action and accountable owner;
- due date, dependencies, milestones, and interim safeguards if needed;
- status, updates, blockers, and any approved extension;
- completion evidence and the criteria for retesting;
- retest date, assessor, evidence, outcome, and reviewer;
- remaining gap, linked residual risk, and approval or closure rationale.

Retesting should verify the intended change and consider whether it introduced new risks or affected related controls. If retesting fails, the finding remains open or is reopened and returned for further action. A finding may be closed after successful retesting, or handled through an explicit residual-risk acceptance where authorised; the record must state which path was used.

## Residual risk and risk acceptance

After control assessment and remediation, document remaining exposure in relation to the affected system, requirement, people, and business or public impact. Include uncertainty, existing safeguards, treatment options considered, dependencies, and review triggers.

Risk acceptance must be:

- made by a named person with delegated authority appropriate to the exposure;
- explicit, informed by the evidence and assessment, and separate from the control owner’s completion claim where practicable;
- bounded by scope, rationale, conditions, and an expiry or review date;
- linked to the finding, requirement, control, and affected assets or services;
- revisited on material change, incident, new evidence, or expiry.

Acceptance does not extinguish an external legal or contractual obligation. If acceptance is not authorised or permitted, record the escalation and treatment path instead. The framework does not define universal risk thresholds or automatically accept risk.

## Human oversight, accountability, and approval

People remain accountable for interpretation, assessment, control ownership, risk decisions, and approval. Automated analysis may support evidence handling or prioritisation in future implementations, but must not silently determine applicability, attest effectiveness, accept residual risk, or close findings.

Approval records should identify the approver, role or delegated authority, decision, date, scope, rationale, conditions, and evidence reviewed. For consequential or contested matters, record challenge or independent review and any conflicts or limitations. Approval must not be inferred from silence, system status, or task completion.

## Traceability and closure records

The minimum traceability chain is:

```text
Obligation / requirement
        ↓
Control objective
        ↓
Control and owner
        ↓
Evidence and provenance
        ↓
Test and assessment result
        ↓
Finding and remediation (if any)
        ↓
Retest and residual-risk decision
        ↓
Approval and closure record
```

A closure record should reference the full chain and state:

- what scope and period are being closed;
- which obligations, controls, and findings were assessed;
- evidence and test results considered, including known limitations;
- remediation and retesting outcomes;
- residual risks, acceptance decisions, and expiry or review dates;
- open actions, approved exceptions, and follow-up owners;
- accountable approver, approval date, rationale, and closure status.

Closure applies only to the stated scope and period. New evidence, incidents, changes, or revised obligations may require reopening the assessment. Maintain an auditable history of status changes, approvals, and rationale; do not overwrite material prior decisions without preserving their history.

## Cross-domain alignment

The following links are **conceptual areas for applying the lifecycle**, not claims of alignment certification or regulatory compliance. Applicability depends on the organisation, product, service, jurisdiction, and current authoritative sources.

| Domain | Governance and control considerations |
|---|---|
| **AI governance** | Record system purpose, affected parties, intended use, impact and risk considerations, human oversight, lifecycle changes, and evidence supporting controls. Maintain clear human ownership of consequential decisions. |
| **Cybersecurity** | Connect system and supplier context to risk treatment, control operation, incident handling, continuity, vulnerability management, and evidence review. Define scope and test criteria for each assessment. |
| **EU Cyber Resilience Act (CRA)** | Where applicable, identify product and economic-operator scope and assess relevant obligations using current authoritative sources. Potential control topics include secure product lifecycle practices, vulnerability handling, risk assessment, technical documentation, and required reporting processes. Record applicability and legal interpretation; this model does not determine CRA scope or establish compliance. |
| **NIS2** | Where applicable, map relevant entity scope and obligations to owned controls and evidence. Potential topics include cyber-risk management, incident handling, business continuity, supply-chain security, access control, and governance responsibilities. Applicability and interpretation require organisation-specific assessment; this model is not a NIS2 compliance determination. |
| **PQC** | Track cryptographic dependencies, uncertainty, data and system lifetimes, migration risks, decisions, testing, and evidence. Record post-quantum migration as planned, in progress, or verified only when supported by evidence. |
| **Crypto-agility** | Make cryptographic inventory and dependency ownership traceable; document change options, compatibility constraints, approvals, migration tests, exceptions, and verification. Avoid treating an inventory as complete without defined scope and discovery limitations. |
| **PKI and digital trust** | Link trust anchors, certificates, key-management responsibilities, relying services, lifecycle events, and trust assumptions to owners, controls, evidence, incident procedures, and review dates. Do not collect private keys as governance evidence. |

Standards, laws, and guidance may be mapped to requirements and controls over time. Each mapping should identify source, version, jurisdiction, applicability rationale, reviewer, and review date, and distinguish direct requirements from interpretive guidance. A mapping, evidence pack, or successful control test is not a certification or proof of legal compliance.

## Initial practical adoption

An organisation applying this proposed model can begin with a small, manually maintained set of linked records: a scoped requirements register, control register, evidence index, assessment and findings log, risk-acceptance decisions, and closure record. Start with one bounded system or decision, assign owners and review dates, and expand only as the process proves useful.

The repository currently provides this model as documentation. Templates, schemas, mappings, tooling, and validation procedures remain future work and should be introduced only with clear scope, review, and maintenance ownership.
