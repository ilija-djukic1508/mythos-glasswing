# Evidence & Assurance Engine — MVP v0.1 Technical Design

## Status

This document is the proposed technical design for review. It records an accepted direction with the refinements listed below; it does not describe existing or implemented functionality. No source code, catalogue JSON, database, runtime data directory, or PR is created by this design.

The current repository is documentation-only. The README, conceptual architecture, Governance & Control Model, and Control Catalogue define the intended framework. There is no existing application language, package manifest, database, test framework, or runtime dependency to preserve.

## MVP scope and assumptions

MVP v0.1 is a **local, single-user CLI** for a bounded assessment scope. It will maintain catalogue versions, requirements-to-control traceability, control assignments, evidence metadata and file integrity, tests, findings, remediation, retesting, risk decisions, closure records, and an audit history.

The MVP is not a web service, multi-user system, compliance evaluator, certification tool, evidence-authenticity service, or general-purpose document-management system. It will not execute control tests automatically or parse uploaded evidence. Human users remain responsible for requirement interpretation, assessment, risk acceptance, and approval.

## Repository findings and recommended stack

The repository currently contains:

- `README.md`
- `docs/architecture.md`
- `docs/governance-control-model.md`
- `controls/control-catalogue.md`

The catalogue defines 12 proposed controls. No software or technology stack currently exists.

**Recommendation:** Python 3.12+ with the standard library, SQLite, and a local evidence directory. Use Python’s `sqlite3`, `hashlib`, `argparse`, `json`, `uuid`, `datetime`, `pathlib`, and `unittest` modules. Avoid runtime frameworks and third-party dependencies in v0.1. SQLite is appropriate for a local single-user tool; it is not a multi-user server database.

## Architecture

```text
Versioned JSON catalogue
          |
          +--> validation and Markdown renderer
          |                |
          |                +--> controls/control-catalogue.md (generated)
          |
          +--> immutable catalogue snapshots in SQLite

CLI --> application services --> SQLite database
                    |             requirements, controls, tests,
                    |             findings, decisions, audit events
                    |
                    +-----------> managed evidence directory
                                  SHA-256 on ingest and verification

Backup/restore --> consistent SQLite snapshot + evidence files + manifest
```

The CLI is the only interface in v0.1. Command handlers validate input and call application services; they do not contain workflow rules. Services use a small SQLite data-access layer, transactions, and the filesystem evidence store. No network listener is exposed.

All mutation commands require an `actor` value and record it in the audit trail. This is an accountability record, not authentication: the CLI does not independently prove who supplied the actor name.

## Versioned control catalogue

### Single structured source of truth

The JSON catalogue is authoritative. `controls/control-catalogue.md` becomes generated documentation and must not be edited independently. A standard-library renderer validates and renders a selected JSON version. A `--check` mode compares generated output with the checked-in Markdown and fails on drift.

Each release is a separate immutable JSON file. The current-version pointer selects the version used for new assignments; it contains no duplicate control definitions. The application stores the version identifier and canonical JSON SHA-256 when loading a catalogue version.

```text
controls/
  catalogue/
    v0.1.0.json           # immutable definitions for this release
    current.json          # pointer, e.g. {"version": "0.1.0"}
  control-catalogue.md    # generated from the selected JSON version
scripts/
  render_catalogue.py
```

### Exact JSON catalogue contract

The versioned file is UTF-8 JSON with no byte-order mark. Its top-level object has exactly `schema_version`, `catalogue_version`, and `controls`. Each control object has exactly the following properties; no additional properties are allowed:

```json
{
  "schema_version": 1,
  "catalogue_version": "0.1.0",
  "controls": [
    {
      "control_id": "MG-AI-001",
      "domain": "AI Governance",
      "control_name": "AI system governance record",
      "objective": "Maintain a current, accountable AI system governance record.",
      "requirement_or_reference": "Applicable project and organisation-specific references.",
      "implementation_guidance": "Document purpose, scope, ownership, dependencies, and review triggers.",
      "expected_evidence": "Dated inventory record and approval.",
      "evidence_owner": "AI system owner.",
      "verification_method": "Sample records and compare with current system information.",
      "pass_fail_criteria": "Pass when required fields are current and approved; otherwise fail.",
      "risk_if_not_implemented": "Use, impacts, dependencies, or accountability may be missed.",
      "remediation_guidance": "Assign an owner, complete the record, and review it.",
      "definition_status": "Proposed"
    }
  ]
}
```

The example shows one control object only; the initial `v0.1.0` catalogue must contain all 12 controls. The contract is:

- `schema_version`: JSON integer exactly `1`; booleans are not accepted as integers.
- `catalogue_version`: string matching `MAJOR.MINOR.PATCH` with non-negative decimal components and no leading zeroes except the value `0`; it must match the versioned filename.
- `controls`: non-empty array of control objects. The initial `v0.1.0` file has exactly the 12 stable IDs in `controls/control-catalogue.md`.
- `control_id`: string matching `^MG-[A-Z][A-Z0-9]*-[0-9]{3}$`; unique within and across catalogue history and never reused.
- `domain`, `control_name`, `objective`, `requirement_or_reference`, `implementation_guidance`, `expected_evidence`, `evidence_owner`, `verification_method`, `pass_fail_criteria`, `risk_if_not_implemented`, and `remediation_guidance`: required strings, trimmed, 1–8192 Unicode code points, NFC-normalized, and containing no NUL or line-break characters. `expected_evidence` is a string in v0.1, not an array.
- `definition_status`: string enum `Proposed`, `Approved`, or `Deprecated`. All 12 initial definitions are `Proposed`. `implementation_status` and `test_outcome` are forbidden in catalogue JSON because they belong to assessment records.
- Duplicate JSON object keys, invalid UTF-8, unknown or missing fields, duplicate control IDs, unsupported status values, and invalid references are rejected. The parser must detect duplicate keys rather than silently keeping the last value.
- The current-version pointer is a UTF-8 JSON object with exactly one key, `version`, whose value identifies an existing immutable version file. It contains no control definitions.

