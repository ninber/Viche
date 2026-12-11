# Cryptographic coverage and complexity audit
2026-12-11 | Static baseline: main 5464220fe3484bf0e79fd3a27880411f745b4a4e;
planning branch 1a9d632ffd38672b2ff96d64942e99db1d68f0ab.
Scope: reviewed repository architecture, technical task, trust/signature/
software-origin/governance/community-review contracts, research, API routes,
journal, verifier, models, CI and tests. No running deployment, penetration
test, cryptographic implementation test, dependency scan or legal opinion.
Planning coverage is not security implementation. Critical = blocks trusted
issuance; high = blocks public pilot. All listed remediations remain open.

| Domain | Observed implementation / design gap | Priority | Remediation |
|---|---|---|---|
| Identity/enrollment | members.py assigns request.assurance_method to assurance_level; active member without QES validation or uniqueness proof | Critical | T102, T146 |
| Actor authorization | proposals.py uses supplied submitter/actor IDs; reviewed routes depend on DB not verified actor; policy not enforced | Critical | T103,T148 |
| Member key lifecycle | no member credential registry, proof of possession, action signature or revocation; existing internal attestation is server proof not member signature | Critical | T145–148 |
| Journal | journal.py hashes payload and previous hash but no signature/sequence in signed material; reads head without serialized append; JSON canonicalization not cross-runtime profile | Critical | T104,T145,T150 |
| Verifier | cli.py only compares previous_hash, trusts entry_hash; no recompute, signature, sequence, checkpoint or empty-log rejection | Critical | T105,T150 |
| Sortition | caller seed and member IDs allowed; time-derived seed; pool not independently proven | Critical | T118–119 |
| Mandates/resolutions | panels.py activates mandates and accepts published status without signed acceptance/tally/quorum | Critical | T120–124,T148 |
| External QES | compatibility contract only; Ukrainian algorithm/container and trust-time/status not proven, DSS not guaranteed complete | Critical | T146,T123 |
| Build/config origin | planned signed distribution/epoch/self-check; no actual independent activation/signature or signer enforcement | Critical | T108–112,T136–140 |
| Governance/recovery | 3/4 and critical review designed; independent emergency authority/denominator/community outcome not ratified or implemented | Critical | T135,T139,T141–144,T130 |
| Private ballots | proposed eligibility/tally separation; no reviewed implementation; member signature on plaintext choice threatens anonymity | Critical for binding votes | T149,T143 |
| Independent witnesses/time | checkpoint consistency, trusted freshness and retention planned, no operational independent proof | Critical | T111,T145,T150 |
| Key management/crypto profile | no complete key inventory, role separation, allowlists, rotation/compromise window, domain encoding or cross-language vectors | High | T145,T147,T150 |
| Confidentiality | data zones planned; DB journal payload includes raw data; encryption/TLS/key separation/backup/erasure need evidence | High | T102,T128,T151 |
| Federation | federation.py returns queued receipt without actual cryptographic verification; no replay/peer trust enforcement | High before federation | T132,T151 |
| CI/operations | ci.yaml Ruff, three basic API tests, frontend lint; no negative crypto/DB integration/independent proof tests; threat/disclosure placeholders | High | T100–101,T150–152,T128–131 |

## Minimum complete trust architecture
1. External legal QES (identity/agreement, mandatory legal acts) and
   separate internal member-controlled scoped credentials.
2. Authenticated session, action-specific signed intent and current role/
   mandate checks; confidential ballots use separate private eligibility/
   verifiable tally, not signed plaintext votes in public log.
3. Versioned canonical journal events, serialized append, actor and
   independent platform signatures, Merkle inclusion/consistency and
   external witnesses, verified timestamps/freshness.
4. Signed immutable distribution + authorized effective policy + node
   activation/epoch, software checks daily/pre-meeting/full triggers,
   independent signer verifying procedure; no mandatory hardware attestation.
5. Qualified board approval, critical community review and independent
   evidence-based compromise recovery; rollback as forward event.
6. Operational crypto profile, key inventory and rotation/recovery,
   encrypted storage/backup, TLS, secure secrets, independent verification
   and negative test suite.

## Key roles and isolation
External QES private key stays with member/provider. Internal device signing
key stays under member control. Authentication credential separate purpose
from action proof (same authenticator only if protocol purpose separation).
Credential issuer certifies binding, never signs as member. Mandate is
authorization record, not permanent personal key. Build provenance and
release approval keys distinct; organization activation/governance decision
proof distinct from node issuance signer and external legal signer.
Journal witnesses/monitor keys and ballot tally trustees are separate trust
domains; data encryption and backup keys never reused for signatures.
Key registry records role, algorithm, public key ID, issuer, activation,
expiry, revocation, rotation, emergency policy and historical evidence.
No single server-held master key or generic sign-anything endpoint.

## Complexity assessment and tradeoffs
Existing modular monolith is appropriate. Keep protocol/library boundaries,
isolate signer and identity vault/witness where needed, do not split every
module into microservices. Start with signed scoped credential registry,
established asymmetric algorithms/encoding, standard TLS and authenticated
encryption, simple independent signatures rather than bespoke threshold
crypto. Qualified board vote fraction is procedural, not cryptographic
threshold; distinct signatures are auditable. Research multi-layer signing
(R-ORIGIN-05), advanced privacy tally and optional public-chain anchoring
separately; no mandatory TPM, new national PKI or cryptocurrency.
Canonical JSON candidate RFC 8785 with strict input validation (duplicate
keys, Unicode, numbers, timestamps), or reviewed canonical CBOR/COSE;
test exact byte vectors across Python/TS/verifier. Profile algorithm IDs,
domain separation, signed fields, nonce, issuer/audience, validity,
revocation, trusted time and anti-downgrade. Use standard libraries and
approved jurisdiction adapters, no custom primitives. Encrypt PII and
backups using established AEAD/envelope encryption with separated keys,
TLS and secret isolation; public hashes of low-entropy personal data may
leak, use hiding commitments where needed. Key revocation is not evidence
of intent or blanket invalidation. External QES legally required remains
external; counsel/provider conformance gates required. Avoid overclaim:
signed bytes do not prove correctness/live execution; witnessed history
detectable only relative to independent anchors; stolen scoped keys still
harm inside scope, compromised endpoints and collusion remain risks.

## Readiness and tests
P1 synthetic keys/fixtures: enroll QES-bound member and reject invalid/
changed/replayed evidence; verify signed action scope, replay/expiry,
key rotation/revocation and historical proof; cross-runtime vectors,
altered journal records/concurrent append and witness split views;
malicious release/provenance and unauthorized policy change.
P2/P3: verified eligibility, beacon replay, mandate/tally, confidential
ballot privacy/uniqueness, independent resolution and external QES fixtures.
P5: recovery drill incl majority compromise and community recall, encrypted
restore, key theft and disputed interval, witness outage, independent
review, threat/privacy review, load and security tests. All via protected
GitHub Actions with synthetic secrets; no production keys in runners.
Record commit, run/log/artifact, result, residual risk and retest.
Release blocked until required legal, governance and independent trust
operators are approved. No claim of compliance or cryptographic audit
certification. References: member-signature contract, TechnicalTask.md
Security/Privacy, NIST 800-63B-4, RFC 9162 and existing R-ORIGIN tracks.
