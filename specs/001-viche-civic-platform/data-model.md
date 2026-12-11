# Data Model: Viche Civic Platform Foundation

**Purpose**: Define domain entities, relationships, validation rules, and state
transitions before implementation. This is a conceptual model, not a database
schema.

## Entity Overview

### Member

Represents a person participating in Viche.

**Key attributes**: internal member ID, account status, membership status,
consent records, preferred language, participation modes, assurance levels,
public display identity, notification preferences, eligibility status summary.

**Relationships**: has identity assertions, can submit proposals, can receive
mandates, can disclose conflicts, can participate in panels, can be linked to
incidents confidentially.

**Validation rules**:

- A member must have current consent for active participation.
- Public identity display must not expose legal identity unless required and
  authorized by the workflow.
- Stronger assurance is required for panel service and formal signing actions.

### Identity Assertion

Represents a proof event that increases confidence in a member's identity,
eligibility, or signing authority.

**Key attributes**: assertion type, assurance level, provider reference, proof
timestamp, expiry if applicable, verification status, privacy classification.

**Relationships**: belongs to member; may support eligibility snapshots,
mandate acceptance, resolution signing, or correspondence signing.

**Validation rules**:

- Public artifacts may reference commitments or verification status, not raw
  private proof data.
- Expired or revoked assertions cannot support new high-assurance actions.

### Issue

Represents a civic problem space.

**Key attributes**: title, description, territory, jurisdiction, topic tags,
status, signal count, deliberation eligibility, public visibility state.

**Relationships**: groups proposals, evidence, deliberation sessions,
resolutions, and correspondence.

### Proposal

Represents a civic idea, problem report, or recommendation candidate.

**Key attributes**: submitter reference, language, title, body, territory,
topic, moderation state, public status, created time, relation summary.

**Relationships**: belongs to issue; has proposal relations; may include
evidence artifacts; may feed a panel agenda.

**Validation rules**:

- Similarity suggestions do not automatically merge proposals.
- Moderation decisions must include reason and appeal/split path where allowed.

### Proposal Relation

Represents a typed edge between civic content items.

**Allowed relation types**: duplicate_of, near_duplicate_of, alternative_to,
supports, conflicts_with, depends_on, supersedes, evidence_for,
evidence_against.

**Validation rules**:

- Merge or split actions require a human-reviewable rationale.
- Opposing alternatives must not be collapsed into duplicates solely because of
  topic similarity.

### Eligibility Snapshot

Represents the committed eligible pool and policy used for a draw.

**Key attributes**: scope, territory, issue or panel reference, eligibility
criteria, stratification rules, weighting rules, exclusions, cooldown rules,
pool commitment, policy commitment, freeze timestamp.

**Relationships**: used by sortition draw; references members privately through
public-safe commitments.

**Validation rules**:

- Snapshot must be frozen before draw execution.
- Policy and pool commitments must be available for public verification without
  exposing raw member identities.

### Sortition Draw

Represents a reproducible selection event.

**Key attributes**: draw purpose, eligible snapshot reference, randomness
commitments, selected seats, reserve list, transcript, operator authority,
publication status, proof bundle.

**Relationships**: creates panel seats and mandate invitations; creates audit
events and transparency checkpoints.

**Validation rules**:

- Draw transcript must be replayable from public-safe artifacts.
- Replacement history must preserve the reason for each change.

### Panel

Represents a rotating deliberative body.

**Key attributes**: scope, level, topic, status, mandate dates, composition
metadata, agenda, evidence pack state, publication state.

**Relationships**: has panel seats, mandates, deliberation sessions, resolutions,
and correspondence.

**Lifecycle**:

candidate_pool_frozen -> invited -> accepted -> seated -> briefed ->
deliberating -> drafting -> voting -> published -> follow_up -> archived

### Mandate

Represents temporary civic responsibility for a selected member.

**Key attributes**: member reference, panel role, disclosure mode, term start,
term end, acceptance state, conflict state, conduct acknowledgement, exit state.

**Lifecycle**:

invited -> accepted | declined | timed_out -> seated -> active -> recused |
removed | completed -> cooled_down

**Validation rules**:

- A member may not hold incompatible simultaneous mandates.
- Term extension, transfer, sale, inheritance, or privatization is forbidden.
- Conflict disclosure state is required before active deliberation.

### Deliberation Session

Represents hearings, briefings, meetings, or drafting sessions.

**Key attributes**: session type, agenda, participants, evidence references,
witness/expert references, transcript or minutes, summary, disagreement map,
visibility state.

**Validation rules**:

- Evidence classifications must distinguish facts, claims, testimony, expert
  opinions, assumptions, rumors, and emotional impressions.
- Summaries must preserve material disagreement.

### Evidence Artifact

Represents documents, testimony, media, datasets, references, or expert inputs.

**Key attributes**: source, type, provenance, review state, privacy
classification, language, translation state, relation to proposals or sessions.

**Validation rules**:

- Confidential or personal evidence must not be published without authorization.
- Corrections must preserve prior artifact commitments where public records have
  already been created.

### Resolution

Represents an adopted panel recommendation.

**Key attributes**: authoritative Ukrainian text, translation set, adoption
method, decision record, dissent notes, signature state, publication state,
correction state, proof bundle.

**Lifecycle**:

draft -> reviewed -> adopted -> signed -> published -> corrected | archived

**Validation rules**:

- Authoritative text and translation status are required before publication.
- Public proof must identify the artifact commitment and decision record.

### Official Correspondence

Represents formal letters, requests, answers, deadlines, and follow-up.

**Key attributes**: recipient institution, related resolution, outgoing text,
signature state, delivery channel, delivery proof strength, deadline, response,
public state, escalation state.

**Lifecycle**:

draft -> signed -> sent -> delivery_confirmed -> acknowledged -> answered ->
published -> closed

**Exception states**: overdue, rejected, needs_escalation.

### Signed Document

Represents an externally signed document or container attached to a Viche
workflow.

**Key attributes**: document identifier, source workflow, original artifact
commitment, signature container format, detached or embedded signature marker,
language, preservation state, privacy classification, validation state.

**Relationships**: may support resolutions, mandates, official correspondence,
evidence artifacts, or internal signature attestations.

**Validation rules**:

- The original artifact and signature evidence must be preserved unchanged.
- Public proof may expose document commitments and validation summaries, not
  sealed personal data or private key material.

### Signature Validation Report

Represents a normalized validation result from the signature compatibility
layer.

**Key attributes**: signed document reference, validation time, signature
format, validation result, signer certificate summary, trust source, trust-list
version, OCSP/CRL status, timestamp evidence, policy module, warnings, errors,
raw report commitment.

**Relationships**: belongs to a signed document; may support internal signature
attestations and public proof bundles.

**Validation rules**:

- The report must identify the policy module and version used.
- Validation must distinguish cryptographic validity, trust-chain validity,
  revocation status, timestamp status, and policy conformance.

### Signature Policy Module

Represents a country or jurisdiction-specific validation adapter.

**Key attributes**: module ID, country or jurisdiction, version, supported
formats, accepted trust sources, certificate policy rules, revocation rules,
timestamp rules, report normalization mapping, public disclosure policy.

**Relationships**: used by signature validation reports; may be linked to
implementation conformance fixtures.

**Validation rules**:

- Modules must be versioned and auditable.
- Country-specific rules must not require changing core Viche civic lifecycles.

### Internal Signature Attestation

Represents a Viche-created internal proof that links an external validation
result to a Viche workflow action.

**Key attributes**: attestation ID, source signed document commitment,
validation report reference, policy module version, workflow action, signer or
authority summary, created time, audit event reference, public-safe status.

**Relationships**: may attach to resolutions, mandates, correspondence, audit
events, or transparency checkpoints.

**Validation rules**:

- Internal attestations must not claim to replace or reinterpret the original
  legal signature.
- Internal attestations must reference the original document hash and validation
  report.

### Audit Event

Represents an append-only authoritative event.