The generator renders properties in the catalogue field order above, uses stable line endings, and emits no timestamps or environment-dependent values. The generated Markdown contains all controls in source order. `render --check` must produce a byte-for-byte match.

Historical versions are never overwritten or deleted. If an existing version is presented with different canonical content, validation/load must fail. A change creates a new version while retaining previous versions and their control definitions in SQLite. An assessment and its control instances remain pinned to the exact catalogue version they used.

Control IDs are stable and never reused. Renaming a control does not change its ID. A material change to its objective or scope creates a new ID and may reference the superseded ID; retired controls remain available to historical assessments.

### Definition, implementation, and test status

These are three separate fields with different owners and meanings:

1. **Definition status** belongs to an immutable, versioned `ControlDefinition`:
   - `Proposed`: the definition is proposed and not yet approved for the catalogue baseline;
   - `Approved`: the definition has been accepted into a published catalogue baseline;
   - `Deprecated`: the definition is no longer recommended for new assessments, but remains available to historical assessments.
2. **Implementation status** belongs to an organisation-specific `ControlInstance`:
   - `Not assessed`, `Not implemented`, `Partially implemented`, or `Implemented`.
   - `Implemented` records the organisation’s stated implementation state; it is **not evidence of effectiveness**, does not imply a passing test, and is not a compliance conclusion.
3. **Test outcome** belongs to one immutable `TestRun`:
   - `Not tested`, `Pass`, `Fail`, or `Not applicable`.
   - `Pass` means only that the recorded test criteria were met for the documented scope, method, and period. It is not proof of regulatory compliance or general/continuing effectiveness.
   - `Not applicable` requires a documented applicability rationale and reviewer; it is not treated as `Pass`.

The application must never derive one field from another. In particular, changing an implementation status must not set a test outcome or definition status; recording `Pass` must not set implementation status to `Implemented`; and assessments must not modify catalogue definitions. All initial catalogue definitions have definition status `Proposed`.

The catalogue’s `Pass/fail criteria` field contains the criteria text used to assess a control; it is not a test result. Only an individual `TestRun` stores a test outcome.

Finding state and closure type remain separate workflow records. A test or retest creates a new `TestRun`; earlier runs, implementation history, definition versions, and closure records are preserved rather than overwritten.

### Required data-model changes before implementation

- Replace the proposed `catalogue_status` field with `definition_status` on immutable `ControlDefinition` versions, constrained to `Proposed`, `Approved`, or `Deprecated`.
- Replace `implementation_state` with `implementation_status` on each organisation-specific `ControlInstance`, constrained to `Not assessed`, `Not implemented`, `Partially implemented`, or `Implemented`.
- Constrain `TestRun.test_outcome` to `Not tested`, `Pass`, `Fail`, or `Not applicable`. Store the `Not applicable` rationale and reviewer with that run.
- Remove `RequirementControlLink.status`; determine active links from append-only `trace_link.withdrawn` audit events, with withdrawal rationale, actor, and timestamp. A replacement link is a new row.
- Add immutable `AssessmentRun` records under the stable `AssessmentScope`; link tests, findings, risk decisions, and closure snapshots to the run. Preserve each test/retest as a separate record and each implementation-status change in the audit history.
- Add SQLite triggers and application-layer tests rejecting `UPDATE` and `DELETE` for `AssessmentRun`, `TestRun`, and `ClosureRecord`; corrections or later outcomes must create new records.
- Keep catalogue `Pass/fail criteria` as definition content. Never copy a test outcome into the definition or use `Implemented` as an effectiveness result.

## Proposed repository structure

```text
README.md
controls/
  catalogue/
    v0.1.0.json
    current.json
  control-catalogue.md       # generated; do not hand-edit
docs/
  architecture.md
  governance-control-model.md
  evidence-assurance-engine-mvp-v0.1-design.md
scripts/
  render_catalogue.py
src/
  mythos_glasswing/
    __init__.py
    __main__.py
    cli.py
    services.py               # lifecycle and closure rules
    catalogue.py              # validation, loading, version pinning
    evidence.py               # safe intake and SHA-256 verification
    audit.py                  # append-only events and chain verification
    database.py               # schema, migrations, transactions
tests/
  test_catalogue.py
  test_database.py
  test_evidence.py
  test_lifecycle.py
  test_closure.py
  test_audit_backup.py
data/                         # runtime-only, excluded from version control
  assurance.sqlite3
  evidence/
    quarantine/
```

This is a proposal, not a set of files currently present. Runtime data and backups must be excluded from Git. The CLI can initially run with `python -m mythos_glasswing` from the source tree; packaging can be decided separately without adding a runtime framework.

## Database entities and relationships

Use SQLite with foreign-key enforcement, schema versioning, parameterized queries, and transactions for every multi-record state change. Store timestamps as UTC ISO-8601 values. IDs are opaque UUIDs except stable catalogue control IDs and organisation-supplied requirement identifiers.

