# Implementation Plan: Viche Civic Platform Foundation

**Branch**: `001-viche-civic-platform` | **Date**: 2026-07-11 |
**Spec**: [spec.md](./spec.md)

**Input**: Feature specification from
`/specs/001-viche-civic-platform/spec.md`

**Planning Scope**: Implementation convergence and gated pilot readiness (2026-12-11). Merged repository planning. The GitHub repository already
contains a FastAPI/Next.js development skeleton, shared JSON schemas, policy
package, verifier package, docs, and local infrastructure. This plan governs
alignment of the Spec Kit artifacts with that repository; the execution order and concrete implementation tasks below govern later source-code work. This planning change does not itself implement or deploy the system.

## Summary

Viche is planned as a verifiable civic operating system for lawful deliberation:
mass civic signals flow into structured proposal graphs, verified members can be
selected by reproducible sortition into rotating panels, panels publish
evidence-based recommendations and official correspondence, and the public can
audit authoritative actions without exposing private participant identities.

The merged repository direction is an API-first modular civic platform with a
FastAPI backend, Next.js web client, shared schema package, policy package,
verifier package, operations docs, and compose-based local infrastructure. The
Spec Kit artifacts now describe how civic, trust, signature compatibility,
correspondence, audit, and deliberation requirements map onto that repository.

## Technical Context

**Language/Version**: Python 3.12 for `services/api`; Node.js >=22 with
TypeScript for workspace packages and `apps/web`; Java-compatible boundary
allowed for a DSS signature adapter/sidecar without forcing the civic core to
be Java.

**Primary Dependencies**: FastAPI, Pydantic settings, SQLAlchemy, Alembic,
asyncpg, Redis client, Uvicorn, pytest, Ruff, Next.js, React, TypeScript,
TanStack Query, Zod, Tailwind, JSON Schema package, OPA policy package,
verifier CLI package, Docker Compose, PostgreSQL, Redis, MinIO, and Keycloak.
For signature compatibility, the preferred open-source baseline is eSig DSS for
eIDAS/AdES validation and reporting, with adapters for PDFBox/OpenPDF,
BouncyCastle, OpenSSL-compatible crypto operations, PKCS#11 token/HSM access,
DSS trusted-list validation, and DSS OCSP/CRL validation.

**Storage**: PostgreSQL is the current transactional target; Redis is present
for cache/queues/rate-limit style needs; MinIO provides S3-compatible object
storage. Future domains remain: private identity/PII vault, object evidence
archive, search/read models, vector similarity indexes, append-only audit store,
and public transparency checkpoints.

**Testing**: Existing skeleton includes API health tests. Future work must add
schema contract tests, sortition replay tests, audit-log integrity tests,
privacy boundary tests, moderation workflow tests, correspondence lifecycle
tests, DSS/signature validation fixture tests, and public verification scenario
tests.

**Target Platform**: Web-first, API-first civic platform with `apps/web` as the
initial public/member/operator UI shell, `services/api` as backend shell, and
optional future mobile/messenger edge clients.

**Project Type**: Monorepo civic web platform / public-interest protocol system.

**Performance Goals**: Pilot goals from source material include support for
25,000 monthly active users and 2,500 peak concurrent app users. User-facing
pilot validation should keep primary civic actions understandable and
completable without specialist support.

**Constraints**:

- Civic advisory scope only; no election replacement or state authority.
- Ukrainian authoritative records with versioned translations.
- Privacy-preserving public verifiability.
- Progressive identity assurance based on action risk.
- Rotating, conflict-aware mandates.
- Human-reviewable AI assistance only.
- Public audit records for authoritative actions.
- External legal signatures must be preserved and validated before any internal
  Viche attestation is created.
- Country-specific signature profiles, including Ukraine-specific profiles, must
  be added through modules/plugins rather than civic-core rewrites.

**Signature Compatibility Candidate Stack**:

| Layer | Candidate library/service |
|---|---|
| PDF | Apache PDFBox / OpenPDF |
| CMS/CAdES | BouncyCastle |
| eIDAS / AdES validation | DSS |
| Crypto primitives | OpenSSL-compatible provider boundary |
| HSM/token | PKCS#11 |
| Trust lists | DSS Trusted Lists / TSL validation |
| OCSP/CRL | DSS validation components |

**Scale/Scope**: Start with local or regional pilot workflows, while preserving
domain boundaries needed for future national and international scaling.

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- **Legal-scope gate**: PASS. The spec defines Viche as civic advisory
  infrastructure and excludes elections, campaigns, coercion, unlawful
  investigation, and state authority.
