# Research: Viche Civic Platform Foundation

**Date**: 2026-07-11

**Scope**: Consolidates decisions already present in the project description
files. No new external research was performed for this scaffold.

## Decision: Treat Viche as Civic Advisory Infrastructure

**Decision**: Viche is a lawful NGO-operated civic deliberation, recommendation,
petition, correspondence, and accountability platform. It is not an election
system, campaign tool, investigative body, or source of binding state authority.

**Rationale**: The manifesto, architecture documents, and mandate protocol all
emphasize public voice, deliberation, accountability, rotation, and lawful civic
pressure rather than electoral replacement or coercive power.

**Alternatives considered**:

- Election-like voting platform: rejected because the source documents warn that
  internet voting and blockchain-first voting do not provide the needed legal or
  security posture.
- Social-media platform: rejected because raw popularity signals are not the
  same as deliberative legitimacy.
- Investigative platform: rejected because the mandate protocol forbids unlawful
  investigation, doxxing, coercion, and personal persecution.

## Decision: Use Mass Signals Plus Rotating Deliberative Panels

**Decision**: Public signals and proposals form an agenda and evidence sensor
layer; randomly selected, time-limited panels produce considered
recommendations and official follow-up.

**Rationale**: The source research repeatedly distinguishes mass participation
from deliberative judgment. Crowds surface problems and priorities; panels have
the time, responsibility, evidence process, and accountability needed to produce
recommendations.

**Alternatives considered**:

- Pure direct voting: rejected because it collapses deliberation into popularity.
- Small national-only assembly: rejected because it fails participation-scale
  goals and should be complemented by local/regional panels.
- Permanent representative caste: rejected by the manifesto and mandate
  protocol in favor of rotation and temporary service.

## Decision: Progressive Identity and Disclosure Modes

**Decision**: A member has one internal profile but may use different assurance
levels and public disclosure modes depending on action risk: anonymous public
read/lightweight signal where allowed, verified pseudonymous participation where
eligibility matters, and named/high-assurance signing where attribution is
required.

**Rationale**: The source architecture requires anti-Sybil protection and legal
formality for mandates and correspondence while preserving privacy for ordinary
participants.

**Alternatives considered**:

- Full anonymity for all actions: rejected because sortition, formal mandate,
  signing, and duplicate-prevention need stronger eligibility proof.
- Public legal identity for all actions: rejected because it would expose
  ordinary participants and chill civic participation.
- Custom Viche identity credential first: deferred because existing trusted
  identity/signature providers are preferred at the beginning.

## Decision: Public Verifiability Without Public Exposure

**Decision**: Authoritative records must be auditable through append-only event
history, signed artifacts, proof bundles, public-safe commitments, and periodic
transparency checkpoints.

**Rationale**: The technical documents prefer conventional transparency logs,
Merkle-style checkpoints, signed roots, and reproducible transcripts over a
blockchain-first design.

**Alternatives considered**:

- Trust operators without public proofs: rejected because Viche legitimacy
  depends on public verifiability.
- Put all records on a public blockchain: rejected because it increases privacy
  exposure and does not solve core process integrity by itself.
- Publish raw personal data for audit: rejected by the privacy principle.

## Decision: Proposal Graph Instead of Flat Feed

**Decision**: Public submissions must form a typed proposal graph with duplicate,
near-duplicate, alternative, support, conflict, dependency, supersession, and
evidence relations.

**Rationale**: Civic proposals are often similar but normatively incompatible.
A graph allows the system to reduce noise while preserving meaningful
disagreement and alternative solutions.

**Alternatives considered**:

- Chronological feed: rejected because it amplifies noise and repetition.
- Automatic merge of similar items: rejected because similarity does not always
  mean agreement.
- Manual-only sorting without machine assistance: possible for small pilots but
  unlikely to scale; AI assistance is allowed if human-reviewable.

## Decision: Ukrainian Authoritative, Multilingual Presentation

**Decision**: Official recommendations, resolutions, and correspondence have
authoritative Ukrainian originals. Translations are separate versioned artifacts
with explicit status.

**Rationale**: The source documents repeatedly identify Ukrainian as the lawful
and authoritative civic domain language while preserving multilingual access.

**Alternatives considered**:

- Equal authority for every translation: rejected because it creates legal and
  consistency risk.
- Ukrainian-only product: rejected because accessibility and international
  readiness are stated project goals.

## Decision: AI Is Assistive and Reversible

**Decision**: AI may help with clustering, duplicate detection, summaries,
translation assistance, moderation hints, transcript indexing, and briefings,
but it cannot decide identity, eligibility, sortition, mandate authority,
tallying, or official Viche will.

**Rationale**: The project documents repeatedly treat AI as a tool for scale,
not a substitute for human civic accountability.

**Alternatives considered**:

- AI as decision-maker: rejected because it undermines trust and accountability.
- No AI assistance: possible for early pilots but may not scale to public signal
  volumes.

## Decision: Documentation-Only Scaffold Before Implementation

**Decision**: This feature stops at constitution, spec, plan, research,
data-model, contracts, quickstart, and checklist artifacts.

