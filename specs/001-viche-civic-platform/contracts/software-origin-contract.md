# Software origin and continuity contract (US8 / FR-035–041, FR-045)
Status: proposed design, not an implemented or ratified trust root.

## Identity and canonical commitments
Stable node identity is pinned from an independently distributed genesis trust
bundle. Use versioned canonical encoding (evaluate RFC 8785), domain-separated
SHA-256 commitments, algorithm/version identifiers. Example:
system_fingerprint = H("viche.system.v1" || canonical(node_id, trust_epoch,
release_manifest_digest, policy_manifest_digest, trust_root_id)).
Node identity remains stable through approved migrations; fingerprints change.
Do not include current journal head in stable system fingerprint: each signed
artifact separately binds its journal event and proof.

The release manifest binds authorized repository provider ID/URI and commit/tree,
approved builder/workflow identity, immutable component digests, SBOM and
dependency lock commitments, schema and migration versions. The policy manifest
binds actual effective non-secret rules, permissions, trust parameters and
approved config commitments. No self-reported commit SHA constitutes evidence.

## Authorize / activate release
Inputs: canonical release + policy manifest, verified build provenance and
signatures, governance authorization or pre-authorized release policy,
independent deployment evidence, prior trust epoch/checkpoint.
Output: signed activation record, new fingerprint, validity interval.
Require governance-signed threshold decision for repository/root/authority-policy
changes (old authority signs transition; new authority proves key possession;
old/new manifests and checkpoint linked); normal releases can follow an explicitly
authorized policy, never unilateral administrator approval. Reject expired,
revoked or mismatched evidence. Public authorization proofs must be accessible
independently of the node. Default protected board approval is 3/4; amendments require max(current,3/4).
Denominator/quorum and emergency authority require ratification; see
[governance-integrity-recovery.md](./governance-integrity-recovery.md).

## Issue official artifact
Input: document digest, verified civic decision/mandate/signature proof,
node/release/policy/epoch, fresh nonce-bound software integrity check evidence and independent corroboration,
event commitment, prior head. Independent signing boundary validates authorization,
current trust status and sequence; signer must not accept arbitrary application
claims about procedure (verify required signed decision/proofs). Append event
atomically, generate domain-separated signature over canonical envelope;
publish inclusion and independently witnessed checkpoint receipt separately
to avoid circular hashing. Pending inclusion/witness status is explicit; do not
present pending output as final. Detached proof is acceptable for existing
externally signed files, never modify their bytes. Include human-readable
fingerprint and proof locator/QR on newly generated documents where appropriate.
Do not sign output in compromised or unverified state. Separate keys for
build, governance, node issuance and independent witnesses.

## Verify / monitor
Public verifier receives artifact bytes + envelope + signed manifests +
independently pinned trust bundle + activation/transition chain + evidence
summary + checkpoint/inclusion/consistency proofs and witness receipts.
Return distinct dimensions: document cryptographic validity, external legal
signature status (when applicable), source authorization, software integrity-check evidence (not hardware or live-runtime proof),
policy conformance, civic authorization, journal inclusion/continuity,
revocation/freshness. Overall accepted only if required dimensions pass;
otherwise pending/unverified/rejected/disputed with reason. Offline verification
must report stale revocation/monitor information as historical, not current.
Independent monitor retains last accepted head, checks monotonic epoch and
consistency before acknowledging next head, detects equivocation via cross-witness
comparison and alerts outside compromised infrastructure. Witness policy must
define quorum, anti-equivocation assumptions, frequency and outage bounds.
A fork may copy public evidence but must use a different genesis identity and
keys; it cannot inherit trust merely by changing a repository string.

## Incident and recovery
On mismatch or stale evidence, stop trusted signing and authoritative publication,
keep safely labeled read-only data where possible, alert independent monitors.
Preserve last trusted checkpoint; isolate suspect keys; investigate, revoke and
recover using previously trusted governance rules. Recovery publishes explicit
gap/dispute/transition records, never overwrites old history. If quorum/root lost,
declare continuity unverifiable; new genesis is visibly distinct. Historic
legal signature validity remains separate. Independent witness retention detects
changes to witnessed history, not deletion of never-witnessed events; availability
and compromise of all independent roots remain residual risks.

## Required adversarial fixtures
Modified binary; modified policy; valid signature wrong repository/workflow;
tampered provenance; stale/replayed integrity-check evidence; unauthorized repository switch;
old release rollback; tampered payload and entry hash; reordered/deleted/forked
records; restored stale backup; compromised application requesting arbitrary
signature; witness outage; revoked key; authorized update/migration/rotation;
independent fork; external legal signature remains valid while Viche proof fails.
Test concurrency, restart, independent verifier and public proof privacy.

## Distribution and scheduled integrity policy
Official distribution is the compiled, signed immutable build; check original
release signature against independent trust roots, compare installed bytes
to manifest digests, verify policy and approved source identity. Locally
compiling code does not generate the official signature. A bit-for-bit identical
build can be verified with the original detached signature; origin alone does
not confer an official node identity or issuance key. Different bytes require
new authorized signature/activation. No mandatory TPM or hardware attestation.
Software-only checks cannot prove continuous execution integrity against root;
external validation of procedure, authorization and journal continuity remains
mandatory. Report check scope and residual assurance limits.
See [governance-integrity-recovery.md](./governance-integrity-recovery.md) for
threshold, schedules, compromise recovery and compensating rollback.

## Research candidate: layered signing
R-ORIGIN-05 explores decomposing the existing release/activation manifest into
independently signed core, integration and organization domains. This is not yet
a normative contract change. See [research proposal](../research/layered-signing-domains.md).
Existing source authorization, qualified governance, software integrity checks,
independent issuance and witness rules remain in force.

## Critical activation gate
For changes classified critical under the prior policy, qualified governance
decision alone is insufficient: validate independently witnessed valid
community review authorization for the exact proposal digest and predecessor
epoch before accepting activation. Reject missing, inconclusive, rejected
or superseded proof and attempted review-policy bypass. See
[critical-change-community-review.md](./critical-change-community-review.md).