- **Trust gate**: PASS. Sortition, mandates, resolutions, correspondence, and
  publication require proof bundles and append-only auditability.
- **Privacy gate**: PASS. Eligibility proof is separated from public identity
  disclosure, and public verification cannot depend on exposing ordinary
  participants.
- **Deliberation gate**: PASS. The spec separates mass signals, proposal graph,
  deliberative panel judgment, and official follow-up.
- **Mandate gate**: PASS. Rotation, conflicts, refusal, replacement, conduct,
  and exit rules are explicit.
- **Language gate**: PASS. Authoritative Ukrainian records and translation
  status are required.
- **AI gate**: PASS. AI is bounded to assistive, provenance-aware,
  human-reviewed workflows and excluded from authoritative decisions.

## Project Structure

### Documentation (this feature)

```text
specs/001-viche-civic-platform/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── checklists/
│   └── requirements.md
├── contracts/
    ├── interaction-contracts.md
    ├── trust-contracts.md
│   ├── lifecycle-contracts.md
│   └── signature-contracts.md
└── tasks.md
```

### Source Code (repository root)

```text
apps/
└── web/                 # Next.js public/member/operator UI shell

services/
└── api/                 # FastAPI backend shell and Alembic migrations

packages/
├── schemas/             # JSON Schema contracts
├── policy/              # OPA/Rego policy bundle
└── verifier/            # Journal/proof verifier CLI skeleton

infra/
├── compose/             # Local PostgreSQL, Redis, MinIO, Keycloak, app stack
└── keycloak/            # Viche Keycloak realm seed

docs/
├── adr/
├── api/
├── operations/
└── security/
```

**Structure Decision**: Use the existing GitHub repository monorepo layout.
Spec Kit feature artifacts live under `specs/`; implementation work maps to the
existing `apps/`, `services/`, `packages/`, `infra/`, and `docs/` directories.

## Complexity Tracking

No constitutional violations are introduced by the merge. The main complexity
is the cross-language signature compatibility boundary: DSS is Java-oriented,
while the current civic core is Python/TypeScript. This is justified as a
boundary adapter/sidecar because it prevents jurisdiction-specific signature
logic from contaminating the civic core.

## Phase 0: Research Output

See [research.md](./research.md). All current design decisions are derived from
the existing source documents and remain implementation-neutral.

## Phase 1: Design Output

See:

- [data-model.md](./data-model.md)
- [contracts/interaction-contracts.md](./contracts/interaction-contracts.md)
- [contracts/trust-contracts.md](./contracts/trust-contracts.md)
- [contracts/lifecycle-contracts.md](./contracts/lifecycle-contracts.md)
- [contracts/signature-contracts.md](./contracts/signature-contracts.md)
- [quickstart.md](./quickstart.md)

## Post-Design Constitution Check

- **Legal-scope gate**: PASS. Contracts preserve advisory, non-electoral scope.
- **Trust gate**: PASS. Trust contracts identify proof-producing actions.
- **Privacy gate**: PASS. Data model separates identity, eligibility, public
  artifacts, incidents, and audit commitments.
- **Deliberation gate**: PASS. Lifecycles separate signals, panels,
  resolutions, and follow-up.
- **Mandate gate**: PASS. Mandate state transitions and conduct enforcement are
  represented.
- **Language gate**: PASS. Resolution and correspondence models include
  authoritative language and translation status.
- **AI gate**: PASS. AI outputs are modeled as derived artifacts with provenance
  and review state, not source-of-truth records.
- **Signature compatibility gate**: PASS. External signatures remain preserved
  legal evidence, while internal Viche attestations are separate workflow proofs
  linked to validation reports and audit events.

## Implementation convergence and pilot release sequence (2026-12-11)

Baseline: main 5464220fe3484bf0e79fd3a27880411f745b4a4e; Spec Kit branch
cce1956bdfe04cb39aa122d9ccbfb34b14c55db2. Earlier T001–T085 are documentation
alignment; T086–T098 remain broad convergence epics, not verified completion.
Detailed T099 onward supersede their execution granularity; retain IDs and
traceability. Do not count the current API's pilot labels as production readiness.

