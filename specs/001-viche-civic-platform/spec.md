# Feature Specification: Viche Civic Platform Foundation

**Feature Branch**: `001-viche-civic-platform`

**Created**: 2026-07-11

**Status**: Draft - merged with `ninber/Viche` repository skeleton

**Input**: Existing project description files: `Architecture.md`, `TechnicalTask.md`,
`deep-research-report.md`, `The Viche Manifesto.md`, `Viche Public Memorandum.md`,
`Viche Mandate Protocol.md`, and Ukrainian/Russian companion documents.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Surface Civic Problems and Proposals (Priority: P1)

A civic participant can submit a public problem, idea, or proposal; see similar
items; understand whether their submission is treated as a duplicate,
alternative, supporting evidence, or separate issue; and follow the path from
signal to deliberation or official follow-up.

**Why this priority**: Viche depends on mass civic input, but mass input must
become organized issue intelligence rather than a noisy social feed.

**Independent Test**: A participant submits a proposal and can verify its public
status, relation to similar proposals, moderation state, and next possible civic
process step.

**Acceptance Scenarios**:

1. **Given** a participant has an account eligible for proposal submission,
   **When** they submit a proposal with topic, territory, evidence, and language,
   **Then** the system records it as a civic signal and assigns a public status.
2. **Given** similar proposals already exist, **When** a new proposal is
   submitted, **Then** the system presents candidate duplicate or alternative
   relations for review rather than silently merging content.
3. **Given** a proposal is moderated or rejected, **When** the participant views
   its status, **Then** they see a reason, appeal route, and any public-safe
   summary allowed by policy.

---

### User Story 2 - Verify Membership and Eligibility (Priority: P1)

A person can become a Viche member, choose an appropriate participation mode,
provide stronger identity proof when needed, and understand which civic actions
their assurance level permits.

**Why this priority**: Viche cannot run trustworthy sortition, mandates, or
formal correspondence without separating low-friction participation from
high-assurance civic actions.

**Independent Test**: A member can progress from basic account state to verified
membership and see a clear eligibility profile for proposals, panel service,
signing, and public identity disclosure.

**Acceptance Scenarios**:

1. **Given** a new person wants to participate, **When** they accept required
   notices and create a membership profile, **Then** the system records their
   consent, preferred language, and baseline participation state.
2. **Given** an action requires stronger assurance, **When** a member attempts
   that action, **Then** the system requires the appropriate identity or
   signature proof before proceeding.
3. **Given** a member uses pseudonymous participation where allowed, **When**
   their public activity is displayed, **Then** public viewers cannot infer their
   legal identity from the Viche public record alone.

---

### User Story 3 - Seat Rotating Deliberative Panels (Priority: P1)

Authorized operators can freeze an eligible pool, publish the selection policy,
run or record a verifiable sortition, invite selected members, handle refusals
or conflicts, seat reserve members, and publish a reproducible draw transcript.

**Why this priority**: Rotating panels are the institutional bridge between mass
participation and considered recommendations.

**Independent Test**: A completed draw can be replayed from its published policy,
pool hash, randomness record, and transcript without exposing private member
data.

**Acceptance Scenarios**:

1. **Given** an issue qualifies for deliberation, **When** an operator freezes
   the eligible pool and rules, **Then** the system records immutable hashes of
   the pool, policy, and selection parameters.
2. **Given** a draw is completed, **When** public observers inspect it, **Then**
   they can verify that the published transcript matches the committed inputs.
3. **Given** an invited member declines, times out, or discloses a conflict,
   **When** reserve seating is triggered, **Then** the replacement path is
   recorded and auditable.

---

### User Story 4 - Deliberate, Resolve, and Follow Up (Priority: P2)

Panel members, moderators, witnesses, experts, and secretariat operators can run
a structured deliberation, review evidence, preserve disagreement, adopt a
recommendation, sign or publish an official output, and track responses from
public bodies or institutions.

**Why this priority**: Viche creates public value only when recommendations
produce traceable follow-up, not just discussion.

**Independent Test**: A panel can move from agenda to evidence pack, discussion,
draft resolution, adopted output, outgoing correspondence, and public follow-up
dashboard without losing audit traceability.

**Acceptance Scenarios**:

1. **Given** a seated panel exists, **When** moderators publish an agenda and
   evidence pack, **Then** panel members can distinguish facts, testimony,
   expert opinion, assumptions, and unresolved claims.
2. **Given** a panel adopts a resolution, **When** it is published, **Then** the
   public sees the authoritative Ukrainian text, translation status, vote or
   consent record, dissent notes where applicable, and proof bundle.
3. **Given** an official request is sent, **When** a deadline passes or response
   arrives, **Then** the public dashboard reflects the current follow-up state.

---

### User Story 5 - Audit Public Trust Without Exposing Private People (Priority: P2)

Public observers, journalists, civil society partners, and independent monitors
can inspect Viche outputs, proof bundles, draw transcripts, correspondence
states, and transparency checkpoints while personal data remains protected.

**Why this priority**: The system must earn trust through public verifiability,
not through blind faith in operators.

**Independent Test**: An observer can verify that an authoritative event exists
in an append-only public audit sequence and that the public artifact hash matches
the published record.

**Acceptance Scenarios**:

1. **Given** a resolution is published, **When** an observer checks its proof,
   **Then** they can confirm that the artifact, signatures, timestamps, and audit
   entry correspond.
2. **Given** a transparency checkpoint is published, **When** a monitor compares
   it to prior checkpoints, **Then** deletion, replacement, or reordering of
   authoritative events would be detectable.

---

### User Story 6 - Govern Safety, Moderation, and Mandate Conduct (Priority: P3)

Operators can enforce mandate rules, conflicts of interest, anti-harassment
policy, evidence standards, moderation queues, incident response, and appeal
paths without turning Viche into a coercive or investigative platform.

**Why this priority**: Safety and legitimacy are cross-cutting requirements;
they must exist before growth, even if the first pilot uses a smaller operator
team.

**Independent Test**: A reported abuse or conflict case can be triaged,
reviewed, resolved, appealed where allowed, and logged without exposing
confidential personal data.

**Acceptance Scenarios**:

1. **Given** a mandate holder has a potential conflict, **When** they disclose
   it or it is reported, **Then** the system records review state, decision,
   recusal or removal outcome, and public-safe rationale.
2. **Given** a public submission contains personal persecution, unlawful
   investigation, doxxing, threats, or campaign promotion, **When** moderation
   reviews it, **Then** the system blocks or limits it according to Viche rules.

---

### User Story 7 - Validate External Signatures and Issue Internal Attestations (Priority: P2)

Secretariat operators and authorized signers can attach externally signed
documents to resolutions, mandates, correspondence, or evidence; validate those
signatures through a DSS-compatible signature layer; preserve the original
legal signature evidence; and create an internal Viche signature attestation
used for routing, audit, and follow-up inside the platform.

**Why this priority**: Viche must interoperate with legally meaningful external
signature systems such as eIDAS DSS and country-specific signature schemes
without hard-coding one jurisdiction into the civic core.

**Independent Test**: A reviewer can trace an externally signed PDF or CMS
document from upload through validation, trust-list/revocation checks,
jurisdiction policy evaluation, internal attestation creation, and public-safe
proof publication.

**Acceptance Scenarios**:

1. **Given** an externally signed document is attached to a resolution or
   correspondence item, **When** the compatibility layer validates it, **Then**
   the system records signature format, signer certificate summary, trust source,
   revocation status, validation time, policy module, and result.
2. **Given** a country-specific policy module is available, **When** a document
   uses that jurisdiction's signature rules, **Then** the system applies the
   module without changing the core Viche signature workflow.
3. **Given** an external signature validates under an accepted policy, **When**
   Viche creates an internal attestation, **Then** the attestation references the
   external evidence and document hash, not a rewritten or substituted legal
   signature.

### User Story 8 - Independently Verify Official Viche Origin (Priority: P0)
As a citizen, recipient or independent auditor, I can verify that an official
artifact comes from an authorized node, software release and policy epoch
without trusting the server that serves it.

**Independent Test**: use a separately obtained verifier and trust bundle;
validate a legitimate document and witnessed checkpoint, then reject a changed
binary/configuration, unsigned release, unauthorized repository transition,
replayed integrity-check evidence, and conflicting checkpoint. A lawful independent fork
is labeled as a different node, not condemned as invalid software.

