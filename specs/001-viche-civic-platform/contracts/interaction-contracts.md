# Interaction Contracts: Viche Civic Platform Foundation

**Purpose**: Define user-facing and system-facing interaction promises without
choosing implementation transport, framework, or endpoint names.

## Contract Principles

- All clients operate against the same authoritative civic workflows.
- Public portals, member cabinets, operator consoles, mobile apps, messenger
  adapters, and external clients must not create conflicting sources of truth.
- Mutating actions must return a durable status and, where authoritative, an
  audit reference or proof-bundle reference.
- Public read interactions must expose public-safe data only.

## Public Observer Interactions

### View Public Issue

**Input**: issue identifier, optional language, optional territory/topic filters.

**Output**: issue summary, proposal graph summary, public status, related panels,
resolutions, follow-up state, public-safe evidence links, translation status.

**Rules**:

- Legal identities of ordinary members are not exposed.
- Ukrainian authoritative text is identified where official records exist.

### Verify Public Artifact

**Input**: artifact identifier or public commitment.

**Output**: artifact metadata, public-safe commitment, audit reference,
transparency checkpoint reference, signature or authority status, verification
result.

**Rules**:

- Verification must not require access to raw PII.
- Failed verification must distinguish missing artifact, altered artifact, and
  unavailable checkpoint.

## Member Interactions

### Create Membership Profile

**Input**: consent confirmations, language preference, notification preference,
baseline account details.

**Output**: member state, current participation permissions, required next steps
for stronger actions.

**Rules**:

- Consent versions must be recorded.
- Member must be able to understand current participation mode.

### Submit Civic Proposal

**Input**: title, body, territory or jurisdiction, topic, language, optional
evidence, requested disclosure mode.

**Output**: proposal identifier, moderation state, candidate relation summary,
public status, appeal or correction route.

**Rules**:

- Candidate duplicates or alternatives require reviewable handling.
- Rejected or limited submissions must include a public-safe reason.

### Accept Mandate Invitation

**Input**: invitation reference, required assurance proof state, conduct
acknowledgement, conflict declaration, availability confirmation, disclosure
mode confirmation.

**Output**: mandate state, panel seat state, next briefing step, audit reference.

**Rules**:

- Acceptance is not complete until required proof, conduct acknowledgement, and
  conflict declaration are recorded.
- Refusal and timeout must route to reserve seating policy.

## Operator Interactions

### Freeze Eligible Pool

**Input**: issue or panel scope, territory, eligibility policy, stratification
rules, weighting rules, exclusions, cooldown rules, freeze authority.

**Output**: eligibility snapshot, public-safe pool commitment, policy
commitment, audit reference.

**Rules**:

- Pool freeze precedes draw execution.
- Later policy changes require a new snapshot.

### Publish Resolution

**Input**: resolution text, authoritative language marker, translation set,
decision record, dissent notes if any, signature state, proof-bundle request.

**Output**: public resolution, translation status, proof bundle, follow-up
workflow state.

**Rules**:

- Publication must identify Ukrainian authoritative text.
- Correction must preserve prior published commitments and explain the change.

### Record Official Follow-Up

**Input**: correspondence item, recipient, delivery evidence, deadline,
response or non-response, escalation decision.

**Output**: correspondence lifecycle state, public dashboard state, audit
reference.

**Rules**:

- Weak or manual delivery proof must be labeled with lower assurance.
- Public state must show overdue and escalation status.

### Validate External Signature

**Input**: signed document reference, detached signature if applicable, workflow
context, requested jurisdiction policy, and public disclosure mode.

**Output**: validation report reference, validation result, policy module
version, public-safe signer certificate summary, revocation and timestamp
summary, warnings, errors, and audit reference.

**Rules**:

- Original signed document artifacts must be preserved unchanged.
- Unsupported policy modules must fail closed for authoritative workflow use.
- Validation must not expose private key material or sealed identity payloads.

### Create Internal Signature Attestation

**Input**: accepted external validation report, original document commitment,
workflow action, signer or authority summary, and disclosure mode.

**Output**: internal attestation reference, linked audit event, public-safe proof
summary, and attestation status.

**Rules**:

- Internal attestations reference external signature evidence; they do not
  replace the external legal signature.
- A disputed, expired, or superseded external validation result must propagate to
  dependent internal attestation status.

## Safety and Moderation Interactions

### Report Incident

**Input**: report type, affected object, reporter disclosure mode, evidence,
urgency, confidentiality request.

**Output**: incident reference, triage state, expected review path.

**Rules**:

- Confidential facts are not public by default.
- Safety reports involving threats, doxxing, coercion, or bribery must be
  triaged as high priority.

### Decide Moderation or Conduct Case

**Input**: incident reference, decision, rationale, affected object state,
appeal availability, public-safe summary.

**Output**: updated object state, incident state, public-safe rationale, audit
reference where authoritative.

**Rules**:

- Decisions must distinguish personal privacy facts from public rationale.
- Mandate conduct decisions must preserve rotation and accountability records.