**Key attributes**: sequence, prior event commitment, payload commitment,
event type, actor or authority, timestamp, signature or authority proof,
privacy classification.

**Validation rules**:

- Administrative access must not allow silent deletion, replacement, reordering,
  or alteration.
- Personal data should not be embedded directly in public audit payloads.

### Transparency Checkpoint

Represents a public verification point for audit history.

**Key attributes**: checkpoint time, root commitment, covered sequence range,
signature, publication locations, monitor status.

### AI Artifact

Represents derived automation output.

**Key attributes**: artifact type, input references, model/provider reference,
generation time, confidence or limitation notes, human review state, superseded
state.

**Validation rules**:

- AI artifacts are not authoritative civic decisions.
- Public summaries require provenance and review state.

### Incident

Represents safety, privacy, conduct, moderation, or operational issues.

**Key attributes**: report type, confidential facts, affected entities,
review owner, decision, appeal state, public-safe rationale, remediation state.

**Validation rules**:

- Incident records must protect private identities and sealed moderation data.
- Public rationale must be sufficient for accountability without creating
  harassment or privacy risk.

## Aggregate Boundaries

- **Trust aggregate**: Member, Identity Assertion, Eligibility Snapshot,
  Sortition Draw, Signed Document, Signature Validation Report, Signature Policy
  Module, Internal Signature Attestation, Audit Event, Transparency Checkpoint.
- **Civic signal aggregate**: Issue, Proposal, Proposal Relation, Evidence
  Artifact.
- **Deliberation aggregate**: Panel, Mandate, Deliberation Session, Resolution.
- **Follow-up aggregate**: Official Correspondence, deadlines, responses, public
  dashboard state.
- **Safety aggregate**: Incident, moderation decisions, appeals, conduct
  outcomes.

## Derived Read Models

- Public issue index
- Proposal graph view
- Panel dashboard
- Resolution and follow-up dashboard
- Transparency/audit explorer
- Signature validation and attestation view
- Member cabinet eligibility view
- Operator moderation and incident queues

Derived read models must not become sources of truth.

## Software-origin and poll extensions (FR-035–046)
- NodeIdentity: stable node ID, genesis commitment, trust-root ID, public node key.
- AuthorizedSource: canonical repository immutable provider ID plus URI, allowed
  ref/workflow identity, approval record and epoch. URI alone is not identity.
- ReleaseManifest: content digest, source commit/tree, per-component OCI/binary
  digests, dependency locks/SBOM commitments, builder provenance, migration,
  policy and schema compatibility, signed approval and version.
- PolicyManifest: canonical effective procedural and security policy versions,
  digest, approved governance decision; never publish secrets or low-entropy
  secret hashes.
- TrustEpoch: predecessor, source/release/policy/root, activation boundary,
  governance decision, checkpoint and current status.
- GovernanceDecision: canonical Ukrainian document digest, authority/policy,
  quorum evidence, distinct signer references, scope, effective time, prior
  epoch and transition signature set. External legal signature evidence separate.
- DeploymentEvidence: release/manifest/observed digests, node/workload identity,
  independent issuer, nonce, validity, assurance profile, report commitment.
- ArtifactOriginProof: document digest, node ID, release/policy/system fingerprint,
  trust epoch, signing key, evidence reference, journal inclusion reference,
  signed envelope. Witnessed checkpoint may be delivered as detached proof later.
- WitnessedCheckpoint: node, epoch, range/head/root, prior checkpoint, signer
  and independent witness receipts, proof and publication times.
- TrustIncident: external alert, evidence, affected epoch/range, suspension,
  authorized recovery decision, public-safe status and dispute history.
- PollVersion: issue/territory, author public role, question and answers, rules
  digest, eligibility basis, open/close, prior version and moderation status.
- EligibleResponse: poll version, private scoped uniqueness key, option,
  receipt commitment; publish aggregates only and suppress privacy-risk cells.
- DiscoveryBatch: frozen candidate set hash, engagement definition and
  denominators, strata, seed commitment, algorithm version, chosen items,
  empty/overflow bands and duplicate-cluster rules.