**Acceptance Scenarios**:
1. Given an approved release and independently confirmed deployment, when a
   valid resolution is issued, then its envelope binds document digest,
   node, release, policy, epoch, key and journal inclusion reference.
2. Given a changed or unverifiable runtime, when a privileged action is
   attempted, then no authoritative signature/checkpoint is issued, reads
   can remain available and the independent monitor raises an alert.
3. Given a repository migration, when the prior governance threshold and
   new source provenance are verified and the transition is witnessed, then
   new documents show a new fingerprint linked to the old epoch; old proofs
   remain verifiable under historical policy.
4. Given an administrator rewrites local history or restores an old backup,
   then the external witness and verifier detect inconsistency with the last
   accepted head, and prevent an apparently continuous trusted history.
5. Given a key is compromised, then independently published revocation and
   recovery status distinguish affected proofs, historical evidence and
   new authorized epochs; original external legal signatures are unchanged.

6. Given a signed official compiled release, a daily or pre-meeting integrity
   check validates the original signature and deployed file hashes. A modified,
   unsigned or unverified build cannot issue authoritative artifacts; a
   byte-identical copy of the approved signed release may pass origin checks.
7. Given a protected board decision, the signed tally includes the frozen
   electorate, unique votes and applicable fraction (default 3/4). A proposed
   threshold change must pass max(current threshold, 3/4), including attempts
   to bypass by changing denominator, quorum or rule classification.
8. Given independently confirmed compromise of the board majority, suspend
   affected authority, revoke affected mandates (whole-board renewal when
   majority compromised), begin independently replayable replacement sortition,
   and review system changes for explicit compensating rollback. Preserve the
   journal, old proofs and incident records; an allegation alone is insufficient.

9. Given a qualified board decision affecting a critical protected parameter,
   the system initiates an internal organization-wide ratification/confidence
   review under pre-change rules. Valid review outcome authorizes or rejects
   the proposed change and can revoke board mandates; no valid approval
   means no activation. A no-confidence result initiates replacement
   sortition, not a finding of technical compromise or personal misconduct.
   All proofs remain independently verifiable.

### User Story 9 - Discover and Participate in Civic Polls (Priority: P1)
As a member, I can create or join a lawful territorial civic question, see
similar problems grouped without silently merging distinct alternatives, and
participate in a short diversified discovery feed rather than a popularity race.
**Independent Test**: create polls across different engagement bands, exercise
duplicate/alternative/appeal flows, and verify a replayable non-personalized
stratified sample with correct denominators and one eligible response per poll.
**Acceptance Scenarios**:
1. Eligible member can respond once per poll under disclosed versioned rules;
   closure produces counts, denominators and audit commitments.
2. The discovery feed selects at most one random poll per engagement band
   (initial research baseline: 20 bands over observed 0–50% range), discloses
   empty bands and overflow handling, and avoids duplicate issue clusters.
3. Public reports distinguish participation, exposure, support and coverage;
   no self-selected sample is labeled as the population's representative will.
4. Authorized elected officeholders may later submit official questions within
   their territorial scope, with disclosed role, no administrative privileges
   and no electioneering, private messaging or preferential feed placement.

### Edge Cases

- A person wants to participate publicly without revealing legal identity.
- A verified member tries to create multiple accounts or reuse identity proofs.
- A proposal is similar to another proposal but argues for an incompatible
  policy alternative.
- A panel invitee does not respond before the mandate confirmation deadline.
- A selected member discloses a conflict after being seated.
- A moderator or operator attempts to alter an authoritative record.
- An AI summary contradicts source evidence or suppresses disagreement.
- A public institution responds through a weak, manual, or non-digital channel.
- A published artifact requires correction after new evidence appears.
- A privacy deletion request affects personal records linked to audit hashes.
- A high-salience issue causes coordinated abuse, brigading, or harassment.
- Translation differs materially from the authoritative Ukrainian version.
- An externally signed document validates cryptographically but fails the
  required jurisdiction policy.
- A signature is syntactically valid but has an expired, revoked, unknown, or
  untrusted certificate chain.
- A Ukrainian signature profile needs custom validation rules not covered by
  generic eIDAS validation.
- An external legal signature must be preserved while Viche creates a separate
  internal attestation for workflow integrity.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The system MUST support public discovery of Viche issues,
  proposals, resolutions, official requests, responses, deadlines, and
  transparency artifacts.
