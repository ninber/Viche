# Research proposal R-ORIGIN-05: Layered signing domains
Date: 2026-12-11. Status: research candidate proposed by project owner;
not ratified architecture or an implemented security guarantee.
Related: FR-035–041, FR-047–050, T106–112, T135–140, R-ORIGIN-01/02.
Do not replace approved signed-distribution, independent verification,
daily/pre-meeting checks, 3/4 governance or continuity requirements.

## Rationale
Borrow the separation of manufacturer, integrator and customer signing domains
from payment-terminal ecosystems, not a mandatory banking certification model.
Use role-scoped signatures rather than a single developer key for everything.
The candidate should preserve AGPL forkability, local autonomy and verifiable
provenance while preventing any one role from impersonating another.

## Candidate three domains
L0 Core producer: signed compiled trust kernel and verifier protocol,
canonical formats, journal/consistency verification, policy enforcement
primitives, extension interfaces and dependency commitments. Key authorizes
core artifacts, not civic decisions, local policy or forced activation.
L1 Integrator: signed application/module manifests, UI, jurisdiction adapters
and explicit permissions, dependency versions, exact approved L0 digests,
compatibility and test evidence. Key cannot sign or replace L0, trust roots,
board rules, tally evidence or organization identity. Official distribution
may include reference integration; no separate commercial integrator required.
L2 Organization/customer: signed activation manifest pinning exact L0/L1
digests, effective policy/configuration, stable node identity, prior epoch and
governance decision. Protected changes require the preexisting qualified
approval rule (default 3/4; amendment max(current,3/4)). Ordinary allowed
configuration follows delegated scope. Sysadmin deploys only; no automatic
authority from machine access. Integrator replacement or source migration
must be visible, authorized and independently verifiable.

These are parallel scoped authorities with linked commitments, not a
universal CA chain where an upstream signer can impersonate all downstream
roles. A complete allowed deployment needs each required role's valid proof.
Even if one organization initially performs several roles, distinct keys,
policies and approval boundaries remain; disclose reduced organizational
independence. CI build provenance is distinct from release approval.
An independent reviewer must be able to verify any role without trusting
the application presenting the result.

## Signed manifests and fingerprint candidate
CoreManifest = source provider/repo identity, commit/tree, signed compiled
artifact digests, core protocol/interface version, dependency locks,
authorized core signer, release sequence and validity.
ApplicationManifest = integrator ID, artifact/module digests, exact core
manifest digest (or explicitly approved compatibility set with resolved exact
digest), permissions, interface and policy compatibility, signer and validity.
ActivationManifest = node ID, exact core/application manifest digests,
effective policy digest, trust epoch, approved authority set, governance
authorization, previous activation/checkpoint, freshness rules.
Candidate fingerprint = domain-separated digest of versioned canonical
(node ID, epoch, core manifest digest, application manifest digest,
activation manifest digest, trust-root/policy commitments). No circular
signature or self-referential fields; hash unsigned canonical payload,
verify detached signatures with domain/purpose and role-bound keys.
Fingerprint changes for any protected component/configuration/authority
change, not for ordinary civic data or signature encoding variations.
Public proof reports each role identity/digest/status and overall acceptance,
not only one opaque hash. Artifact origin envelope binds these manifests
directly or through fingerprint and journal proof. External legal signatures,
node issuance signatures and independent witness signatures remain separate
functions, not extra software hierarchy levels or interchangeable keys.

## Update and compromise cases
- Core update: new L0 signature + compatible L1 approval/manifest and L2
  activation under authorized release policy; no forced upstream update.
- Integrator update: keep L0, new L1 signature, L2 approval according to scope.
- Local protected policy change: L0/L1 unchanged, new L2 signed activation,
  qualified decision proof. Noncritical operational settings must not grant
  permissions or silently change fingerprint-relevant state.
- Installer/admin cannot sign another role, invent approval or change trusted
  key registry. Copied public signatures cannot legitimize different bytes.