- ExposureAggregate: view/exposure counts, eligible/responded counts,
  privacy policy version, window and denominator provenance.
- OfficeholderCredential: office and scope, authoritative verification source,
  term, expiry, revocation, verified public role separate from administration.

## Protected governance and recovery entities (FR-047–050)
- ProtectedThresholdPolicy: version, effective epoch, numerator/denominator
  (default 3/4), amendment floor 3/4, prior policy commitment, signed approval.
- BoardVoteSnapshot: proposal hash, frozen eligible mandate IDs and count,
  denominator rule, quorum, exclusion rationale, previous policy and freeze time.
- BoardVote: snapshot/proposal, unique eligible mandate, signed choice
  for/against/abstain, timestamp, revocation/validity; absence is derived.
- BoardTallyProof: snapshot/policy commitments, counts for/against/abstain/absent,
  exact fraction, required fraction, quorum result and decision signature.
- IntegrityCheckPolicy: mode/scope, schedule, pre-meeting gate, freshness,
  allowed evidence sources and previous version.
- IntegrityCheckRun: mode, trigger, times, observed digests/fingerprint,
  manifest signature status, checkpoint, nonce, per-component results,
  evidence commitment, independent receipt, next due, status.
- RecoveryCase: evidence commitment, independent authority, verified scope,
  affected mandates/epochs/actions, emergency suspension and revocation records,
  last trusted policy, replacement sortition proof, compensating rollback
  authorization, appeals and closure checkpoint.

## Critical community review entities (FR-051–052)
- CriticalParameterRegistry: version, protected parameter identifiers,
  classification rules, semantic dependency mapping, prior policy digest,
  governance and community approval reference.
- CriticalChangeProposal: immutable canonical diff, old/new manifest/policy
  digest, rationale, board signed tally, scope, predecessor epoch and state.
- CommunityReviewPolicy: eligible member definition, snapshot rule, trigger,
  ballot/outcome rules, quorum/thresholds, review period, appeal, privacy,
  concurrent-change and emergency constraints; previous policy reference.
- CommunityReviewCase: proposal hash, policy and frozen electorate commitment,
  lifecycle dates, neutral comparison, witness notification, result and dispute.
- EligibleMemberSnapshot: unique eligibility commitments, count and exclusions
  under prior policy; no public identity roster.
- ConfidentialBallot: case/question-specific eligibility proof, scoped
  uniqueness marker, encrypted or otherwise privacy-protected vote evidence;
  no public voter-choice mapping.
- ReviewOutcomeProof: aggregate counts/denominators, validity/quorum,
  independently verifiable tally, approved/rejected/inconclusive and
  confidence/recall disposition, independent receipt, appeal and activation/
  replacement/compensation references.

## Member-signature and cryptographic profile entities (FR-053–056)
- MembershipSignatureAgreement: organization/member reference, signed original
  and QES validation report commitment, key registration digest, exact terms,
  allowed internal uses, jurisdiction, acceptance evidence and timestamps.
- EnrollmentChallenge: node/organization, agreement and public-key digest,
  single-use random challenge, expiry and proof of possession.
- MemberPublicKey: member private-reference, device/credential ID, algorithm
  and canonical public key, scope, registered/expired/revoked time.
- InternalCredential: issuer, node/audience, member pseudonymous identifier,
  public key, agreement reference, scope, assurance, validity, status and
  key-registry proof; never private key.
- CredentialStatusEvent: activation/suspension/revocation/rotation/expiry,
  effective time, reason, evidence and witnessed checkpoint.
- SignedActionIntent: version/domain, node, action/target, canonical content
  digest, actor/credential, role/mandate, policy digest, nonce, expiry and
  signature; confidential ballot uses distinct privacy-safe envelope.
- CredentialRecoveryCase: verified claimant, old/new key commitments,
  proof, revocation, disputed interval, notification and resolution.
- CryptoProfile/KeyRegistry: algorithms/encodings, purpose, authorized issuer,
  trust anchor, validity, status, rotation and transition evidence.