- **FR-002**: The system MUST support member registration, consent tracking,
  language preferences, and participation mode selection.
- **FR-003**: The system MUST represent multiple assurance levels for civic
  actions, including baseline account state, verified membership, high-assurance
  panel actions, and formal signing actions.
- **FR-004**: The system MUST separate eligibility proof from public identity
  disclosure for workflows where pseudonymous participation is permitted.
- **FR-005**: The system MUST store authoritative Ukrainian originals for
  official recommendations, resolutions, and correspondence, with separately
  versioned translations and translation status.
- **FR-006**: The system MUST allow members to submit civic signals, problems,
  proposals, evidence, and jurisdiction or territory metadata.
- **FR-007**: The system MUST maintain a proposal graph with typed relationships
  including duplicate, near-duplicate, alternative, support, conflict,
  dependency, supersession, evidence-for, and evidence-against relations.
- **FR-008**: The system MUST require human-reviewable rationale before merging,
  splitting, suppressing, or reclassifying proposals.
- **FR-009**: The system MUST support qualification thresholds or operator
  decisions that move public signals into deliberative panel workflows.
- **FR-010**: The system MUST support eligible-pool snapshots for sortition,
  including policy, territory, stratification, weighting, exclusion, and cooldown
  rules.
- **FR-011**: The system MUST produce reproducible sortition records containing
  public-safe pool commitments, policy commitments, randomness commitments,
  selected seats, reserves, and replacement history.
- **FR-012**: The system MUST support panel lifecycle states from candidate pool
  freeze through invitation, acceptance, seating, briefing, deliberation,
  drafting, voting or consent, publication, follow-up, and archival.
- **FR-013**: The system MUST support mandate acceptance, refusal, timeout,
  conflict disclosure, recusal, removal, reserve replacement, and term-end
  rotation.
- **FR-014**: The system MUST enforce mandate conduct boundaries covering
  abuse of position, campaign use, personal persecution, unlawful investigation,
  corruption, manipulation, coercion, incitement, confidential information, and
  refusal to rotate out.
- **FR-015**: The system MUST support deliberation artifacts including agendas,
  evidence packs, witness rosters, expert inputs, transcripts or minutes,
  consensus summaries, disagreement maps, draft resolutions, adopted resolutions,
  and correction records.
- **FR-016**: The system MUST distinguish facts, official claims, expert
  opinions, testimony, assumptions, rumors, and emotional impressions in
  evidence and summary workflows.
- **FR-017**: The system MUST support official correspondence lifecycle states
  including draft, signed, sent, delivery confirmed, acknowledged, answered,
  published, closed, overdue, rejected, and needs escalation.
- **FR-018**: The system MUST publish public-safe follow-up dashboards for
  resolutions, requests, deadlines, responses, overdue states, and escalation
  status.
- **FR-019**: The system MUST create append-only audit records for authoritative
  actions including identity assurance changes, pool freezes, draws, mandate
  changes, resolutions, correspondence, publication, correction, and incident
  decisions.
- **FR-020**: The system MUST publish periodic transparency checkpoints that
  allow independent detection of deletion, replacement, or reordering of
  authoritative records.
- **FR-021**: The system MUST keep personal data, sealed moderation data,
  identity proofs, and public discourse data in separately governed data zones.
- **FR-022**: The system MUST support safety reporting, moderation decisions,
  appeals where allowed, confidential handling, and public-safe rationales.
- **FR-023**: The system MUST record provenance and human-review state for
  AI-assisted clustering, summarization, translation, moderation labels, and
  briefing drafts.
- **FR-024**: The system MUST prevent AI-generated artifacts from becoming the
  authoritative source for eligibility, sortition, mandate, tally, or official
  Viche position.
- **FR-025**: The system MUST expose the same authoritative civic workflows to
  web, mobile, messenger, public portal, operator console, and external-client
  surfaces without making any client a separate source of truth.
- **FR-026**: The system MUST include a signature compatibility layer for
  validating and describing externally signed documents attached to Viche
  resolutions, mandates, correspondence, evidence, and official artifacts.
- **FR-027**: The signature compatibility layer MUST support a DSS-compatible
  validation path for PAdES/PDF, CAdES/CMS, XAdES/XML where needed, ASiC where
  needed, trust-list validation, OCSP/CRL checks, timestamp evidence, and
  validation reports.