| Gate | Objective | Required evidence | Dependencies |
|---|---|---|---|
| P0 Baseline | integrate Spec Kit, inventory, CI isolation, schema/migration reproducibility | clean checkout, requirements trace, baseline test reports | none |
| P1 Trust | identity, RBAC, append-only signed journal, independent release/runtime verification, governance trust model | negative trust tests, independent verifier, witnessed continuity, authorized transition rehearsal | P0 |
| P2 Signals | territorial issues, evidence, poll versions, moderated graph, appeals, diversified discovery | real PostgreSQL integration, duplicate/denominator/privacy/replay tests | P1 |
| P3 Deliberation | frozen eligible pool, beacon draw, mandates, evidence, quorum, votes, resolutions, external signatures | independent draw and tally replay; mandate expiry and signing tests | P1–P2 |
| P4 Follow-up | correspondence, delivery confidence, replies, deadline, outcome, notifications, public proof UI | complete local case and independent proof review; outage/recovery exercises | P3 |
| P5 Pilot | security/privacy audit, accessible UX, backup/restore, load, independent trust operation | signed readiness report and authorization; no unresolved critical/high release blockers | P1–P4 |
| P6 Expansion | federation, officeholder cabinet, AI assistance, media, additional clients | separately scoped specs and gates; no public launch dependency | P5 |

P0–P4 may use synthetic identities, test keys, test witnesses and fixtures only.
P5 public participation and authoritative real issuance require ratified governance,
lawful identity/signature provider access, independent key custodians/witnesses,
and an approved data handling policy. These are actual release blockers, not
tasks a developer can declare complete unilaterally.

### Software origin and runtime trust design
Use signed canonical release manifests, immutable OCI digests and build provenance
(Sigstore/Cosign + SLSA/in-toto candidates; pin trusted builder/workflow and repo
identity, not mutable tags). Manifest also commits migrations, policy/schema and
dependency locks, and security-relevant effective configuration (no secret
values; protected commitments for sensitive settings). Keep separate stable node
ID and per-version fingerprint. Sign governance authorization separately from
CI build signing. Verify through independently distributed trust roots and an
external signer/verifier under separate administration. Use short-lived
nonce-bound evidence with anti-replay and monotonic epoch/checkpoint constraints.
Admission-time digest verification is baseline, not proof of execution after a
root compromise. Hardware/TPM attestation is not required and is removed from the baseline
research scope by owner direction. Distribute compiled signed immutable builds;
verify original manifest/signature and actual installed component digests by
software, use separately administered verifier/signer and independent witnesses.
Require approved evidence freshness and fail closed on failed/missing checks.
Never claim arbitrary live runtime integrity solely from source signature,
container hash or self-check on a fully privileged compromised host.

Implement serial append transaction (single head lock or equivalent), canonical
encoding, payload and entry hash recomputation, signatures, Merkle inclusion
and consistency proofs, independent external witnesses/mirrors and monitoring.
A conflicting head must not receive trusted continuation signatures. External
witness availability/threshold and freshness are policy parameters; provisional
events cannot be passed off as final. During trust failure block authoritative
writes/signing; preserve read access with stale/untrusted warning and incident
records outside suspect host; reconcile only by visible authorized recovery.

Reference [software-origin-contract.md](./contracts/software-origin-contract.md).
Separate external legal signatures from internal platform proof. Do not claim
that a valid external signature becomes cryptographically invalid just because
a Viche deployment loses trust.

### Pilot governance decisions still requiring formal approval
Owner direction: default qualified approval fraction 3/4, configurable by
board; threshold amendments require max(current, 3/4). Hardware attestation
not required. Signed compiled distribution, daily/pre-meeting integrity checks
and majority-compromise renewal are required. Still needing formal approval:
eligible-voter denominator/quorum/snapshot, emergency verification authority
and succession outside compromised board, independent witness quorum/key
custody, precise check intervals/freshness, legal signatories, membership
eligibility, appeal and funding rules. Development default denominator is all
eligible board members at proposal freeze; report for/against/abstain/absent
separately. These defaults are design choices, not a legal board decision.

### CI and measurement
Use GitHub Actions for all tests. Baseline repository CI uses hosted Ubuntu.
Prepare protected, isolated self-hosted runner for controlled experiments;
never execute untrusted fork PR code or release-signing keys on it. Use hosted
PR checks and least-privilege permissions. PostgreSQL/Keycloak integration,
schema compatibility, browser E2E, verifier cross-implementation fixtures,
negative/abuse/concurrency tests, backup restore and load reports are separate
gates. No real credentials in fixtures/artifacts. Record run URL, commit,
environment, metrics, failure reason and retest in readiness log.
Pilot target retained from existing plan: 25,000 MAU and 2,500 concurrent
users; establish latency/error/resource budgets and test them before public
pilot, scale profile not evidence of actual demand.

