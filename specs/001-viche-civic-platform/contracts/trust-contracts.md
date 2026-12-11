# Trust Contracts: Viche Civic Platform Foundation

**Purpose**: Define which actions must create public or confidential proof
artifacts and what those artifacts must guarantee.

## Proof-Producing Actions

The following actions must create authoritative audit records:

- membership assurance change
- consent version acceptance
- eligibility snapshot freeze
- sortition draw execution
- mandate invitation, acceptance, refusal, timeout, recusal, removal, completion
- conflict disclosure decision
- agenda or evidence pack publication
- resolution adoption, signing, publication, correction
- external signature validation, policy-module evaluation, and internal
  signature attestation creation or status change
- official correspondence signing, sending, delivery confirmation, response,
  overdue transition, escalation, closure
- safety, privacy, or conduct decision where it affects authoritative state
- transparency checkpoint publication

## Audit Event Contract

Each authoritative audit event must include:

- event type
- sequence or ordering reference
- previous event commitment
- payload commitment
- timestamp
- responsible authority or signing reference
- privacy classification
- public visibility classification
- verification relationship to any proof bundle or checkpoint

Audit payloads should contain commitments and public-safe metadata rather than
raw personal data.

## Sortition Proof Contract

A public-safe draw proof must include:

- eligible-pool commitment
- policy commitment
- stratification and weighting commitment
- exclusion and cooldown commitment
- randomness commitment or source summary
- selected seats and reserve transcript in public-safe form
- replacement history if replacements occurred
- operator authority reference
- audit event reference
- transparency checkpoint reference when published

Verification must allow replay or consistency checking without revealing the raw
eligible pool.

## Resolution Proof Contract

A published resolution proof must include:

- artifact commitment for authoritative Ukrainian text
- translation artifact commitments and status labels where present
- panel reference
- adoption method and decision record commitment
- dissent or minority-note commitment where applicable
- signature or authority reference
- publication timestamp
- correction history if any
- audit event and checkpoint references

## Signature Validation Proof Contract

A signature validation proof must include:

- original signed document commitment
- detected or declared signature format
- validation report commitment
- validation policy module ID and version
- signer certificate public-safe summary
- trust-list, trust anchor, OCSP/CRL, and timestamp status summaries where used
- validation result and warning/error summary
- audit event reference

The proof must distinguish an external legal signature validation result from an
internal Viche attestation status.

## Internal Signature Attestation Contract

An internal Viche signature attestation must include:

- source external validation report reference
- original document commitment
- Viche workflow action reference
- attestation creator or authority summary
- audit event reference
- transparency checkpoint reference when published
- status: active, superseded, disputed, revoked, or archived

The attestation must not replace, upgrade, downgrade, or reinterpret the original
external signature.

## Correspondence Proof Contract

An official correspondence proof must include:

- outgoing artifact commitment
- signing or authority reference
- recipient institution reference
- delivery channel and delivery proof strength
- deadline
- response commitment where present
- overdue or escalation state where applicable
- public dashboard state
- audit event reference

## Transparency Checkpoint Contract

A checkpoint must include:

- covered event sequence or range
- root commitment
- creation time
- signer or authority
- publication location summary
- monitor status where known

Checkpoints must make deletion, replacement, or reordering of authoritative
events detectable to an independent monitor.

## Privacy Contract

Public proof artifacts must not expose:

- raw identity-provider payloads
- legal identity of ordinary participants unless explicitly authorized
- sealed moderation facts
- private conflict details beyond public-safe rationale
- personal data embedded in evidence without lawful basis
- raw signature-provider identity payloads or private key material

Where personal data must be removed or tombstoned, public commitments may remain
only if they do not reveal the personal data itself.

## Software origin extension
Authoritative audit events, resolutions, outgoing correspondence and checkpoints
MUST reference an ArtifactOriginProof or a signing envelope containing node,
release, policy, epoch, evidence and key commitments. Independent witnesses
validate consistency against their last accepted head. The verifier MUST
separate external legal signatures from platform acceptance and report
unverified or revoked state. See [software-origin-contract.md](./software-origin-contract.md).

## Board decision, integrity check and recovery proof extension
Proof-producing actions include protected board tally, threshold amendment,
release/build verification, daily/pre-meeting integrity checks, failed checks,
emergency suspension, revocation, replacement draw, compensating rollback and
recovery closure. Each proof references prior policy, authority and checkpoint.
Use [governance-integrity-recovery.md](./governance-integrity-recovery.md).
Check proofs attest observed software evidence, not uninterrupted runtime
integrity. Never accept board action based on expired or failed required check.

## Community review proof extension
Audit qualified critical proposal and old/new digest, review trigger,
snapshot and policy commitment, aggregate verifiable outcome, appeal,
mandate recall/replacement and activation or compensating rollback. Public
proof must not expose voter identity/choice links; independent verifier
checks exact prior policy and proposal before activation. See
[critical-change-community-review.md](./critical-change-community-review.md).

## Member credential and action proof extension
Proof-producing events include enrollment agreement acceptance, public-key
binding, credential activation/suspension/revocation/rotation/recovery,
attributable signed intent and dispute outcome. Verify current membership,
credential and mandate independently; store original QES/identity evidence
in private vault; public proof only minimal commitments. Confidential ballots
must never publish a voter-linked signed plaintext choice. See
[member-signature-contract.md](./member-signature-contract.md).