- **FR-028**: The signature compatibility layer MUST model PDF processing,
  CMS/CAdES processing, eIDAS/DSS validation, cryptographic primitives, HSM or
  token access, trust-list sources, and OCSP/CRL revocation as replaceable
  adapters rather than civic-core logic.
- **FR-029**: The system MUST support country or jurisdiction signature policy
  modules, including Ukraine-specific modules, that can add trust anchors,
  certificate profiles, revocation sources, document profiles, validation
  policies, and report normalization rules.
- **FR-030**: The system MUST preserve original externally signed documents and
  validation evidence before creating any internal Viche attestation.
- **FR-031**: The system MUST allow an externally signed and validated document
  to serve as the source contract/evidence for creating an internal Viche
  signature attestation used inside platform workflows.
- **FR-032**: Internal Viche signature attestations MUST reference original
  document hashes, external validation reports, policy module versions, signer
  certificate summaries, timestamps, and audit event references.
- **FR-033**: Internal Viche signature attestations MUST NOT claim to replace,
  upgrade, downgrade, or legally reinterpret the original external signature.
- **FR-034**: The system MUST allow public-safe verification of signature
  validation status and internal attestation status without exposing private key
  material, raw identity-provider payloads, or sealed personal data.

- **FR-035**: Bind authoritative artifact and journal commitments to stable node
  identity, verified release digest, policy digest, trust epoch and signing key.
- **FR-036**: Verify original signed compiled distribution, source/release
  provenance, deployed component digests and effective configuration using
  software checks and independent corroboration; hardware attestation is not
  required. Distinguish build integrity from assurance about live execution.
- **FR-037**: Reject authoritative issuance for unauthorized, stale, revoked or
  unverifiable runtime/release/policy; expose explicit trust status and alert
  outside the affected node. Never rely on a self-reported Git SHA alone.
- **FR-038**: Require signed, threshold-authorized governance records for source
  repository, trust-root or authority-policy changes, including predecessor,
  successor, effective epoch, key changes and public checkpoint references.
- **FR-039**: Keep signing authority outside application/admin control;
  publish trust roots, rotation/revocation and recovery records; support
  independent verification and authorized historical validation.
- **FR-040**: Publish independently retained signed checkpoints and consistency
  proofs; detect rollback, fork, deletion, reordering and equivocation relative
  to witnessed history; prevent silently accepting a conflicting continuation.
- **FR-041**: Independent forks MUST use their own node trust identity unless
  an authorized migration preserves continuity; verifier distinguishes
  signature validity, legal signature status, software origin, procedure and
  journal proof, with explicit assurance limits.
- **FR-042**: Provide territorial, versioned non-electoral civic polls, eligible
  responses, close/revise rules, denominator and aggregate result provenance,
  no duplicate eligible responses, privacy and appeal protections.
- **FR-043**: Provide auditable stratified random poll discovery and human-reviewed
  duplicate/alternative grouping; report coverage, empty strata and uncertainty;
  distinguish member responses from population-level inference.
- **FR-044**: Provide optional territorially constrained verified officeholder
  questions and limited public structured responses without privileged access;
  delivery is deferred until local pilot exit.
- **FR-045**: Define governance authority and separation of duties for rule
  changes, moderation appeals, release approval, funding/conflicts, independent
  audit, suspension and recovery; technical administrators cannot grant
  themselves governance authority.
- **FR-046**: An official pilot MUST complete an end-to-end local civic case
  from signal/poll to documented response, outcome and independently verified
  proof; release gates and evidence must be published.

- **FR-047**: Protected board decisions use a policy-configurable approval
  fraction, default 3/4; threshold amendments require max(current, 3/4) under
  prior policy. Record frozen eligibility, distinct signed votes, denominator,
  quorum, for/against/abstain/absent counts, policy digest and tally proof.
  Reject simple-majority or procedural bypass. Denominator/quorum proposals
  require formal ratification; conservative test default is all eligible board.
- **FR-048**: Distribute signed compiled immutable builds, verify signatures
  against independent authorized original manifests/keys and compare installed
  bytes, not a self-reported SHA; unsigned locally built artifacts are untrusted
  unless separately authorized. Identical official artifact bytes may reuse
  the original valid signature; no new signature is produced by compilation.