| Entity | Purpose and key relationships |
|---|---|
| **CatalogueVersion** | Immutable version ID, canonical JSON digest, load time, and source reference. One version has many immutable **ControlDefinitions**. |
| **ControlDefinition** | Versioned snapshot of all catalogue fields, including `definition_status` (`Proposed`, `Approved`, or `Deprecated`). Keyed by `(catalogue_version, control_id)`; never updated in place. |
| **AssessmentScope** | Stable, immutable identity and boundary for the organisation’s system, service, product, or process. It is not an assessment run and does not contain assessment outcomes. Material boundary changes create a new scope. |
| **AssessmentRun** | Immutable record for one review cycle: assessment ID, scope ID, catalogue version, period, start time, assessor, trigger, and optional prior run it supersedes. A run’s completion is represented by an immutable `ClosureRecord`; abandoned runs are recorded by an audit event. |
| **Requirement** | Source, version, statement, jurisdiction/scope, applicability rationale, owner, and review date. Revisions create new records or versions rather than erasing history. |
| **ControlInstance** | Organisation-specific control for a scope and versioned definition; holds owner, due date, current implementation status (`Not assessed`, `Not implemented`, `Partially implemented`, or `Implemented`), and notes. Each change of implementation status is preserved in an audit event containing the prior and new value, actor, time, and rationale. |
| **RequirementControlLink** | Immutable many-to-many traceability between a scoped requirement and control instance, with rationale, creator, and creation time. It has **no status field**: an active link is one without a `trace_link.withdrawn` audit event. Withdrawal records actor, time, reason, and link ID; relinking creates a new row. |
| **Evidence** | Metadata, generated storage key, sanitized optional display name, SHA-256 baseline, size, safe source reference, evidence-owner and collector IDs, collected/ingested times, scope, classification, purpose, prohibited-content attestation and its actor/time, limitations, retention deadline, and legal-hold state derived from disposition events. `Confidential-minimized` evidence also records a reviewer ID and host-encryption attestation. Source references are identifiers or reviewed labels, never local paths or credential-bearing URLs. |
| **EvidenceLink** | Explicit foreign-key links from evidence to requirements, control instances, tests, or findings. |
| **TestRun** | Immutable assessment/test result linked to an `AssessmentRun` and control instance: tester, method, criteria, sample/scope, test outcome (`Not tested`, `Pass`, `Fail`, or `Not applicable`), rationale, date, limitations, and optional `retest_of` link to a prior run. Each retest is a new row. |
| **Finding** | Originating test, affected control/requirements, condition, impact, owner, due date, and finding state. |
| **RemediationEvent** | Append-only action, actor, date, status, due-date changes, and completion evidence for a finding. |
| **RiskAcceptance** | A bounded residual-risk decision linked to findings/control instances and scope. Records authorized approver, authority basis, rationale, decision date, mandatory review deadline, conditions, and evidence considered. |
| **ClosureRecord** | Immutable snapshot linked to an `AssessmentRun`: closure type, controls/requirements/findings covered, latest test and evidence references, risk decisions, approver, date, rationale, and review conditions. A correction or later closure is a new row that may reference the record it supersedes. |
| **AuditEvent** | Append-only actor/action/entity/time and minimal change summary, previous hash, and event hash. |
| **EvidenceVerification** | Append-only result for each verification attempt: expected digest, observed digest if available, timestamp, actor, and `intact`, `mismatch`, or `missing` result. |
| **EvidenceDispositionEvent** | Append-only evidence hold/release, retention, or purge event. Active legal-hold state is derived from the latest hold event; the evidence metadata and historical test/closure references remain after file purge as a minimized tombstone. |

Each scope can have many assessment runs; each run pins one catalogue version and contains its own test runs, findings, risk decisions, and (when completed) closure record. `AssessmentScope` is the stable subject; `AssessmentRun` and its linked records are the immutable assessment history. Prior runs are never reused for a new review.

Use dedicated relationship tables with foreign keys instead of unconstrained polymorphic entity references. Versioned definitions, `AssessmentRun`, `TestRun`, `ClosureRecord`, `RiskAcceptance`, verification, and disposition records are append-only. The normal application exposes no update/delete operations for these records, and SQLite triggers reject `UPDATE` or `DELETE`; corrections create superseding/new rows and audit events. This protects against ordinary application operations, not a privileged database administrator able to alter the database or drop triggers.

## Evidence intake and integrity

1. Validate metadata, source path, scope, links, actor, required data classification, retention deadline, explicit data-screening attestation, and configured size limit before opening or copying the file.
2. Reject a symlink and any non-regular file. Check size before intake and enforce the byte limit again while streaming to protect against changes during reading.
3. Generate an opaque canonical lowercase hyphenated UUIDv4 storage filename with no extension; never derive a storage path from the submitted filename.
4. Stream the source once into a temporary file in the managed evidence directory while computing SHA-256 and byte count. Preserve only an optional bounded, sanitized display name; never store the submitted path or emit it in logs.
5. Flush and atomically place the completed file under its generated name. Record the baseline digest, size, metadata, and audit event in a database transaction. If the transaction fails, clean up the new file where possible and report the failure; `mg evidence reconcile` safely identifies and quarantines unreferenced files without silently deleting or adopting them.
6. On every subsequent verification, stream and hash the stored file again. Record an immutable `EvidenceVerification`; compare the observed digest and size with the ingestion baseline. Missing files and mismatches are explicit failures.
7. Reverify evidence relied upon by a closure immediately before closure evaluation. A mismatch or missing file cannot be treated as valid evidence.

SHA-256 demonstrates only that the bytes currently read match the digest recorded at intake. It does **not** prove who created or supplied the file, the trustworthiness of its source, the truth of its contents, or that the digest/database was not altered by a privileged operator. Provenance metadata, evidence review, access controls, and corroboration remain necessary.

### Evidence reconciliation

`mg evidence reconcile` runs as a dry run unless `--apply` is supplied. It scans only the managed evidence and quarantine directories, does not follow symlinks, and compares generated storage keys with database Evidence records:

- **Unreferenced regular file in the evidence directory:** report generated key, byte size, and computed SHA-256. With `--apply`, atomically move it to the owner-private quarantine directory and append an `evidence.orphan_quarantined` audit event containing only generated key, digest, size, actor, time, and quarantine expiry. Never create an Evidence row or infer source, owner, scope, classification, purpose, or retention from the file.
- **Unreferenced file already in quarantine:** report it as pending or previously quarantined based on the audit history. With `--apply`, append a missing quarantine event if a prior move succeeded but the database transaction failed; do not move it again.
- **Database record whose generated file is missing:** report Evidence ID and generated key. With `--apply`, append an `EvidenceVerification` result of `missing`; do not recreate or remove the database record.
- **Symlink, non-regular entry, or unexpected filename:** report an error without following, moving, or deleting it. Return non-zero if any such entry or database inconsistency remains.

The quarantine deadline is 30 calendar days after the successful `evidence.orphan_quarantined` audit event. Quarantined files inherit the evidence directory’s owner-only permissions; treat their contents as potentially confidential. Re-running `--apply` is idempotent: it must neither create duplicate quarantine events for an already recorded quarantine nor silently discard the object. If a move succeeded but its audit transaction failed, the next run detects the unrecorded quarantine file and completes the audit record, setting its expiry from that successful event. A failed operation reports the generated key and failed stage without exposing a source path or file contents.

The report prints one summary line (`orphan=N quarantined=N missing=N unsafe=N`) followed by rows sorted by generated key with the exact columns `kind`, `key_or_evidence_id`, `size_bytes`, `sha256`, `quarantine_until`, and `action`. `kind` is `ORPHAN`, `QUARANTINED`, `MISSING`, or `UNSAFE`; unavailable values are `-`. It never prints evidence contents, full filesystem paths, or raw display names. `--apply` requires `--actor`; dry-run does not mutate data.

Recovery is deliberately human-controlled. An operator must establish provenance and lawful handling independently, then re-ingest a quarantined file through the normal `mg evidence add` command with all required scope, owner/source, classification, purpose, retention, and screening-attestation metadata. The re-ingestion creates a new Evidence ID and digest record; reconciliation never adopts the orphan automatically. `mg evidence quarantine hold GENERATED_KEY --reason-code CODE` and `mg evidence quarantine release GENERATED_KEY --reason-code CODE` append hold-state audit events; the latest event determines whether a legal hold is active. An operator may use `mg evidence quarantine purge GENERATED_KEY --reason-code CODE` to remove a quarantined copy only after its deadline or after documented re-ingestion/disposition, and only when no legal hold is active. Purge appends an audit event and leaves that history intact.

### Privacy, classification, and retention

Every evidence item is assigned one of these classifications:

| Classification | V0.1 handling |
|---|---|
| **Public** | Approved for public release; still stored with integrity and retention metadata. |
| **Internal** | Non-public governance or operational evidence with no prohibited content. Store in the owner-private data directory. |
| **Confidential-minimized** | Necessary sensitive business information or strictly necessary personal data, minimized to the stated purpose and lawfully handled. Requires an owner/reviewer, a specific purpose, a retention deadline, and a host-provided encrypted volume. |
| **Prohibited** | Never ingested: secrets, private keys, credentials, passwords, authentication tokens, or unnecessary personal data. Also reject evidence the submitter is not authorized to provide. This value is an intake rejection category and is never persisted as an accepted Evidence classification. |

Before intake, the evidence owner must inspect and redact evidence and attest that it contains none of the prohibited material. The CLI requires `--classification`, `--purpose`, `--retention-until`, and `--confirm-no-prohibited-data`; it rejects missing values and `Prohibited`. V0.1 does not scan file contents for secrets or determine whether personal data is necessary or lawfully collected. The attestation and human review are required operational controls, not automated detection.

Store only data needed for traceability. Use stable actor/owner identifiers rather than names, email addresses, or contact details where possible. Source fields are safe source identifiers/labels, never local file paths or URLs containing credentials, tokens, or sensitive query values. Do not copy evidence contents into SQLite, audit events, terminal output, or error messages. Audit payloads use an allow-list of identifiers, actions, classification, digests, and short rationale codes; they exclude file contents, full paths, raw display names, and free-form rationale. Display names are optional, length-bounded, and must be reviewed for sensitive information. Do not log command-line argument values for evidence paths, purpose, or rationale.

The database, evidence, quarantine, and backup directories are owner-private. On POSIX systems, create directories with mode `0700` and files with mode `0600`; verify these modes on initialization and backup. Any additionally supported platform must provide and test equivalent owner-only ACLs. The application does not implement encryption: `Confidential-minimized` evidence may be used only when the operator confirms the host volume is encrypted and access is limited to the authorized local account. Backups inherit the most restrictive classification of their contents and require the same protected storage.

`retention_until` is mandatory and means the latest UTC calendar date (`YYYY-MM-DD`) by which the evidence file must be deleted. A legal hold blocks deletion. V0.1 does not delete files automatically: `mg evidence retention report` lists due/overdue files, and an authorized operator uses `mg evidence purge EVIDENCE_ID --reason-code CODE`. An open assessment does not override the retention deadline; purge can make its evidence unavailable and consequently block verified closure. Purge removes the managed file, appends an immutable disposition/audit event, and reduces the Evidence row to a minimal tombstone (ID, digest, size, classification, collected/ingested/disposition dates, retention deadline, generated storage key, stable actor IDs, reason code, and links). It clears the source reference, display name, purpose, and free-text limitations. Historical tests and closure records are not erased. Reports must indicate that purged evidence is no longer available for re-verification; past closure records remain snapshots of their original decision, not a claim that the file is still retained.