### Protected governance, software self-check and recovery refinement
T135–T140 are P1 dependencies, not a post-pilot phase. Complete T135 before
T106/T109 final integration; T136 before T108/T112; T137 research then T138
before T110/T112; T139 before T111/P3 release; T140 before P1 exit. P5 requires
formal approval of emergency authority and check policy. Recovery exercise may
use synthetic board and draw engine before full civic sortition integration;
repeat with production-equivalent sortition at P3/P5.

Proposed check schedule for measurement: superficial at startup, at least once
per 24 h, immediately before a scheduled board meeting, and upon any detected
critical change; full after update or security configuration change, on
incident/auditor request and periodic interval to be chosen from benchmarks.
Before a board decision, verify freshness and absence of intervening changes;
full check required on mismatch or expired full-check policy. Check results
include observed fingerprint, manifest/policy digest, mode, scope, timestamp,
nonce, result, independent receipt and current checkpoint. In case of failure
close authoritative issuance; allow only separately authorized recovery path.
A full check includes all installed signed components, effective policy,
schema/migration, authorization chain, key/mandate validity, journal and
witness consistency. The program cannot by itself prove arbitrary live state
against host root; external signer verifies procedure and independently
retained continuity, not blindly trusts self-reported results.

For confirmed majority compromise, suspend board authority, revoke the
compromised board mandates and initiate whole-board replacement via pre-agreed
independent emergency procedure and verifiable draw. Freeze eligibility and
rules under the last trusted policy; independent recovery records document
evidence, authority, scope, replacement, objections and any configuration/
code rollback as a new signed forward event. Never revert journal head.
Authorized rollback to a known good build is a new epoch, not replay of an
old authorization. Preserve civic outputs and flag affected ones pending review;
do not automatically erase or retroactively invalidate external legal signatures.
See [governance-integrity-recovery.md](./contracts/governance-integrity-recovery.md).

### Internal community review of critical changes
Owner requires an internal global trust poll when board changes critical
protected parameters; outcome can accept/reject changes and revoke mandates.
Keep ordinary issue-discovery polls separate: this is a binding internal
governance process, not a public opinion sample or a government election.
Proposed classification: ordinary operational, protected board-qualified,
critical board-qualified plus community review. Critical examples:
mandate/board formation/recall, protected approval thresholds, member-review
rules, trust-source/root/issuance authority, journal verification and
emergency recovery. Final registry and thresholds require ratification.
Proposed default: stage critical changes without activation until review
validly ratifies them. Do not lower rules through reclassification or apply
new rules to their own approval. Record old/new digest and decision, freeze
electorate and policy, publish neutral comparison and independently
verifiable outcome. Use separate change-approval and concrete mandate-disposition questions as a
candidate, not enacted outcome rule. Do not measure personal trust in short-term
board members; require an affirmative valid recall outcome. Inconclusive result retains prior
rules and does not automatically dismiss board. Confirmed compromise
procedure remains separate; no-confidence does not require evidence of
compromise. Urgent suspension under prior emergency policy does not
authorize permanent critical changes.
T141–T144 belong to trust design and implementation: classification,
state machine and synthetic review proof at P1; actual verified membership,
confidential ballot and production-equivalent replacement sortition
integrated at P2/P3; end-to-end and ratification at P5. No dependency on
ordinary poll UI or post-pilot federation. See
[critical-change-community-review.md](./contracts/critical-change-community-review.md).

### Cryptographic completeness and member signing (2026-12-11)
Static audit [cryptographic-coverage-audit.md](../../docs/security/cryptographic-coverage-audit.md)
identifies implementation blockers and maps all trust domains to existing and
new tasks. Signed membership agreement and member-controlled scoped credential
are required for verified members, with lower-assurance observer/account modes
preserved. Use separate authentication, member action proof, mandate grant,
organization issuance, release, witness and external legal signature roles.
Do not build a national CA or mandate hardware attestation. Prefer signed
credential registry and established cryptographic libraries/protocols;
WebAuthn is a candidate for challenge-bound user intent, not automatically
a general-purpose legal document signature. Ukrainian QES provider/algorithm
compatibility and legal form must be validated before public pilot.
T145–T148 P1: profile, enrollment, lifecycle and signed-action verification;
T149 P2/P3 privacy-preserving ballot design/integration; T150–T151 P1–P5
cross-domain negative tests and security operations; T152 P0 language policy
checks. T123 external signature adapter has an enrollment-critical subset:
implement QES enrollment validation in P1 (T146), not wait for P3; expand
document/correspondence formats in T123. T140/144 integrate new checks.
Layered signing R-ORIGIN-05 remains research, not additional mandatory
architecture. See [member-signature-contract.md](./contracts/member-signature-contract.md).