- **FR-049**: Implement superficial and full integrity-check modes, at least
  daily and before scheduled board meetings, on startup/update and as policy
  requires. Log signed check evidence and failures; prevent authoritative
  decisions on missing/stale/failed required checks. Exact schedules, coverage
  and freshness budgets determined through measured research.
- **FR-050**: On independently verified majority compromise, use the
  pre-authorized emergency procedure to revoke affected board mandates,
  suspend compromised authority, initiate replacement sortition and review
  affected system changes for compensating rollback. Never delete or rewrite
  journal history; publish reason, scope, evidence, appeal and recovery proof.
  Unverified allegations are not sufficient; if independent authorization is
  unavailable, suspend rather than fabricate continuity.

- **FR-051**: Define versioned critical-parameter classification and
  automatically initiate an organization-wide internal member review after
  qualified board approval of a classified critical change. Freeze exact
  proposal, pre-change rules, eligibility and applicable thresholds; prevent
  suppression, reclassification, splitting or bypass by the affected board.
  Critical classification/review policy is itself critically protected.
- **FR-052**: A valid community review result can authorize or reject the
  exact critical change and revoke board mandates as defined by ratified
  procedure. Provide neutral change comparison, arguments, eligibility,
  privacy-preserving unique votes, independently replayable tally/proof,
  appeal and replacement sortition. Pending or inconclusive result never
  activates the proposal. Use compensating rollback when needed; preserve
  witnessed journal and original legal signatures. Distinguish internal
  no-confidence from evidence-confirmed compromise. Ballot structure,
  quorum, thresholds, duration and emergency exceptions remain proposals
  until ratified.

- **FR-053**: Activate verified membership only after validating the
  original QES-signed membership application and internal electronic
  signature agreement (approved jurisdiction equivalent permitted),
  organization acceptance, unique eligible identity and binding to a
  member-controlled internal public key with proof of possession.
  Low-risk anonymous/account modes do not confer membership authority.
- **FR-054**: Provide scoped internal member credential issuance, expiry,
  per-device binding, rotation, immediate suspension/revocation, lost-device
  recovery and evidence-based dispute handling. Never collect QES private
  keys or permit unilateral admin re-binding; new/recovered keys require
  fresh QES binding or separately approved equivalent evidence at the
  same assurance. Preserve historical validity and disputed intervals.
- **FR-055**: Verify canonical action intent, domain/node/purpose, credential,
  nonce/action ID, validity, current role/mandate, policy and exact target
  content at execution time; reject replay and cross-domain misuse.
  Authenticate separately from action approval. Confidential ballots
  use private scoped eligibility and verifiable tally, not publicly linkable
  member signatures. External legal signatures and platform attestations
  remain distinct; use QES as legally/policy required.
- **FR-056**: Maintain versioned cryptographic inventory and security
  profiles (algorithm allowlists, encoding, key roles and lifecycles,
  trust anchors, revocation/freshness, encryption, secure transport,
  independent proofs, incident and migration procedures). Require independent
  negative tests and threat-model coverage before official pilot.

### Key Entities *(include if feature involves data)*

- **Member**: A participant profile with consent state, language preferences,
  assurance levels, participation modes, and public/private identity separation.
- **Identity Assertion**: A proof event that supports a member's assurance level
  without necessarily exposing legal identity publicly.
- **Eligibility Snapshot**: A committed eligible pool, policy, territory,
  stratification, weighting, exclusion, and cooldown state used for sortition.
- **Sortition Draw**: A reproducible selection event with randomness inputs,
  selected seats, reserves, transcript, and proof bundle.
- **Panel**: A deliberative body with topic, level, scope, lifecycle state,
  mandate dates, composition metadata, agenda, and outputs.
- **Mandate**: A temporary responsibility granted to a member with role,
  disclosure mode, conflict state, term, accountability state, and exit rule.
- **Issue**: A civic problem space that groups signals, proposals, evidence,
  deliberation, and follow-up.
- **Proposal**: A civic recommendation or idea linked to issues, alternatives,
  evidence, moderation state, and deliberation eligibility.
- **Proposal Relation**: A typed edge that explains duplicate, alternative,
  support, conflict, dependency, supersession, or evidence relationships.
