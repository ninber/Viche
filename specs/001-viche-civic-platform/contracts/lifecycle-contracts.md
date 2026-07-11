# Lifecycle Contracts: Viche Civic Platform Foundation

**Purpose**: Define required states and transitions for major civic workflows.

## Proposal Lifecycle

```text
draft -> submitted -> screening -> public | limited | rejected
public -> relation_review -> linked | split | merged | appealed
public -> eligible_for_deliberation -> assigned_to_issue -> panel_candidate
```

**Rules**:

- Rejection, limitation, merge, split, or reclassification requires a rationale.
- Public status must be understandable to the submitting participant.
- Appeals must preserve the original decision history.

## Panel Lifecycle

```text
candidate_pool_frozen -> invited -> accepted -> seated -> briefed ->
deliberating -> drafting -> voting -> published -> follow_up -> archived
```

**Rules**:

- Pool freeze and sortition proof precede seating.
- A panel cannot deliberate officially until mandate acceptance and conflict
  declarations are recorded.
- Published panels must retain public-safe composition and process metadata.

## Mandate Lifecycle

```text
invited -> accepted | declined | timed_out
accepted -> seated -> active
active -> completed | recused | removed
completed | recused | removed -> cooled_down
```

**Rules**:

- Mandates are temporary and non-transferable.
- Conflict disclosure is required before active deliberation.
- Removal, recusal, and reserve replacement must be auditable.
- Cooldown rules must prevent mandate capture.

## Deliberation Lifecycle

```text
agenda_prepared -> evidence_pack_published -> hearing_scheduled ->
hearing_completed -> summary_review -> draft_resolution -> adopted |
returned_for_revision
```

**Rules**:

- Evidence must identify source type and review state.
- Summaries must preserve material disagreement.
- AI-assisted summaries require provenance and human review state.

## Resolution Lifecycle

```text
draft -> reviewed -> adopted -> signed -> published -> corrected | archived
```

**Rules**:

- Authoritative Ukrainian text is required for publication.
- Translations must have explicit status.
- Correction does not delete the existence of the prior public artifact.

## Correspondence Lifecycle

```text
draft -> signed -> sent -> delivery_confirmed -> acknowledged -> answered ->
published -> closed
```

**Exception states**:

```text
overdue
rejected
needs_escalation
```

**Rules**:

- Delivery proof strength must be visible.
- Overdue state must be public-safe and deadline-based.
- Responses must link back to resolution or issue context.

## Incident Lifecycle

```text
reported -> triaged -> investigating -> decided -> appealed | remediated ->
closed
```

**Rules**:

- Confidentiality classification is required at intake.
- High-risk safety issues must receive priority triage.
- Public rationale must not disclose protected information.

## Audit Lifecycle

```text
event_created -> sequenced -> signed_or_authorized -> checkpointed ->
published_or_confidentially_retained
```

**Rules**:

- Authoritative events cannot be silently deleted, replaced, or reordered.
- Confidential events may be retained privately while still contributing
  public-safe commitments where appropriate.