Backup manifests include a required `retention_until` no later than the earliest retention deadline of included evidence or quarantine object. Backups include all retained managed evidence and quarantined objects, with their separate object type, digest, size, and expiry in the manifest; backup creation refuses unrecorded quarantine objects until reconciliation succeeds. An active hold on any included object also blocks purging a backup that contains it; the purge command checks current hold state and refuses when the live state cannot be verified. `mg backup retention report` lists due/overdue backups and held objects; `mg backup purge PATH --reason-code CODE` deletes a backup before or on its manifest deadline only when no included object is held, and records the action in the live audit trail. Backup copies must not extend evidence retention beyond its deadline, except where an active legal hold applies. Operators remain responsible for running retention reports and purge commands on schedule.

Disposition reason codes are fixed enums, not free-form audit text: `retention-expired`, `privacy-request`, `reingested`, `superseded`, `legal-hold`, `hold-released`, and `other`. The CLI rejects unknown codes. Diagnostic output may identify the code but must not echo arbitrary path or rationale text into the audit trail.

V0.1 diagnostic output is transient on standard output/error; it does not create persistent diagnostic logs. The append-only audit trail and assessment history are retained for the lifetime of the local data store, with stable actor identifiers and no automatic per-record deletion. Decommissioning and disposal of the complete database and its backups follow the adopting organisation’s retention policy and are an explicit operator responsibility.

The configurable maximum evidence size is provided in local configuration (`evidence.max_bytes`) and enforced by both initial file-size inspection and streamed byte counting. V0.1 does not parse, preview, or execute evidence files and does not provide malware scanning or application-level encryption.

## Audit trail and hash-chain limitations

Every successful state mutation appends an audit event in the same SQLite transaction as the state change. Events contain a monotonic sequence, UTC time, actor, action, entity reference, and minimal before/after summary; they must not contain secrets or full evidence contents.

### Deterministic serialization and hash calculation

The canonical event object has exactly these fields: `schema_version` (integer), `sequence` (positive integer), `occurred_at` (valid UTC timestamp formatted `YYYY-MM-DDTHH:MM:SS.ffffffZ`, with seconds `00`–`59`), `actor`, `action`, `entity_type`, `entity_id` (non-empty strings), `payload` (object), and `previous_hash` (64 lowercase hexadecimal characters). `event_hash` is stored separately and is not included in the hash input. `payload` contains only allow-listed, non-secret audit metadata and supports strings, signed 64-bit integers, booleans, nulls, arrays, and objects; floats are not permitted.

Canonical JSON bytes are produced as follows:

- Encode as UTF-8 without a byte-order mark; all strings must be NFC-normalized and contain no unpaired surrogates.
- Sort object keys lexicographically by Unicode code point at every nesting level.
- Preserve array order. Emit JSON with no insignificant whitespace: comma separator `,`, colon separator `:`, no spaces.
- Emit non-ASCII characters directly as UTF-8. Escape `"` as `\"`, `\` as `\\`, backspace/form-feed/newline/carriage-return/tab as `\b`, `\f`, `\n`, `\r`, `\t`; encode every other U+0000–U+001F character as lowercase `\u00xx`. Do not escape `/`.
- Encode integers in base 10 without leading zeroes and within signed 64-bit range; use lowercase `true`, `false`, and `null`. Reject floating-point values, NaN, and infinities.
- Do not append a newline to the canonical JSON bytes.

For an event `E`, calculate:

```text
event_hash = lowercase_hex(
  SHA256(UTF8("MG-AUDIT-EVENT-v1\n") || canonical_json_bytes(E))
)
```

The prefix includes exactly one LF byte. The first event’s `previous_hash` is 64 ASCII zeroes; each subsequent event includes the preceding event’s hash. Catalogue digests use the same canonical JSON rules and the separate prefix `MG-CATALOGUE-v1\n`.

The following fixed vector is normative; the displayed canonical event has no trailing newline, and its hash input is the one-line prefix followed immediately by those bytes:

```text
{"action":"requirement.created","actor":"reviewer-1","entity_id":"REQ-1","entity_type":"requirement","occurred_at":"2026-01-02T03:04:05.000000Z","payload":{"source":"policy-v1"},"previous_hash":"0000000000000000000000000000000000000000000000000000000000000000","schema_version":1,"sequence":1}
SHA-256: acfa9d0f2c40297f8692fa8121e64ba30d796cfd32645dfaa30734fc32560bee
```

`audit verify` recomputes sequence and hashes and reports the first break. The application does not update or delete existing events; SQLite triggers reject ordinary SQL updates/deletes.

This provides **tamper evidence within the database**, not tamper-proof storage, non-repudiation, or independent proof of event time. The proposed audit hash chain can detect modification, deletion, or reordering when subsequent linked events remain, but cannot detect truncation of the final events without an independent trusted checkpoint. Independent signed checkpoints are a future enhancement and out of scope for MVP v0.1. This also means a change to the final event with no later link is not detectable. An administrator capable of rewriting the database can rewrite the events and chain. V0.1 does not create or manage signing keys.

**Future option, out of scope for v0.1:** periodically export a signed checkpoint of the latest event sequence and hash using a key held outside the database host, and publish/store it in an independently controlled location. This would require a separately reviewed key-custody, rotation, verification, and recovery design.

## Workflow and closure rules

### Assessment and remediation

- Record each test with scope, criteria, one of the defined test outcomes, tester, date, limitations, and evidence links. Test outcomes are distinct from both definition and implementation status.
- A `Fail` test creates or references a finding. Remediation actions have an owner and due date. `Not tested` and `Not applicable` require recorded reasons; a not-applicable decision also requires review.
- Retesting creates a new `TestRun` linked to the prior run and finding; it never overwrites a failed result.
- A finding can be `closed` after successful retesting or `risk_accepted` after a valid risk acceptance. Risk acceptance does not turn a failed test into a pass.

### Residual-risk acceptance metadata

Risk acceptance is permitted only when the actor supplies:

- named approver and authority/delegation reference for the affected scope;
- explicit rationale and description of residual exposure;
- decision date;
- mandatory review deadline later than the decision date;
- affected scope, controls, findings, conditions, and evidence considered.

V0.1 records these claims but does not cryptographically authenticate the approver or independently verify their delegated authority. The CLI should require authority metadata and a future review deadline; it must not infer approval from a user’s role label alone. Acceptance cannot waive an external legal or contractual obligation.

### Closure gates

**Verified closure** is allowed only when all of the following hold:

1. The scope, catalogue version, requirements, and applicable control instances are explicit.
2. Every required control has a latest test outcome of `Pass`; `Not tested` or `Fail` blocks verified closure. `Not applicable` is allowed only with a documented, reviewed applicability decision and is never represented as a pass.
3. All evidence relied upon for the closure has a current verification result of `intact`; missing or mismatched evidence blocks verified closure.
4. No linked finding remains open, in remediation, or awaiting retest.
5. Traceability, test results, remediation, and required approvals are recorded.
6. A named closure approver and rationale are recorded.

**Risk-accepted closure** is a separate outcome, not a passing assessment. It may be used for unresolved exposure only when each unresolved finding has a linked, complete, authorised, in-scope risk acceptance with a rationale, decision date, and review deadline. Invalid or missing evidence cannot be relied upon; if the approver accepts that the control remains unverified because evidence is invalid or unavailable, the closure must explicitly record this limitation and remain `risk_accepted`, never `verified`. Accepted findings remain visible as `risk_accepted` and are reviewable/reopenable at the deadline or on a defined trigger.

If authority or applicability is uncertain, the application blocks closure and records the reason for escalation. Closure records are immutable snapshots; reopening creates a new event/assessment state and preserves the prior closure record.

## Backup and recovery

V0.1 provides explicit local backup and restore commands; it does not assume that copying a live SQLite database file is safe.

**Backup procedure:**

1. Acquire the single-user application lock and pause mutations.
2. Create a consistent database snapshot with SQLite’s backup API.
3. Copy managed evidence and recorded quarantine objects to a temporary backup directory, rejecting symlinks and verifying each copied file against its stored digest.
4. Write a manifest containing database schema/catalogue versions, backup time, required retention deadline, included object type/key, sizes, expiry dates, and SHA-256 digests. Refuse an expiry later than the earliest included evidence retention deadline or quarantine expiry.
5. Run database integrity, foreign-key, audit-chain, and evidence checks on the backup.
6. Atomically rename the completed temporary directory to the requested backup destination. Report and retain failed backups for diagnosis; never report success on a partial backup.

**Restore procedure:** Restore only to a new, empty destination; do not overwrite an existing data directory. Verify the manifest, database integrity (`PRAGMA integrity_check`), foreign keys, audit chain, catalogue snapshots, and evidence digests before marking the restored copy usable. Record restore metadata and perform a documented sample workflow check. Backup storage and retention must follow the operator’s sensitivity and recovery requirements; v0.1 does not prescribe a remote service or retention schedule.

## Input validation and storage safety

- Validate IDs, enums, dates, required fields, field lengths, catalogue versions, scope membership, and foreign-key references at the service boundary and database boundary where practical.
- Parse JSON with strict schema checks: reject unknown/missing required fields, duplicate control IDs, unsupported catalogue versions, invalid status values, and invalid references.
- Validate evidence classification against `Public`, `Internal`, `Confidential-minimized`, and the rejected intake value `Prohibited`; require stable owner/collector IDs, a reviewed safe source label or reference (not a filesystem path or URL), bounded purpose text, a valid UTC `YYYY-MM-DD` retention date, and an explicit screening attestation. Require reviewer and encrypted-volume confirmation for `Confidential-minimized`. Reject prohibited classification before opening the source.
- Use parameterized SQL for every value. Never interpolate user input into SQL, file paths, or shell commands.
- Generate evidence filenames from UUIDs; sanitize and length-bound original filenames used only for display.
- Reject symlinks and non-regular files. Enforce a configurable maximum file size both before and during streaming. Write temporary files in the destination filesystem and use atomic placement.
- Use explicit transactions for changes spanning multiple rows. Enable SQLite foreign keys on every connection and keep migrations versioned.
- Do not expose a network listener or permit concurrent multi-user writes in v0.1.

## CLI command specification

All mutating commands require `--actor`. Paths for the database, evidence directory, and size limit are supplied through validated local configuration or explicit global options. Commands return non-zero status on validation, integrity, or closure-gate failure and explain the failed condition.

| Command | Purpose and key arguments |
|---|---|
| `mg init` | Create the local database/evidence directory and apply migrations; refuse to overwrite existing data. |
| `mg catalogue validate --version VERSION` | Validate JSON schema, unique/stable IDs, allowed catalogue statuses, references, and required fields. |
| `mg catalogue render --version VERSION [--check]` | Generate Markdown from the versioned JSON; `--check` fails if the checked-in generated Markdown differs. |
| `mg catalogue load --version VERSION` | Load an immutable version snapshot; reject a version already stored with different canonical content. |
| `mg scope create --label LABEL --boundary TEXT` | Create an immutable assessment subject and boundary; a material boundary change creates a new scope. |
| `mg assessment start --scope SCOPE --catalogue-version VERSION --period START/END --assessor ID --trigger CODE` | Start an immutable assessment run pinned to one scope and catalogue version. |
| `mg assessment abandon --assessment RUN_ID --reason-code CODE` | Record an abandoned run as an audit event; do not delete or reuse the run. |
| `mg requirement add ...` | Add a scoped requirement with source/version, statement, applicability rationale, owner, and review date. |
| `mg trace link --scope SCOPE --requirement ID --control CONTROL_ID` | Create or inspect a requirement-to-control link for the specified catalogue version. |
| `mg control assign --scope SCOPE --control CONTROL_ID --owner OWNER --due DATE` | Create a scoped control instance and assign accountability/deadline without changing catalogue status. |
| `mg evidence add PATH --scope SCOPE --source SOURCE --owner OWNER --collected-at TIME --classification CLASS --purpose TEXT --retention-until DATE --confirm-no-prohibited-data [--reviewer REVIEWER --confirm-encrypted-volume] ...` | Validate privacy metadata and screening attestation before reading the source, securely copy/hash the file, create evidence metadata, and link it to selected records. `--reviewer` and `--confirm-encrypted-volume` are mandatory for `Confidential-minimized`; `Prohibited` is rejected. |
| `mg evidence verify EVIDENCE_ID` | Rehash the stored file, append a verification record, and return intact/mismatch/missing explicitly. |
| `mg evidence hold EVIDENCE_ID --reason-code CODE` | Append a legal-hold event; block evidence and backup purge while the hold is active. |
| `mg evidence release EVIDENCE_ID --reason-code CODE` | Append a legal-hold release event; preserve the prior hold in history. |
| `mg evidence reconcile [--apply]` | Dry-run by default; print a stable count line and sorted rows for orphan files, quarantined files, missing references, and unsafe entries. `--apply` requires `--actor`, quarantines unreferenced files, records missing verifications, and never adopts or deletes an orphan. |
| `mg evidence quarantine hold GENERATED_KEY --reason-code CODE` | Record an active legal hold for a quarantined object. |
| `mg evidence quarantine release GENERATED_KEY --reason-code CODE` | Record release of a previously recorded quarantine hold. |
| `mg evidence quarantine purge GENERATED_KEY --reason-code CODE` | Purge a quarantined object after expiry or deliberate re-ingestion/disposition, unless held; retain audit history. |
| `mg evidence retention report` | List evidence whose retention deadline is due or overdue, without exposing file contents or full paths. |
| `mg evidence purge EVIDENCE_ID --reason-code CODE` | Remove an evidence file when not under legal hold; clear sensitive metadata and retain a minimal tombstone and history. |
| `mg test record --assessment RUN_ID --control INSTANCE --outcome OUTCOME ...` | Record a test in the selected assessment run with method, criteria, actor/tester, date, rationale, and evidence links. |
| `mg finding create --assessment RUN_ID --test TEST_ID ...` | Record a finding in the selected assessment run, with accountable owner and due date linked to test/control/requirement. |
| `mg remediation record --finding ID --action TEXT --owner OWNER --due DATE` | Append a remediation action/update; do not overwrite prior actions. |
| `mg retest --assessment RUN_ID --finding ID ...` | Record a new test in the selected assessment run, linked to the finding and previous run; update finding state from the result. |
| `mg risk accept --assessment RUN_ID --finding ID --approver PERSON --authority REF --rationale TEXT --decided-at TIME --review-by DATE` | Record the complete, scoped residual-risk acceptance and preserve the finding as risk-accepted. |
| `mg close --assessment RUN_ID --type verified\|risk-accepted --approver PERSON ...` | Evaluate closure gates, reverify relied-upon evidence, and create an immutable closure snapshot or return explicit blockers. |
| `mg audit verify` | Recompute sequence and hash-chain values and report the first invalid event, if any. |
| `mg backup create DEST --retention-until DATE` | Create and verify a consistent database, evidence, and quarantine backup; reject retention beyond included objects’ deadlines. |
| `mg backup verify PATH` | Verify a backup without restoring it. |
| `mg backup restore PATH --to NEW_EMPTY_DEST` | Restore and validate into a new destination; refuse overwrite. |
| `mg backup retention report` | List backup manifests whose retention deadline is due or overdue. |
| `mg backup purge PATH --reason-code CODE` | Delete a backup on or before its manifest deadline and record the action in the live audit trail. |

## MVP v0.1 acceptance criteria

1. **Catalogue source and history**
   - JSON is the sole structured source; generated Markdown matches it byte-for-byte under `render --check`.
   - The initial version contains all 12 unique catalogue IDs, every required field, and `Proposed` as each definition status.
   - Attempting to alter an existing version or reuse a retired ID fails; new versions preserve previous definitions and assessment references.
   - Tests prove definition status, implementation status, and test outcome use their separate enums and cannot update or imply one another.

2. **Requirements and control assignment**
   - Requirements link to one or more scoped control instances and can be queried in both directions.
   - Controls record owners and deadlines; invalid dates, unknown controls, cross-scope links, and invalid catalogue versions are rejected.
   - Mutations are transactional and produce audit events.

3. **Evidence integrity**
   - Intake streams files into generated names, calculates SHA-256 while copying, records metadata, rejects symlinks/non-regular files, and enforces the configured size limit before and during copying.
   - Reverification of unchanged files returns `intact`; a changed file returns `mismatch`; a removed file returns `missing`.
   - Verification history is append-only. A failed integrity check blocks verified closure and cannot be represented as a pass.
   - Tests include zero-byte, boundary-size, over-limit, symlink, changed, and missing-file cases.

4. **Privacy and retention**
   - Intake requires a permitted classification, owner, purpose, valid UTC `YYYY-MM-DD` retention deadline, and explicit prohibited-content attestation. `Prohibited` is rejected before the source file is opened; a missing attestation is rejected.
   - `Confidential-minimized` intake is rejected unless reviewer and encrypted-host-volume confirmation are supplied. Initialization and backup tests verify POSIX directories are `0700` and files are `0600`; any supported non-POSIX platform must pass equivalent owner-only ACL tests.
   - A test using unique sentinel values in a source path, display name, purpose, and evidence content confirms they do not appear in command output, transient diagnostics, or audit payloads. Evidence bytes never appear in SQLite or logs. Purge tests confirm source reference, display name, purpose, and free-text limitations are cleared while the specified minimal tombstone remains.
   - Retention reports identify due and overdue evidence/backups. Purge tests verify legal holds block evidence and backup deletion, permitted purge removes file bytes and sensitive metadata while preserving a tombstone/history, and backup expiry cannot extend source retention. Assessment closure must detect purged/missing evidence and must not claim verified closure based on it.
   - Tests reject missing owner/purpose/retention/screening metadata, unsupported classifications, and prohibited-category intake. Documentation explicitly requires manual pre-screening and states that v0.1 does not detect secrets or determine lawful data use.

5. **History and data-model invariants**
   - AssessmentScope remains a stable boundary; each AssessmentRun represents a separate immutable review cycle and pins one catalogue version. New cycles never overwrite earlier assessment/test/closure history.
   - RequirementControlLink has no status column. Withdrawal is an append-only audit event; active-link queries correctly derive link state from its absence.
   - Application-operation and SQLite-trigger tests prove `UPDATE` and `DELETE` are rejected for AssessmentRun, TestRun, and ClosureRecord. Tests also prove corrections and retests create new records and preserve prior values.

6. **Machine-readable contracts and audit hashing**
   - Catalogue validation enforces the exact documented keys, types, enums, ID/version rules, duplicate-key rejection, and no unknown fields; the Markdown generator renders the JSON source byte-for-byte.
   - Canonical serialization tests reproduce the normative audit vector exactly, including the prefix, UTF-8 bytes, field sorting, separators, timestamp format, and no trailing newline. Reordering object keys or changing insignificant input whitespace yields the same canonical hash; changing a field, previous hash, array order, or schema version is detected.
   - Non-NFC strings, floats, invalid timestamps, malformed hashes, duplicate JSON keys, and unsupported event fields are rejected. Catalogue digest calculation uses the documented separate prefix and identical canonical JSON rules.

7. **Evidence reconciliation**
   - Default reconciliation is read-only and reports the exact documented summary counts and stable, key-sorted columns without changing files or database state.
   - `--apply` moves an unreferenced generated regular file to quarantine, records digest/size/expiry, and never creates an Evidence row. A database-referenced missing file creates an append-only `missing` verification; it is not silently removed.
   - Tests simulate a failed audit/database transaction after the quarantine move and confirm a later `--apply` records the already-quarantined file without moving, deleting, or duplicating its event. Repeated apply is idempotent.
   - Symlinks, non-regular files, and unexpected names are reported as unsafe and are neither followed nor moved. Recovery requires normal evidence intake with provenance and privacy metadata, creates a new Evidence ID, and never adopts an orphan automatically.
   - Quarantine hold/release and expiry/purge tests prove held objects cannot be purged, objects are reported due at 30 calendar days, and expired or deliberately re-ingested objects can be purged only with an audit event; purge leaves audit history intact.

8. **Testing, findings, and remediation**
   - Tests retain scope, criteria, method, actor, time, outcome, and evidence links.
   - Findings have owners and deadlines; remediation and retest produce new history records.
   - `Fail` retests do not close findings or overwrite earlier outcomes. `Not tested` and `Not applicable` do not count as passing retests.

9. **Risk acceptance and closure**
   - Risk acceptance requires approver, authority reference, rationale, decision date, review deadline, and linked scope/finding.
   - Verified closure is blocked by any required `Not tested`/`Fail` result, unverified relied-upon evidence, open finding, or missing approval. `Not applicable` requires a reviewed rationale and is not counted as a pass.
   - Risk-accepted closure is clearly distinct from verified closure, keeps accepted findings visible, and rejects incomplete or expired acceptance metadata.
   - Tests cover each closure blocker and both allowed closure paths.

10. **Audit and recovery**
   - Each successful mutation appends an audit event in the same transaction. Tests confirm hash-chain verification detects modification, deletion, or reordering when subsequent linked events remain.
   - Tests and documentation confirm that truncation of the final events (and changes to a final event with no later link) cannot be detected without an independent trusted checkpoint. Independent signed checkpoints remain a future enhancement, out of scope for v0.1.
   - Backup includes a consistent database snapshot, all managed evidence and recorded quarantine objects, and a digest/retention manifest; backup verification checks SQLite integrity, foreign keys, audit chain, evidence hashes, and owner-only permissions.
   - Restore refuses a non-empty destination and does not report success until all validations pass.
   - A documented restore exercise successfully restores a sample assessment and verifies its evidence and audit chain.

11. **Security and operational boundaries**
   - Tests confirm parameterized query paths, strict enum/field validation, path-safe generated names, and non-zero CLI exit on failure.
   - Documentation states that SHA-256 does not prove authenticity, the audit chain is not tamper-proof against a database administrator, local actor names are not authenticated, and the MVP is single-user/local-only.

## Deliberately deferred

Web UI, multi-user authentication/authorization, remote/object storage, external signing or independent audit checkpoints, encryption/key management implemented by the application, automated control execution, malware scanning, regulatory mappings, and automated legal applicability decisions are out of scope for v0.1. Each requires separate threat, privacy, operational, and maintenance review.