- **Evidence Artifact**: A document, testimony, dataset, media item, transcript,
  expert input, or source reference with provenance and review state.
- **Deliberation Session**: A hearing, meeting, briefing, or drafting session
  with agenda, attendance, records, summaries, and disagreement map.
- **Resolution**: An adopted panel output with authoritative Ukrainian text,
  translations, voting or consent record, dissent notes, signatures, and proof.
- **Official Correspondence**: A request, letter, answer, deadline, delivery
  proof, response, escalation, and publication trail.
- **Audit Event**: An append-only authoritative event with payload commitment,
  sequence, timestamp, signer or authority, and verification relationship.
- **Transparency Checkpoint**: A public verification point that summarizes and
  anchors authoritative event history.
- **Incident**: A safety, privacy, conduct, moderation, or operational issue
  with confidential facts, review state, decision, appeal, and public-safe
  rationale.
- **Signed Document**: An original external document with attached or detached
  signature data, document hash, format, source workflow, and preservation state.
- **Signature Validation Report**: A normalized report describing signature
  format, validation result, signer certificate summary, trust source,
  revocation status, timestamp evidence, policy module, warnings, and errors.
- **Signature Policy Module**: A country or jurisdiction adapter that defines
  accepted formats, trust anchors, certificate rules, revocation sources,
  validation policy, and normalization behavior.
- **Internal Signature Attestation**: A Viche-created internal proof that links
  an external validation result to an internal workflow action, audit event, and
  document commitment without replacing the external legal signature.

Additional entities: Node Identity, Authorized Source, Release Manifest,
Build Provenance, Deployment Evidence, Policy Manifest, Trust Epoch,
Governance Decision, Signing Authority, Witnessed Checkpoint, Trust Incident,
Artifact Origin Proof, Poll Version, Eligible Response, Discovery Batch,
Exposure Aggregate, Officeholder Credential, Governance Vote Snapshot,
Protected Threshold Policy, Integrity Check Policy/Run, Recovery Case,
Critical Change Proposal, Community Review Policy, Community Review Case,
Eligible Member Snapshot, Confidential Ballot and Review Outcome Proof.
See [data-model.md](./data-model.md).

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: At least 90% of first-time participants can submit a civic signal
  or proposal and understand its status in under 10 minutes during pilot testing.
- **SC-002**: 100% of panel draws in a pilot can be independently replayed from
  published public-safe artifacts without exposing private identities.
- **SC-003**: 100% of adopted resolutions include authoritative Ukrainian text,
  translation status, decision record, public-safe proof bundle, and follow-up
  state.
- **SC-004**: At least 95% of official correspondence items display a current
  lifecycle state, deadline state, and public-safe evidence of latest action.
- **SC-005**: 0 known cases where a public audit artifact requires publishing
  personal identity data of ordinary participants to verify procedure integrity.
- **SC-006**: At least 90% of moderated proposal relation decisions include a
  reviewable rationale and appeal/split path where applicable.
- **SC-007**: 100% of AI-assisted public summaries identify source scope,
  generation provenance, human-review state, and whether disagreement exists.
- **SC-008**: 100% of mandate holders have recorded acceptance, conflict
  declaration status, term boundaries, conduct acknowledgement, and exit state.
- **SC-009**: Independent reviewers can trace every published resolution from
  public signal or agenda source to panel, evidence, deliberation, decision, and
  follow-up status.
- **SC-010**: 100% of externally signed documents accepted for authoritative
  workflow use have preserved originals, validation reports, policy module
  versions, and audit references.
- **SC-011**: 100% of internal Viche signature attestations reference an
  external validation report and original document hash.
- **SC-012**: A new country signature policy module can be specified without
  changing core Viche entity lifecycles or public audit contracts.
- **SC-013**: Public observers can distinguish original external signature
  status from internal Viche attestation status in every published proof bundle
  that contains signature material.

- **SC-014**: 100% of official pilot artifacts/checkpoints verify against an
  independently distributed trust root, release/policy evidence and inclusion proof.
- **SC-015**: All defined negative trust fixtures (modified code/config, wrong
  source/build identity, expired evidence, rollback, split history, revoked
  key, unapproved migration) are rejected or visibly marked untrusted;
  no accepted authoritative output on failure.
