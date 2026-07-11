# Implementation Plan: Viche Civic Platform Foundation

**Branch**: `001-viche-civic-platform` | **Date**: 2026-07-11 |
**Spec**: [spec.md](./spec.md)

**Input**: Feature specification from
`/specs/001-viche-civic-platform/spec.md`

**Planning Scope**: Merged repository planning. The GitHub repository already
contains a FastAPI/Next.js development skeleton, shared JSON schemas, policy
package, verifier package, docs, and local infrastructure. This plan governs
alignment of the Spec Kit artifacts with that repository; it does not authorize
new source-code implementation beyond explicit follow-up tasks.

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
