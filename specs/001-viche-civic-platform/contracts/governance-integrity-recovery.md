# Protected governance, software integrity checks and recovery
Status: owner-directed product requirements plus explicitly proposed technical
defaults; not a formal board resolution. FR-047–050 / SC-019–021.

## Qualified approval
Use exact rational arithmetic, no float rounding: for threshold p/q, approve
iff q*yes >= p*eligible_denominator and other quorum/rules are met.
Default p/q=3/4; protected threshold amendment requires both the old threshold
and 3/4, i.e. max(current,3/4). Guard applies to equivalent procedural changes
to quorum, denominator, electorate, authority, classification or amendment
rule; never use proposed new rules for own approval. Scope includes repository,
trust roots, signing authority, foundational policy and approved system changes.
Ordinary operational decisions follow separately ratified rules.
Conservative proposed denominator: all eligible board mandates frozen before
voting, not merely votes cast; disclose yes/no/abstain/absent and eligibility
exclusions; no votes from expired/revoked mandates, duplicates or retroactive
snapshot edits. Quorum, recusal treatment and denominator must be formally
ratified. Every decision includes signed canonical proposal, policy digest,
snapshot, tally and unique verified signed votes plus witness proof. Key custody
threshold is separate from board vote fraction.

## Signed compiled distribution
Approved release pipeline signs immutable manifest and built artifacts after
authorization. Verify public key and provenance against independently obtained
trust bundle and approved source, compare actual installed content including
executable code, dependencies and effective policies. Official signed files may
be redistributed and identical bytes verify with original signature. Compilation
does not create original private-key signature. A different self-built binary
must be rejected for official issuance until approved and signed; legitimate
independent fork uses its own node identity/keys. Never treat source SHA or
release signature as proof of running memory state. No mandatory server hardware
attestation; software-only model cannot detect every malicious root/kernel/
memory modification. Independent signer checks actual civic proofs, not just
claims from app; external witness retains head. Scope and residual risk public.

## Integrity check modes and scheduling
Superficial: original release manifest/signature, critical files/config/policy,
trust epoch, keys/mandates, latest signed checkpoint and external consistency/
freshness. Full: all manifest components, dependency/migration/schema and
effective policy, authorization history, keys/revocation, full retained journal
integrity and independent checkpoints/consistency; incremental proof approach
may only replace full scan if equivalence is demonstrated. Both record scope
and independent check receipt; no assurance for unexamined state.
Required minimum: daily and before scheduled board meeting (even if daily
passed). Proposed additional triggers startup, update/configuration change,
incident and auditor request; full after update/config change or as approved
schedule demands. Benchmark full cadence/freshness; do not hardcode unmeasured
intervals. On a missed pre-meeting check or intervening change, do not authorize
board decisions or official issuance until required check passes. Recheck
freshness at decision/sign time. Alert independent monitor; preserve signed
check evidence and failure reason. Recovery path separately authorized.
 
## Majority compromise
A report opens investigation and can trigger scoped precautionary suspension
under previously ratified rules; does not automatically revoke mandates.
Confirmed majority compromise requires evidence reviewed and authorized by
an independent emergency authority established before compromise, not by
accused majority alone or by developer/sysadmin. Define confirmation standard,
denominator, quorum, appeal, conflict rules and succession before public launch.
Once confirmed: suspend compromised authority, revoke compromised board
mandates and initiate whole-board renewal via verifiable sortition under last
trusted eligibility/rules, with independent randomness and proof. Quarantine
suspect keys/changes; replacement board or previously authorized recovery body
reviews and decides compensating rollback of system-affecting changes where
needed. Restore approved artifacts/config and verify before signing; publish
new epoch linked to latest witnessed checkpoint. Rollback never truncates
journal, deletes historical votes, invalidates unaffected civic outputs or
alters original legal signatures. Mark disputed scope, preserve forensic
evidence, record review/appeal, replacement and recovery in journal and
external witnesses. If independent authority/quorum unavailable, suspend
official operations and explicitly declare inability to establish continuity;
never let app unilaterally dismiss a board or create trusted replacement.

## Internal community ratification and confidence
Critical protected changes require review according to the pre-ratified
classification/review policy after qualified board approval. The board
cannot disable review of its own proposal; the prior review rules govern.
No-confidence recall is a separate lawful internal accountability path,
not confirmation of compromise. Pending/inconclusive reviews cannot
activate new critical rules; confirmed compromise can independently trigger
suspension/recovery under existing authority. See
[critical-change-community-review.md](./critical-change-community-review.md)
for trigger, proposed outcomes and implementation constraints.