- Revocation of a signer: suspend affected issuance and new activation as
  policy requires; preserve historic proof, independently authorized rotation
  and successor record. A compromised core key cannot silently appoint a
  customer or rewrite independently witnessed history. A valid signature
  proves origin/approval, not correctness; compromised signer may sign bad
  code, so independent authorization/review still required.
- Independent fork: different core/integration or node trust identity;
  may use original signed artifacts without permission to impersonate original
  node. An authorized source/signer migration can preserve node continuity via
  prior governance, independent trust transition and witnessed checkpoint.
  Do not hardwire one developer as permanent vendor lock-in or remote kill
  switch. Emergency succession must already be defined and independently
  authorized, not invented by suspect host.
- Majority-board compromise: existing recovery protocol applies; last trusted
  core/application/activation and policy manifests identify candidate rollback.
  Rollback is a new activation/epoch linked to journal, never erase history.

## Security boundary and research questions
Software-only checks remain limited against fully privileged host/root
and runtime memory tampering. Signed immutable files, restricted extension
interfaces, process isolation, independent signer verification of civic
proofs and independent journal witnesses are complementary, not proof of
arbitrary live runtime integrity. No mandatory hardware attestation.
Study whether L0 can enforce L1 capability boundaries without excessive
complexity in current FastAPI/Next.js modular monolith; separate process or
service only when a real boundary requires it. Avoid splitting everything into
microservices or treating programming language as a security boundary.
Inventory which components and configuration genuinely belong in each role;
test policy downgrade, compatible upgrades and version skew.
Compare simple detached role signatures over manifests vs TUF delegated
metadata and in-toto link/layout evidence; reuse established cryptographic
formats instead of inventing cryptography. Determine release-key rotation,
revocation propagation, anti-rollback, offline proof freshness and independent
authority transition. Distinguish board vote fraction from technical signature
quorum; do not require 3/4 board votes for every routine authorized build.
Threat-model collusion and overlapping key custody; no vendor single-point veto
over recovery, no ability for client signature to launder unauthorized code.
 
## Experiment and acceptance criteria (synthetic only)
Execute via protected GitHub Actions before implementing as product policy:
1. Generate three independent synthetic keys, role registry, minimal manifests
   and a verifier. Valid matching composition passes.
2. Mutate L0, L1, protected L2 config or resolved dependency without respective
   authorization: reject and report correct failing layer.
3. Cross-role key use, valid signature for wrong manifest/role/node,
   mix-and-match manifests, missing layer, stale/replayed activation,
   unauthorized root change and rollback: reject.
4. Approved core update, independent integrator replacement, local authorized
   policy update, signed identical redistribution, explicit fork and authorized
   source migration: accept only appropriate node/role provenance.
5. Rotate/revoke each role, simulate single-role compromise, quorum/witness
   outage and majority-board recovery; preserve previously witnessed chain,
   label historic/current status and reject unauthorized continuation.
6. Test UI/API bypass and extension privileges: a signed module must not
   circumvent trust kernel, independently validated mandate/tally or signer.
7. Benchmark manifest verification, daily/pre-meeting checks, full scans,
   update/key-management operational cost and proof size; compare simpler
   single-release-manifest baseline. Record timings, false accepts/rejects,
   failure cases and architectural tradeoffs in ADR. No production keys.
Decision gate: adopt only after threat model, prototype evidence and owner
approval of layer boundaries. If separation is only cosmetic or imposes
unjustified complexity, retain current release/policy/activation design with
separate scoped keys. No new implementation task declared complete.

## References
- PCI SSC PTS device listing, vendor/acquirer-controlled prompts:
  https://listings.pcisecuritystandards.org/popups/pts_device.php
- PCI SSC FAQ 1301, variation of terminal payment applications:
  https://www.pcisecuritystandards.org/faqs/1301/
- in-toto signed functionary metadata and verification:
  https://in-toto.io/docs/getting-started/
  https://github.com/in-toto/specification/blob/master/in-toto-spec.md
- TUF delegated update trust: https://theupdateframework.io/
PCI references are inspiration, not evidence that all terminals use precisely
three signatures or that this design meets PCI requirements.