**Rationale**: The user explicitly asked to formulate the constitution and other
necessary blocks without implementation.

**Alternatives considered**:

- Generate tasks now: deferred because tasks imply implementation sequencing.
- Generate source tree now: rejected for this scaffold.

## Decision: Add DSS-Compatible Signature Compatibility Layer

**Decision**: Add a signature compatibility layer that can use eSig DSS as the
preferred open-source baseline for creation, extension, validation, and reporting
of advanced electronic signatures, while keeping signature validation outside the
Viche civic core. The layer must preserve original external signatures and
produce normalized validation reports for Viche workflows.

**Rationale**: The official `esig/dss` repository describes DSS as a Digital
Signature Service for creation, extension, and validation of advanced electronic
signatures, and the repository exposes dedicated modules for PAdES/PDFBox,
PAdES/OpenPDF, CAdES, XAdES, ASiC, validation, TSL validation, timestamping,
server signing, REST/SOAP clients, and token support. The repository currently
lists Java 8+ for usage, Java 11+ for builds, Maven 3.6.3+, LGPL-2.1 licensing,
and release 6.4 as latest on 2026-03-06. See:
https://github.com/esig/dss and
https://ec.europa.eu/digital-building-blocks/wikis/display/DIGITAL/Digital+Signature+Service+-++DSS.

**Best approach for Viche**:

- Treat DSS as a boundary adapter or sidecar, not as the civic workflow core.
- Store original externally signed documents unchanged.
- Store normalized validation reports, policy module versions, trust-list or
  revocation evidence, and public-safe proof commitments.
- Create internal Viche signature attestations only after external validation,
  and make those attestations link to the external evidence rather than replace
  it.
- Keep the signature interface stable while country-specific validation rules
  are added as modules.

**Alternatives considered**:

- Build all signature validation directly in the Viche core: rejected because it
  would mix jurisdiction-specific trust rules with civic workflow logic.
- Use DSS as the whole application stack: rejected because DSS is specialized
  signature infrastructure, while Viche is broader civic deliberation software.
- Convert external signatures into only internal signatures: rejected because it
  would weaken legal provenance and blur the difference between original legal
  evidence and internal workflow proof.

## Decision: Use Country/Jurisdiction Signature Policy Modules

**Decision**: Signature validation must support country or jurisdiction modules,
including Ukraine-specific modules, for trust anchors, certificate profiles,
document profiles, revocation sources, validation policies, report
normalization, and public-safe disclosure rules.

**Rationale**: eIDAS DSS covers EU/AdES patterns, but Viche is rooted in Ukraine
and must remain international-ready. Ukraine-specific qualified signature,
certificate, trust-list, or provider rules should be added as a policy module
with its own versioned configuration and test corpus.

**Recommended module shape**:

- `module_id` and version
- supported signature formats and containers
- accepted trust anchors and trusted-list sources
- certificate policy and signer-role rules
- revocation rules for OCSP/CRL
- timestamp and long-term-validation requirements
- report normalization mapping
- public-safe disclosure rules
- conformance examples and negative fixtures

**Alternatives considered**:

- Single global signature policy: rejected because trust rules differ by
  jurisdiction.
- Hard-coded Ukrainian validation in core: rejected because it would make other
  countries harder to add and would violate the adapter boundary.

## Decision: External Signature as Contract for Internal Attestation

**Decision**: An externally signed and validated document may act as the source
contract/evidence for creating an internal Viche signature attestation. The
internal attestation is a Viche workflow proof that references the original
document hash, external validation report, policy module, signer certificate
summary, timestamp evidence, and audit event.

**Rationale**: Viche needs stable internal proofs for routing, audit, panel
records, correspondence, and follow-up. But the legally meaningful signature
should remain the original external signature or seal. Linking the internal
attestation to external evidence preserves legal provenance and avoids
misrepresenting Viche's internal signature as a qualified replacement.

**Alternatives considered**:

- Use only external signatures inside Viche: rejected because Viche still needs
  internal workflow commitments and audit-chain integration.
- Re-sign documents and discard external validation reports: rejected because it
  destroys provenance and makes independent review harder.
- Treat internal attestation as a legal upgrade: rejected because only the
  relevant jurisdiction and trust-service rules decide legal signature status.

## Decision: Merge Spec Kit Scaffold Into Existing GitHub Monorepo

**Decision**: Merge the Spec Kit scaffold into `ninber/Viche` as project
governance and feature-planning infrastructure while preserving the existing
monorepo implementation skeleton.

**Rationale**: The remote repository already contains the intended initial
implementation shape: FastAPI backend, Next.js frontend, shared JSON schemas,
OPA policies, verifier package, docs, and compose infrastructure. The Spec Kit
artifacts should guide and validate that codebase rather than replace it.

**Merge mapping**:

- `specs/` becomes the source of feature planning and traceability.
- `.specify/` and `.agents/skills/` provide Spec Kit workflow support.
- `services/api` maps backend civic workflows, API routes, persistence, and
  migrations.