- **SC-016**: Authorized source migration, upgrade, key rotation and disaster
  recovery preserve independently verifiable predecessor continuity.
- **SC-017**: Poll duplicate response, unauthorized territorial access and
  post-close mutation tests are rejected; discovery can be replayed from
  committed inputs and results expose the actual denominator.
- **SC-018**: All P0–P5 readiness gates in the implementation plan pass with
  linked GitHub Actions evidence before public pilot admission.

- **SC-019**: All boundary tests for 3/4, higher thresholds, duplicate votes,
  abstentions/absence, denominator/quorum mutation and threshold amendment
  bypass pass; signed tally replay yields the same decision.
- **SC-020**: Daily and pre-meeting checks are enforced; signed distribution
  substitution, invalid/revoked signatures, missed checks and altered policy
  cause a visible failed/unverified state and no accepted authoritative issuance.
- **SC-021**: A simulated verified majority-compromise incident leads to
  revocation, independent replacement draw and authorized compensating rollback
  without losing any previously witnessed history; false allegations cannot
  trigger automatic dismissal.

- **SC-022**: Every classified critical proposal triggers exactly one
  independently discoverable review under previous policy; attempts to
  suppress it, mutate proposal/electorate or activate pending, rejected,
  invalid or inconclusive decisions fail. A change to its own review
  rules follows existing critical review.
- **SC-023**: Synthetic valid ratification/rejection/no-confidence outcomes
  independently verify; authorized activation binds new epoch, rejection
  preserves old rules, recall triggers replacement sortition, and any
  compensating rollback preserves all witnessed history. Duplicate votes,
  invalid electorate, ballot disclosure, manipulated tally and unapproved
  early closure fail.

- **SC-024**: Enrollment tests reject invalid/revoked or indeterminate QES,
  identity duplication, changed agreement/public key, missing possession,
  wrong organization, replay and unaccepted agreement; legitimate member
  receives only a scoped internal credential, no external private key.
- **SC-025**: Action/recovery tests reject stolen-session-only approval,
  wrong domain/purpose/role/mandate, altered content, replay, expired/revoked
  key, unauthorized rebind and cross-node reuse; legitimate recovery
  preserves historical evidence and marks disputed interval. Confidential
  ballot proof never exposes voter-choice link.
- **SC-026**: Security readiness evidence covers the threat/control matrix,
  cross-implementation canonicalization, key compromise and rotation,
  encrypted backup/restore, privacy, proof verification and negative
  supply-chain/federation cases. No unresolved critical/high pilot blockers.

## Assumptions

- Viche is an NGO-operated civic platform rooted in Ukraine and designed for
  international readiness.
- Viche outputs are advisory civic recommendations and correspondence, not
  binding state elections or state authority actions.
- Ukrainian is the authoritative language for official records; other languages
  are accessibility and internationalization layers.
- The first scope is a local or regional pilot that can later scale to a
  national civic network.
- Existing national or trusted identity/signature providers are preferred over a
  custom Viche-issued identity credential.
- Public verification must be possible without publishing personal data.
- Messenger and mobile surfaces are edge clients, not authoritative state
  holders.
- AI assistance is allowed only where human review, provenance, and reversibility
  remain available.
- Source-code implementation is intentionally out of scope for this scaffold.
- DSS-compatible validation is the preferred open-source baseline for eIDAS and
  AdES interoperability, while country-specific signature rules are added as
  modules or plugins.
- Viche internal signature attestations are workflow integrity records, not a
  legal replacement for external qualified signatures or seals.
- The GitHub repository already contains a first implementation skeleton:
  `services/api`, `apps/web`, `packages/schemas`, `packages/policy`,
  `packages/verifier`, `infra`, and operational/security docs.
- Future implementation tasks should extend the existing monorepo layout rather
  than creating a parallel application structure.

Membership credential entities: MembershipSignatureAgreement, EnrollmentChallenge,
MemberPublicKey, InternalCredential, CredentialStatusEvent, SignedActionIntent,
CredentialRecoveryCase, CryptoProfile and KeyRegistry. See [data-model.md](./data-model.md)
and [member-signature-contract.md](./contracts/member-signature-contract.md).
FR-053–055 refine progressive assurance; they do not convert anonymous observers
or BankID-only accounts into QES-bound verified members.