- `apps/web` maps public, member, mandate, operator, and dashboard UI flows.
- `packages/schemas` maps contract schemas and proof/report envelope schemas.
- `packages/policy` maps constitutional and authorization policy-as-code.
- `packages/verifier` maps public verification tooling.
- `docs/adr`, `docs/operations`, `docs/security`, and `docs/api` remain
  implementation-facing documentation.

**Alternatives considered**:

- Replace the remote repository with the docs-only scaffold: rejected because it
  would discard existing implementation work.
- Keep Spec Kit outside the GitHub repository: rejected because feature
  traceability and `/speckit-analyze` need to travel with the codebase.

## Additional research tracks (not approved implementation dependencies)
R-ORIGIN-01: Compare Sigstore/Cosign, SLSA provenance, in-toto attestations and
TUF-style independent trust-root rotation; pin builder identity and digest.
References: https://docs.sigstore.dev/cosign/verifying/verify/ ;
https://slsa.dev/spec/ ; https://theupdateframework.io/ .
R-ORIGIN-02: Compare software-only independent verifier/signer, signed immutable
compiled releases, process/file isolation, key separation and remote signing.
Evaluate root compromise, TOCTOU, nonce/replay and availability. Mandatory
hardware/TPM attestation is rejected by owner direction; no claim of live runtime
integrity against host root. HSM for optional key custody is not a server
attestation requirement.
R-ORIGIN-03: Evaluate RFC 9162-style transparency consistency, external witnesses,
quorum/equivocation, recovery and privacy; optional external public-chain
anchoring only if it improves measured independent retention. Reference:
https://www.rfc-editor.org/rfc/rfc9162 . Do not introduce a cryptocurrency.
R-POLL-01: Compare 20 engagement strata with uniform sampling and randomized
rotation under synthetic skewed distributions; define denominator, empty bands,
overflow >50%, anti-spam, fairness over time, confidence limits and distinct
issue clustering. Do not mistake self-selected responses for representation.
Record design decision, benchmark, threat assumptions and rejected options in ADRs.

R-ORIGIN-04: Benchmark superficial vs full checks using protected GitHub Actions,
with synthetic journals at growing sizes and deliberately altered components.
Measure wall time, CPU/RAM/IO, false acceptance/rejection, startup and pre-meeting
latency, freshness, schedule failures and concurrent changes; compare full
history verification and incremental proofs against independent anchors.
Daily and pre-board checks required; choose full-check cadence and freshness
from results. No claim that sampling or self-check detects arbitrary memory
patching by privileged host. R-GOV-01: exercise exact rational vote arithmetic,
quorum/denominator alternatives, amendment bypass, evidence-based independent
emergency activation and majority-compromise recovery using synthetic boards.
Formal ratification required for denominator and emergency authority.

## R-ORIGIN-05: Layered manufacturer / integrator / organization signatures
Owner proposes payment-terminal-inspired role-scoped signing. Investigate
three independently verifiable manifest domains (core, application/integration,
organization activation), separate civic issuance/witness keys, version
compatibility, authorized transitions and non-substitutability. See
[layered-signing-domains.md](./research/layered-signing-domains.md) for hypotheses,
negative fixtures, tradeoffs and approval gate. Research only; do not replace
the approved implementation baseline or require hardware attestation.

## R-GOV-02: Critical change ratification and confidence review
Evaluate joint ballot versus two separate questions (change approval and
confidence), thresholds/denominators, turnout, inconclusive handling,
review duration, concurrent proposals, neutral information, anonymous
eligibility and independently verifiable tally. Compare synthetic cases
where participants reject change but retain board, approve change but
recall board, or reject both; define whether activation waits for a
replacement board in mixed outcomes. Owner approval required before
normative choice. Evaluate abuse by suppression, denominator manipulation,
reclassification, bundling, repeated votes, replay, outage and turnout
attrition. No political campaigning, government election or targeting.
See [critical-change-community-review.md](./contracts/critical-change-community-review.md).
Use protected GitHub Actions synthetic tests; no production participant data.

R-GOV-02 wording refinement: evaluate a concrete mandate-disposition question
(retain until scheduled expiry vs early termination and new sortition vs
abstain), not a personal trust rating. Short rotating mandates limit the
opportunity to establish interpersonal trust. Test comprehension and neutral
presentation, distinct abstention/nonparticipation and no preselected choice.
The proposed Ukrainian wording is in the critical review contract. Ballot
structure, recall threshold and mixed-outcome policy remain unratified.

## R-CRYPTO-01: Member credential and protocol conformance
Evaluate WebAuthn challenge-bound intent vs dedicated member-controlled
signing key, signed registry vs scoped certificate format, Ed25519 and
P-256 support, canonical JSON/COSE profile, device recovery/expiry, Ukrainian
QES/DSTU/provider fixtures and validation status at trusted signing time.
Do not mandate hardware attestation or build a new national CA. Validate
privacy-preserving ballot eligibility/tally and revocation races, cross-role
and cross-node replay. Prototype only via protected GitHub Actions; record
ADR and independent evidence before choosing final protocol.
