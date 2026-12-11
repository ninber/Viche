# Tasks: Viche Civic Platform Foundation

**Input**: Design documents from `/specs/001-viche-civic-platform/` and the
existing `ninber/Viche` monorepo skeleton.

**Prerequisites**: [plan.md](./plan.md), [spec.md](./spec.md),
[research.md](./research.md), [data-model.md](./data-model.md),
[contracts/](./contracts/), [quickstart.md](./quickstart.md)

**Tests**: No implementation test suite is generated in this task list because
the feature specification does not request TDD and the implementation stack is
not selected yet. Each user story includes independent validation criteria.

**Organization**: Tasks are grouped by user story to preserve independent
delivery and validation.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel because it touches different files and has no
  dependency on another incomplete task
- **[Story]**: Maps to a user story from [spec.md](./spec.md)
- Every task includes an exact file path

## Path Conventions

- Feature artifacts: `specs/001-viche-civic-platform/`
- Architecture decision records: `specs/001-viche-civic-platform/decisions/`
- Implementation-readiness docs: `specs/001-viche-civic-platform/readiness/`
- Existing source paths: `services/api`, `apps/web`, `packages/schemas`,
  `packages/policy`, `packages/verifier`, `infra`, and `docs`
- New source-code work should extend existing paths unless an ADR explicitly
  approves a new package or service

## Phase 1: Setup (Shared Planning Infrastructure)

**Purpose**: Prepare implementation-readiness structure and align Spec Kit with
the existing monorepo without writing new application source code.

- [ ] T001 Create implementation-readiness directory outline with monorepo path mapping in specs/001-viche-civic-platform/readiness/README.md
- [ ] T002 Create architecture decision record index in specs/001-viche-civic-platform/decisions/README.md
- [ ] T003 [P] Create requirement traceability matrix scaffold in specs/001-viche-civic-platform/readiness/traceability.md
- [ ] T004 [P] Create glossary and canonical terminology file in specs/001-viche-civic-platform/readiness/glossary.md
- [ ] T005 [P] Create pilot scope decision record in specs/001-viche-civic-platform/decisions/ADR-001-pilot-scope.md
- [ ] T006 [P] Create implementation stack decision record in specs/001-viche-civic-platform/decisions/ADR-002-implementation-stack.md
- [ ] T007 [P] Create source layout decision record mapping specs to services/api, apps/web, packages/schemas, packages/policy, packages/verifier, infra, and docs in specs/001-viche-civic-platform/decisions/ADR-003-source-layout.md

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Resolve constitutional and cross-cutting decisions that block every
user story.

**CRITICAL**: No user story implementation should begin until this phase is
complete.

- [ ] T008 Map FR-001 through FR-034 to user stories and artifacts in specs/001-viche-civic-platform/readiness/traceability.md
- [ ] T009 Define constitutional gate checklist for implementers in specs/001-viche-civic-platform/readiness/constitution-gates.md
- [ ] T010 [P] Define privacy and data-zone policy for PII, identity proofs, public discourse, and audit commitments in specs/001-viche-civic-platform/readiness/privacy-data-zones.md
- [ ] T011 [P] Define lawful civic advisory scope and prohibited product behaviors in specs/001-viche-civic-platform/readiness/legal-scope.md
- [ ] T012 [P] Define audit event taxonomy for all proof-producing actions in specs/001-viche-civic-platform/readiness/audit-event-taxonomy.md
- [ ] T013 [P] Define authoritative Ukrainian and translation status rules in specs/001-viche-civic-platform/readiness/language-policy.md
- [ ] T014 [P] Define AI assistance boundaries, provenance fields, and review states in specs/001-viche-civic-platform/readiness/ai-boundaries.md
- [ ] T015 Define shared domain aggregate boundaries and ownership notes in specs/001-viche-civic-platform/readiness/domain-boundaries.md
- [ ] T016 Define acceptance validation method for non-code review scenarios in specs/001-viche-civic-platform/quickstart.md
- [ ] T017 Define existing monorepo integration map for FastAPI, Next.js, schemas, policy, verifier, infra, and docs in specs/001-viche-civic-platform/readiness/repository-merge-map.md

**Checkpoint**: Foundation ready. User story phases can be worked in priority
order or in parallel by separate owners.

---

## Phase 3: User Story 1 - Surface Civic Problems and Proposals (Priority: P1)

**Goal**: Participants can submit civic signals/proposals and understand public
status, similarity, moderation state, and next process step.

**Independent Test**: A reviewer can trace a submitted proposal through
submission, relation review, public status, moderation outcome, and deliberation
eligibility using only the generated artifacts.

### Implementation-Readiness Tasks

- [ ] T018 [P] [US1] Expand Issue and Proposal field definitions in specs/001-viche-civic-platform/data-model.md
- [ ] T019 [P] [US1] Define proposal submission command contract in specs/001-viche-civic-platform/contracts/interaction-contracts.md
- [ ] T020 [P] [US1] Define proposal graph relation rules and allowed transitions in specs/001-viche-civic-platform/contracts/lifecycle-contracts.md
- [ ] T021 [US1] Define duplicate, near-duplicate, alternative, support, conflict, dependency, supersession, evidence-for, and evidence-against decision rules in specs/001-viche-civic-platform/readiness/proposal-graph-policy.md
- [ ] T022 [US1] Define moderation rationale, appeal, split, and public-safe rejection behavior for proposals in specs/001-viche-civic-platform/readiness/proposal-moderation-policy.md
- [ ] T023 [US1] Add proposal-to-panel qualification thresholds and operator decision criteria in specs/001-viche-civic-platform/readiness/proposal-qualification.md
- [ ] T024 [US1] Update traceability for FR-001, FR-006, FR-007, FR-008, FR-009, SC-001, and SC-006 in specs/001-viche-civic-platform/readiness/traceability.md
- [ ] T025 [US1] Document US1 validation scenario with expected proposal states and edge cases in specs/001-viche-civic-platform/quickstart.md

**Checkpoint**: User Story 1 is specified enough for implementation planning and
independent validation.

---

## Phase 4: User Story 2 - Verify Membership and Eligibility (Priority: P1)

**Goal**: Members can register, manage consent, understand assurance levels,
choose participation mode, and step up identity proof for higher-trust actions.

**Independent Test**: A reviewer can trace a member from baseline profile to
verified eligibility while confirming public records do not expose legal
identity unless authorized.

### Implementation-Readiness Tasks

- [ ] T026 [P] [US2] Expand Member and Identity Assertion field definitions in specs/001-viche-civic-platform/data-model.md
- [ ] T027 [P] [US2] Define membership profile command contract in specs/001-viche-civic-platform/contracts/interaction-contracts.md
- [ ] T028 [P] [US2] Define assurance levels and action permissions matrix in specs/001-viche-civic-platform/readiness/identity-assurance-matrix.md
- [ ] T029 [US2] Define consent versioning, language preference, and participation mode rules in specs/001-viche-civic-platform/readiness/member-consent-policy.md
- [ ] T030 [US2] Define public display identity and pseudonymous participation rules in specs/001-viche-civic-platform/readiness/public-identity-policy.md
- [ ] T031 [US2] Define identity assertion expiry, revocation, and reuse prevention behavior in specs/001-viche-civic-platform/readiness/identity-proof-lifecycle.md
- [ ] T032 [US2] Update traceability for FR-002, FR-003, FR-004, FR-021, SC-005, and relevant US2 acceptance scenarios in specs/001-viche-civic-platform/readiness/traceability.md
- [ ] T033 [US2] Document US2 validation scenario with assurance and disclosure checks in specs/001-viche-civic-platform/quickstart.md

**Checkpoint**: User Story 2 is specified enough for implementation planning and
independent validation.

---

## Phase 5: User Story 3 - Seat Rotating Deliberative Panels (Priority: P1)

**Goal**: Operators can freeze eligible pools, run reproducible sortition, invite
members, handle conflicts/refusals, seat reserves, and publish draw transcripts.

**Independent Test**: A reviewer can replay the modeled draw from public-safe
commitments and verify mandate replacement history without raw member data.

### Implementation-Readiness Tasks

- [ ] T034 [P] [US3] Expand Eligibility Snapshot, Sortition Draw, Panel, and Mandate field definitions in specs/001-viche-civic-platform/data-model.md
- [ ] T035 [P] [US3] Define eligible-pool freeze contract in specs/001-viche-civic-platform/contracts/interaction-contracts.md
- [ ] T036 [P] [US3] Define sortition proof contract details and replay inputs in specs/001-viche-civic-platform/contracts/trust-contracts.md
- [ ] T037 [P] [US3] Define panel and mandate lifecycle transition constraints in specs/001-viche-civic-platform/contracts/lifecycle-contracts.md
- [ ] T038 [US3] Define stratification, weighting, exclusion, and cooldown policy requirements in specs/001-viche-civic-platform/readiness/sortition-policy.md
- [ ] T039 [US3] Define invitation, refusal, timeout, reserve seating, recusal, removal, and term-end behavior in specs/001-viche-civic-platform/readiness/mandate-seating-policy.md
- [ ] T040 [US3] Define draw transcript public-safe redaction and replay rules in specs/001-viche-civic-platform/readiness/draw-transcript-policy.md
- [ ] T041 [US3] Update traceability for FR-010, FR-011, FR-012, FR-013, FR-014, SC-002, and SC-008 in specs/001-viche-civic-platform/readiness/traceability.md
- [ ] T042 [US3] Document US3 validation scenario with pool freeze, draw, reserve, and mandate edge cases in specs/001-viche-civic-platform/quickstart.md

**Checkpoint**: User Story 3 is specified enough for implementation planning and
independent validation.

---

## Phase 6: User Story 4 - Deliberate, Resolve, and Follow Up (Priority: P2)

**Goal**: Panels can deliberate from agenda and evidence through adopted
resolution, official correspondence, response tracking, and public follow-up.

**Independent Test**: A reviewer can trace a panel from evidence pack to
resolution and correspondence lifecycle without losing proof or translation
status.

### Implementation-Readiness Tasks

- [ ] T043 [P] [US4] Expand Deliberation Session, Evidence Artifact, Resolution, and Official Correspondence field definitions in specs/001-viche-civic-platform/data-model.md
- [ ] T044 [P] [US4] Define resolution publication command contract in specs/001-viche-civic-platform/contracts/interaction-contracts.md
- [ ] T045 [P] [US4] Define official follow-up command contract in specs/001-viche-civic-platform/contracts/interaction-contracts.md
- [ ] T046 [P] [US4] Define resolution and correspondence proof contracts in specs/001-viche-civic-platform/contracts/trust-contracts.md
- [ ] T047 [P] [US4] Define deliberation, resolution, and correspondence lifecycle transitions in specs/001-viche-civic-platform/contracts/lifecycle-contracts.md
- [ ] T048 [US4] Define evidence classification rules for facts, claims, opinions, testimony, assumptions, rumors, and emotional impressions in specs/001-viche-civic-platform/readiness/evidence-classification-policy.md
- [ ] T049 [US4] Define consensus summary, disagreement map, transcript, and correction behavior in specs/001-viche-civic-platform/readiness/deliberation-record-policy.md
- [ ] T050 [US4] Define official correspondence delivery proof strength, deadline, overdue, response, and escalation behavior in specs/001-viche-civic-platform/readiness/correspondence-policy.md
- [ ] T051 [US4] Update traceability for FR-005, FR-015, FR-016, FR-017, FR-018, SC-003, SC-004, and SC-009 in specs/001-viche-civic-platform/readiness/traceability.md
- [ ] T052 [US4] Document US4 validation scenario with agenda, evidence, resolution, request, response, and overdue cases in specs/001-viche-civic-platform/quickstart.md

**Checkpoint**: User Story 4 is specified enough for implementation planning and
independent validation.

---

## Phase 7: User Story 5 - Audit Public Trust Without Exposing Private People (Priority: P2)

**Goal**: Observers can verify public artifacts, audit records, proof bundles,
and transparency checkpoints without access to raw personal data.

**Independent Test**: A reviewer can verify the modeled public artifact and
checkpoint flow while confirming the privacy contract blocks raw PII exposure.

### Implementation-Readiness Tasks

- [ ] T053 [P] [US5] Expand Audit Event and Transparency Checkpoint field definitions in specs/001-viche-civic-platform/data-model.md
- [ ] T054 [P] [US5] Define public artifact verification interaction in specs/001-viche-civic-platform/contracts/interaction-contracts.md
- [ ] T055 [P] [US5] Define audit event, transparency checkpoint, and privacy contract details in specs/001-viche-civic-platform/contracts/trust-contracts.md
- [ ] T056 [US5] Define audit sequence ordering, payload commitment, prior commitment, and checkpoint publication rules in specs/001-viche-civic-platform/readiness/audit-log-policy.md
- [ ] T057 [US5] Define public-safe proof bundle redaction rules for identity, conflicts, sealed moderation, and personal evidence in specs/001-viche-civic-platform/readiness/proof-redaction-policy.md
- [ ] T058 [US5] Define independent monitor verification outcomes for missing, altered, unavailable, and inconsistent artifacts in specs/001-viche-civic-platform/readiness/public-verification-policy.md
- [ ] T059 [US5] Update traceability for FR-019, FR-020, FR-021, SC-002, SC-005, and public observer acceptance scenarios in specs/001-viche-civic-platform/readiness/traceability.md
- [ ] T060 [US5] Document US5 validation scenario with artifact verification and checkpoint consistency cases in specs/001-viche-civic-platform/quickstart.md

**Checkpoint**: User Story 5 is specified enough for implementation planning and
independent validation.

---

## Phase 8: User Story 6 - Govern Safety, Moderation, and Mandate Conduct (Priority: P3)

**Goal**: Operators can enforce conduct, conflicts, moderation, incidents,
appeals, and public-safe rationales without creating coercive or investigative
platform behavior.

**Independent Test**: A reviewer can trace incident intake, triage, decision,
appeal/remediation, closure, and public-safe rationale while protecting sealed
facts.

### Implementation-Readiness Tasks

- [ ] T061 [P] [US6] Expand Incident and conduct-related Mandate definitions in specs/001-viche-civic-platform/data-model.md
- [ ] T062 [P] [US6] Define safety report and conduct decision interactions in specs/001-viche-civic-platform/contracts/interaction-contracts.md
- [ ] T063 [P] [US6] Define incident lifecycle transition constraints in specs/001-viche-civic-platform/contracts/lifecycle-contracts.md
- [ ] T064 [US6] Define forbidden conduct taxonomy for abuse of position, campaign use, personal persecution, unlawful investigation, corruption, manipulation, coercion, incitement, confidentiality misuse, and refusal to rotate out in specs/001-viche-civic-platform/readiness/mandate-conduct-policy.md
- [ ] T065 [US6] Define incident confidentiality classification, high-priority triage, public-safe rationale, and appeal rules in specs/001-viche-civic-platform/readiness/incident-response-policy.md
- [ ] T066 [US6] Define anti-harassment, anti-doxxing, anti-coercion, and lawful moderation boundaries in specs/001-viche-civic-platform/readiness/safety-moderation-policy.md
- [ ] T067 [US6] Update traceability for FR-014, FR-022, FR-023, FR-024, and safety edge cases in specs/001-viche-civic-platform/readiness/traceability.md
- [ ] T068 [US6] Document US6 validation scenario with conflict, conduct, moderation, incident, appeal, and public-safe rationale cases in specs/001-viche-civic-platform/quickstart.md

**Checkpoint**: User Story 6 is specified enough for implementation planning and
independent validation.

---

## Phase 9: User Story 7 - Validate External Signatures and Issue Internal Attestations (Priority: P2)

**Goal**: Externally signed documents can be validated through a DSS-compatible
layer, evaluated by country policy modules, preserved as original legal evidence,
and linked to internal Viche attestations.

**Independent Test**: A reviewer can trace a signed document from upload through
DSS-compatible validation, jurisdiction policy evaluation, internal attestation,
audit event, and public-safe proof bundle.

### Implementation-Readiness Tasks

- [ ] T069 [P] [US7] Expand Signed Document, Signature Validation Report, Signature Policy Module, and Internal Signature Attestation definitions in specs/001-viche-civic-platform/data-model.md
- [ ] T070 [P] [US7] Define signature validation and internal attestation interactions in specs/001-viche-civic-platform/contracts/interaction-contracts.md
- [ ] T071 [P] [US7] Define signature validation proof and internal attestation proof contracts in specs/001-viche-civic-platform/contracts/trust-contracts.md
- [ ] T072 [P] [US7] Create dedicated DSS-compatible signature contract in specs/001-viche-civic-platform/contracts/signature-contracts.md
- [ ] T073 [US7] Define signature compatibility layer boundaries, sidecar/adapter assumptions, and failure modes in specs/001-viche-civic-platform/readiness/signature-compatibility-policy.md
- [ ] T074 [US7] Define country policy module shape for Ukraine and other jurisdictions in specs/001-viche-civic-platform/readiness/signature-policy-modules.md
- [ ] T075 [US7] Define external-signature-to-internal-attestation rules in specs/001-viche-civic-platform/readiness/internal-attestation-policy.md
- [ ] T076 [US7] Define signature validation fixture requirements for accepted, rejected, revoked, expired, unknown, unsupported, and policy-failing documents in specs/001-viche-civic-platform/readiness/signature-validation-fixtures.md
- [ ] T077 [US7] Update traceability for FR-026, FR-027, FR-028, FR-029, FR-030, FR-031, FR-032, FR-033, FR-034, SC-010, SC-011, SC-012, and SC-013 in specs/001-viche-civic-platform/readiness/traceability.md
- [ ] T078 [US7] Document US7 validation scenario with external signature, country policy module, internal attestation, and public proof cases in specs/001-viche-civic-platform/quickstart.md

**Checkpoint**: User Story 7 is specified enough for implementation planning and
independent validation.

---

## Phase 10: Polish & Cross-Cutting Concerns

**Purpose**: Final consistency, analysis readiness, and implementation handoff.

- [ ] T079 [P] Verify all tasks preserve constitutional gates in specs/001-viche-civic-platform/readiness/constitution-gates.md
- [ ] T080 [P] Add cross-client authoritative workflow requirements for web, mobile, messenger, public portal, operator console, and external clients in specs/001-viche-civic-platform/readiness/client-authority-policy.md
- [ ] T081 [P] Update traceability for FR-025 and all cross-client requirements in specs/001-viche-civic-platform/readiness/traceability.md
- [ ] T082 Add implementation handoff checklist with remaining stack, source-layout, and signature adapter decisions in specs/001-viche-civic-platform/readiness/implementation-handoff.md
- [ ] T083 Run quickstart validation scenarios and record results in specs/001-viche-civic-platform/readiness/validation-results.md
- [ ] T084 Review generated artifacts for terminology drift against specs/001-viche-civic-platform/readiness/glossary.md
- [ ] T085 Prepare the feature for /speckit-analyze by confirming spec.md, plan.md, tasks.md, and signature-contracts.md alignment in specs/001-viche-civic-platform/readiness/analyze-precheck.md

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies.
- **Foundational (Phase 2)**: Depends on Phase 1 and blocks all user stories.
  T017 should be completed before any source-code implementation task is added.
- **US1, US2, US3 (P1)**: Depend on Phase 2. These can proceed in parallel
  after foundational gates are complete.
- **US4, US5, US7 (P2)**: Depend on Phase 2. US4 benefits from US3 mandate and
  panel readiness; US5 and US7 can proceed once audit taxonomy exists.
- **US6 (P3)**: Depends on Phase 2 and can proceed in parallel with other
  stories after shared safety/privacy constraints are available.
- **US7 (P2)**: Depends on Phase 2 and benefits from US4/US5 proof-bundle
  concepts, but can specify signature compatibility independently.
- **Polish (Phase 10)**: Depends on all selected user-story phases.

### User Story Dependencies

- **US1**: Independent after Phase 2.
- **US2**: Independent after Phase 2.
- **US3**: Depends on US2 concepts but can specify sortition and mandates in
  parallel once assurance-level terms are stable.
- **US4**: Uses panel/mandate concepts from US3 for full validation.
- **US5**: Cross-cuts US2, US3, and US4 proof artifacts.
- **US6**: Cross-cuts mandates, moderation, public proposals, and incidents.
- **US7**: Cross-cuts US2 identity assurance, US4 signed correspondence, and
  US5 public proof bundles.

### Within Each User Story

- Update entities before contracts where both are affected.
- Update contracts before policy documents that depend on contract terms.
- Update traceability after story-specific documents are complete.
- Update quickstart after traceability and scenario artifacts are stable.

### Parallel Opportunities

- T003-T007 can run in parallel after T001-T002.
- T010-T014 can run in parallel after T008-T009 start.
- Within each user story, tasks marked [P] can run together.
- US1, US2, and US3 can be staffed in parallel after Phase 2.
- US5 trust/audit tasks can run in parallel with US4 deliberation tasks once
  audit taxonomy is defined.
- US7 signature compatibility tasks can run in parallel with US4/US5 after the
  audit taxonomy and privacy data-zone policy are available.

---

## Parallel Example: User Story 1

```bash
Task: "T018 [P] [US1] Expand Issue and Proposal field definitions in specs/001-viche-civic-platform/data-model.md"
Task: "T019 [P] [US1] Define proposal submission command contract in specs/001-viche-civic-platform/contracts/interaction-contracts.md"
Task: "T020 [P] [US1] Define proposal graph relation rules and allowed transitions in specs/001-viche-civic-platform/contracts/lifecycle-contracts.md"
```

## Parallel Example: User Story 3

```bash
Task: "T034 [P] [US3] Expand Eligibility Snapshot, Sortition Draw, Panel, and Mandate field definitions in specs/001-viche-civic-platform/data-model.md"
Task: "T035 [P] [US3] Define eligible-pool freeze contract in specs/001-viche-civic-platform/contracts/interaction-contracts.md"
Task: "T036 [P] [US3] Define sortition proof contract details and replay inputs in specs/001-viche-civic-platform/contracts/trust-contracts.md"
Task: "T037 [P] [US3] Define panel and mandate lifecycle transition constraints in specs/001-viche-civic-platform/contracts/lifecycle-contracts.md"
```

## Parallel Example: User Story 5

```bash
Task: "T053 [P] [US5] Expand Audit Event and Transparency Checkpoint field definitions in specs/001-viche-civic-platform/data-model.md"
Task: "T054 [P] [US5] Define public artifact verification interaction in specs/001-viche-civic-platform/contracts/interaction-contracts.md"
Task: "T055 [P] [US5] Define audit event, transparency checkpoint, and privacy contract details in specs/001-viche-civic-platform/contracts/trust-contracts.md"
```

## Parallel Example: User Story 7

```bash
Task: "T069 [P] [US7] Expand Signed Document, Signature Validation Report, Signature Policy Module, and Internal Signature Attestation definitions in specs/001-viche-civic-platform/data-model.md"
Task: "T070 [P] [US7] Define signature validation and internal attestation interactions in specs/001-viche-civic-platform/contracts/interaction-contracts.md"
Task: "T071 [P] [US7] Define signature validation proof and internal attestation proof contracts in specs/001-viche-civic-platform/contracts/trust-contracts.md"
Task: "T072 [P] [US7] Create dedicated DSS-compatible signature contract in specs/001-viche-civic-platform/contracts/signature-contracts.md"
```

---

## Implementation Strategy

### MVP First

1. Complete Phase 1 and Phase 2.
2. Complete US1, US2, and US3 because the Viche MVP requires public civic
   signals, verified membership, and panel seating.
3. Stop and validate the three P1 stories with quickstart scenarios.
4. Add US4 for resolutions and official follow-up.
5. Add US5 and US7 before public growth and signed correspondence pilots.
6. Add US6 before broad public participation.

### Incremental Delivery

1. Foundation: constitution gates, traceability, privacy, audit taxonomy.
2. Signal layer: issues, proposals, proposal graph, moderation rationale.
3. Trust layer: membership, assurance, eligibility, sortition, mandates.
4. Deliberation layer: evidence, sessions, resolutions, correspondence.
5. Signature compatibility: external validation, policy modules, internal
   attestations.
6. Public trust and safety: audit verification, transparency, incidents,
   conduct, moderation.

### Parallel Team Strategy

With multiple contributors:

- One owner maintains traceability, constitution gates, and repository merge map.
- One owner handles civic signal/proposal artifacts.
- One owner handles membership/sortition/mandates.
- One owner handles deliberation/follow-up.
- One owner handles audit/privacy/safety cross-cutting artifacts.
- One owner handles signature compatibility, DSS adapter policy, and
  jurisdiction modules.

## Notes

- This task list intentionally does not create new source code. The merged
  GitHub repository already has an initial implementation stack and source
  layout, and these tasks align future implementation to it.
- Tasks are still implementation-oriented: they define the artifacts required to
  make later coding tasks safe, testable, and aligned with the constitution.
- After completing this task list, run `/speckit-analyze` before generating
  source-code implementation tasks.

## Phase 11: Convergence

- [ ] T086 Implement signed append-only journal records, public transparency checkpoints, export endpoints, and verifier validation for authoritative civic actions per Constitution II, FR-019, FR-020 (partial)
- [ ] T087 Implement privacy data zones, identity-proof/PII vault separation, sealed moderation handling, and least-privilege access controls per Constitution III, FR-004, FR-021 (partial)
- [ ] T088 Implement member registration, consent, participation modes, progressive assurance levels, assurance transitions, expiry, revocation, and Keycloak/WebAuthn integration per FR-002, FR-003, US2 (partial)
- [ ] T089 Implement issue/signal/evidence intake, proposal graph workflow rules, moderation rationale, split/appeal paths, and panel qualification thresholds per FR-006, FR-007, FR-008, FR-009, US1 (partial)
- [ ] T090 Implement verifiable eligible-pool snapshots, policy commitments, stratification/weighting/exclusion/cooldown rules, randomness commitments, replay bundles, and replacement history per FR-010, FR-011, SC-002, US3 (partial)
- [ ] T091 Implement panel and mandate lifecycle states for invitation, acceptance, refusal, timeout, conflict disclosure, recusal, removal, reserve replacement, conduct enforcement, and term-end rotation per FR-012, FR-013, FR-014, SC-008, US3, US6 (partial)
- [ ] T092 Implement deliberation sessions, agendas, evidence packs, evidence classification, transcripts/minutes, consensus summaries, disagreement maps, correction records, official correspondence lifecycle, and follow-up status per FR-015, FR-016, FR-017, FR-018, US4 (partial)
- [ ] T093 Implement public discovery and observer verification surfaces for issues, proposals, resolutions, official requests, responses, deadlines, transparency artifacts, proof bundles, overdue states, and escalation status per FR-001, FR-018, US5 (partial)
- [ ] T094 Implement AI artifact provenance, source-scope metadata, human-review state, reversibility, and enforcement that AI cannot become authoritative for identity, eligibility, sortition, mandate, tally, or official Viche position per FR-023, FR-024, SC-007 (missing)
- [ ] T095 Implement DSS-compatible signature validation, external signed document preservation, country/jurisdiction policy modules including Ukraine, validation reports, and internal Viche signature attestations per FR-026, FR-027, FR-028, FR-029, FR-030, FR-031, FR-032, FR-033, FR-034, US7 (missing)
- [ ] T096 Implement authoritative Ukrainian originals, versioned translations, translation status, and official certification metadata for resolutions and correspondence per FR-005, Constitution V (partial)
- [ ] T097 Implement shared API contracts and role-equivalent workflow coverage for web, mobile, messenger, public portal, operator console, and external clients so no client becomes a separate source of truth per FR-025, plan: API-first clients (partial)
- [ ] T098 Add schema contract tests, sortition replay tests, audit-log integrity tests, privacy boundary tests, moderation workflow tests, correspondence lifecycle tests, DSS/signature validation fixture tests, and public verification scenario tests per plan: Testing (partial)

## Phase 12: Executable convergence and pilot gates (2026-12-11)
The following unchecked tasks refine the broad T086–T098 epics. They are
implementation tasks, not claims of completion. Phase order P0→P1→P2→P3→P4→P5;
P6 deferred. Within each gate use test-first, dependency-aware execution and
parallelize only disjoint work. FR ranges inclusive. Every task requires
implementation, tests, Actions evidence, documentation and convergence status.

### P0

- [ ] T099 Baseline and map every T001–T098 and FR/SC to code/tests; integrate Spec Kit without discarding prior tasks; record unresolved drift in readiness.md (T086–T098)
- [ ] T100 Add protected CI lanes, dependency locks, reproducible migrations, isolated self-hosted runner for trusted experiments, hosted PR checks and artifact retention in .github/workflows/ (FR-046)
- [ ] T101 Add real PostgreSQL integration fixture and browser E2E harness; establish baseline and negative tests before fixes in services/api/tests and apps/web tests (FR-025, FR-046)

### P1

- [ ] T102 Replace self-declared assurance and actor IDs with verified Keycloak identity, passkey/step-up and provider adapter; reject self-escalation; privacy zones and uniqueness in services/api (FR-002–004, FR-021)
- [ ] T103 Enforce deny-by-default RBAC/ABAC, territorial scope, authenticated audit actors and policy enforcement on every write/read boundary; negative permission matrix (FR-003, FR-021, FR-045)
- [ ] T104 Implement canonical event format, serialized journal head append, immutable DB permissions and signed commitments; test concurrent append and altered payload (FR-019–020, FR-040)
- [ ] T105 Implement verifier recomputation, sequence, signature, Merkle inclusion/consistency, export, public-safe privacy and independent checkpoint tests in packages/verifier (FR-019–021, FR-040)
- [ ] T106 Define governance decision and independent role/key custody/appeal/recovery model; prepare ratification package; default 3/4 and protected amendment rule; use synthetic governance until formally approved (FR-038–039, FR-045)
- [ ] T107 Research and select signed compiled release provenance and software-only integrity profiles (R-ORIGIN-01/02); record measured limitations, alternatives and ADR (FR-036–039)
- [ ] T108 Implement signed release/policy manifests, immutable artifact digests, trusted repo/provider/builder identity and CI build attestations; negative provenance tests (FR-035–038)
- [ ] T109 Implement node genesis, epoch/fingerprint and signed authorization/transition validation; test normal upgrade, unauthorized source, fork, authorized migration, rotation and rollback (FR-035, FR-038–041)
- [ ] T110 Implement separately administered verifier/signer boundary, nonce/freshness software integrity evidence and fail-closed authorization; no production signing keys on CI or app host (FR-036–039)
- [ ] T111 Implement independent witness/mirror monitoring, checkpoint quorum, continuity and incident/recovery; test conflicting histories, outage and stale backup (FR-039–041)
- [ ] T112 Implement artifact envelope and independent verifier status dimensions; bind origin and journal proof, preserve externally signed originals; test all negative trust fixtures (FR-035–041, SC-014–016)

### P2

- [ ] T113 Implement issue/evidence intake, territorial eligibility, human-reviewed duplicate/alternative links, split/appeal and moderation lifecycle; enforce evidence privacy (FR-006–009, FR-022)
- [ ] T114 Implement poll versions, eligibility, answer uniqueness, close/revision workflow, aggregate results/denominators; private ballots and public-safe proof (FR-042, SC-017)
- [ ] T115 Research stratified discovery R-POLL-01; measure visibility and skew under synthetic inputs, document approved denominator and empty/overflow behavior (FR-043)
- [ ] T116 Implement replayable randomized discovery with committed candidate sets, deduplication, non-personalized feed and exposure metrics; tests for sparse/skewed bands (FR-043, SC-017)
- [ ] T117 Deliver accessible Ukrainian web flows for registration, discovery, polls, issues and appeals; no separate UI source of truth; integration/browser tests (FR-001, FR-005–009, FR-025, FR-042–043)

### P3

- [ ] T118 Implement frozen eligible pool with independently auditable eligibility, stratification, exclusions, cooldown and policy commitment (FR-010–011)
- [ ] T119 Implement precommitted external randomness beacon and reproducible sortition, verified beacon signatures, no client-supplied arbitrary production seed, replay proofs (FR-011, SC-002)
- [ ] T120 Implement invite/accept/refuse/timeout/conflict/recusal/reserve replacement/removal/expiry; no active mandate before acceptance; test unauthorized transitions (FR-012–014, SC-008)
- [ ] T121 Implement agenda, sessions, evidence classification, minutes, corrections, consensus/disagreement and panel UX (FR-015–016)
- [ ] T122 Implement ballot eligibility, quorum, uniqueness, close, tally and dissent proofs; draft→adopt→sign→publish state machine, block direct publish (FR-015–020, SC-003)
- [ ] T123 Implement DSS-compatible validation adapter, jurisdiction policy and Ukrainian signature fixtures, revocation/time validation, original preservation and separate internal attestation (FR-026–034, SC-010–013)
- [ ] T124 Integrate signed resolution origin proof with independent signer/checkpoints, official Ukrainian text and versioned translation; independently replay complete panel case (FR-005, FR-035–041, SC-009)

### P4

- [ ] T125 Implement official correspondence dispatch adapters, delivery evidence confidence, response linking, deadlines, escalation and closure; simulated delivery first (FR-017–018, SC-004)
- [ ] T126 Implement notifications, acknowledgement, public-safe timelines, accessibility and outcome evidence; dashboard differentiates response from resolved problem (FR-001, FR-018, FR-025, FR-046)
- [ ] T127 Run local synthetic end-to-end case across all roles and verify offline artifacts, replay, abuse and recovery; record Actions evidence and remaining gaps (FR-046, SC-018)

### P5

- [ ] T128 Complete threat model and data handling/retention/erasure procedures, independent security review, audit of moderation and abuse, accessibility and incident drills (FR-021–022, FR-045–046)
- [ ] T129 Run backup restore/rollback/failover, load ramp to 2,500 peak concurrent users, establish latency/error/resource budgets and verify against approved pilot profile (FR-040, FR-046)
- [ ] T130 Obtain formal governance authorization, identity/signature provider access, separate key custodians, independent witnesses and approved assurance/recovery policy; record genuine external blockers (FR-036–041, FR-045–046)
- [ ] T131 Release acceptance review: zero unresolved critical/high blockers, all P0–P5 gates evidence, signed authorization and public pilot scope; no claims based solely on green CI (SC-014–018)

### P6

- [ ] T132 Federation separate spec: signed import/export, node trust roots, provenance, reject unverified imports, local autonomy per Plan_2.md; do not activate in pilot (FR-041, Plan_2)
- [ ] T133 Officeholder cabinet separate spec: verified office/territory/expiry, structured questions and public replies, equal discovery, no private messaging or administrative power (FR-044)
- [ ] T134 AI assistance separate spec: provenance, human review, reversibility, no authoritative decisions, evaluation; media and additional client adapters after pilot (FR-023–025)

### Epic traceability
T086→T104–112; T087→T102–105,T113,T128; T088→T102–103;
T089→T113–117; T090→T118–119; T091→T120; T092→T121–125;
T093→T105,T112,T126; T094→T134; T095→T123–124;
T096→T117,T124,T126; T097→T101,T117,T126,T132–134;
T098→T101 and all implementation gate tests.
FR-035–041→T104–112,T124,T130,T135–140; FR-042–043→T113–117;
FR-044→T133; FR-045→T103,T106,T128,T130; FR-046→T099–101,T127–131.
SC-014–016→T109–112,T124,T127,T130–131; SC-017→T114–117;
SC-018→T127–131. Existing FR/SC traceability remains in earlier tasks.

**Stop conditions**: only stop execution for unavailable external access,
formal governance decision, real safety risk or failed gate without safe
automated remedy. No real participant data or official signatures until P5.

## P1 trust refinements (owner direction 2026-12-11)
These tasks belong to P1 and must not be postponed until P6. T135 precedes
T106/T109 integration; T136 precedes T108/T112; T137→T138 precedes T110/T112;
T139 precedes T111/P3 release; T140 is required for P1 exit. Retain all prior IDs.
- [ ] T135 [US8] Implement protected threshold policy and frozen board voter snapshot, signed unique votes, tally replay, exact rational comparisons, default 3/4, amendment guard max(current,3/4), test quorum/denominator/membership/classification bypass in services/api and packages/verifier (FR-038, FR-045, FR-047, SC-019)
- [ ] T136 [US8] Implement signed compiled release distribution verification against original independent manifest and key, verify actual installed digests, reject unsigned/self-built altered artifacts; test identical signed copies, forged signatures and unauthorized repo in CI/verifier (FR-036, FR-048, SC-020)
- [ ] T137 [US8] Benchmark superficial/full software integrity checks and schedule/freshness strategies via protected GitHub Actions; record runtime, resource impact, journal scaling and proposed policy in ADR (FR-049, R-ORIGIN-04)
- [ ] T138 [US8] Implement check scheduler, startup/daily/pre-board-meeting gates, full check after updates and policy changes, signed results, external alert and fail-closed decision/issuance on stale/mismatch; fake-clock and missed-schedule tests (FR-037, FR-049, SC-020)
- [ ] T139 [US8] Implement independent emergency incident authorization, majority-compromise mandate revocation, replacement sortition and compensating rollback/new epoch without history deletion; safe suspension if independent authority missing; test false allegation and complete synthetic recovery (FR-040, FR-045, FR-050, SC-021)
- [ ] T140 [US8] Integrate independent verifier and signer with protected decision tally, original signed release, check freshness, recovery/rotation and witness chain; verify negative scenarios and publish gate evidence; repeat full board draw recovery at P3/P5 (SC-019–021)
FR-047→T135,T140; FR-048→T136,T140; FR-049→T137–138,T140;
FR-050→T139–140; SC-019→T135,T140; SC-020→T136,T138,T140;
SC-021→T139–140,T127,T128,T130–131. T130 includes ratification of
denominator/quorum, emergency authority, schedule and residual software-only
trust risks; no production authority before approval.

## Critical-change community review refinement (owner direction 2026-12-11)
These are trust-critical requirements, not P6 expansion. T141–T142 begin in
P1 alongside T135/T139; T143 completes P2/P3 integration with identity and
sortition; T144 is mandatory for P5 release. Synthetic fixtures suffice for
P1; no real participants or authoritative review before formal ratification.
- [ ] T141 [US8] Define protected critical registry, classification/diff,
  prior-policy approval and review trigger, amendment/bundling/partition
  bypass tests; draft neutral review policy and obtain approval of exact
  thresholds/electorate/outcome rules before real operation (FR-045, FR-047, FR-051, SC-022)
- [ ] T142 [US8] Implement immutable staged critical proposal, automatic
  review creation, external notification/witness, activation gate, stale/
  conflicting/inconclusive handling and independent verifier; synthetic
  proof tests and no unauthorized activation in services/api and packages/verifier
  (FR-035–041, FR-051–052, SC-022)
- [ ] T143 [US8] Implement privacy-preserving internal eligible-member
  snapshot, unique confidential ballots, neutral proposal display, verifiable
  tally, appeals, confidence/recall outcome and replacement sortition;
  integrate with T102–105, T118–122, T139; reject ordinary poll substitution
  (FR-051–052, SC-023)
- [ ] T144 [US8] Rehearse approval, rejection, recall, inconclusive review,
  suppressed trigger, outage, tampered tally, prior-rule bypass, concurrent
  proposals and compensating rollback through protected GitHub Actions;
  publish evidence and ratified review policy before P5 (SC-022–023).
FR-051→T141–142,T144; FR-052→T142–144; SC-022→T141–142,T144;
SC-023→T143–144. T130/T131 must include formal review policy and proof
of readiness. T140 verifies synthetic activation-gate integration at P1.

## Cryptographic completeness and member credentials (owner direction 2026-12-11)
All unchecked. T145–148 are P1 dependencies for identity and signed actions;
T146 pulls enrollment QES validation forward from T123. T149 integrated P2/P3,
T150–151 verified through P5. T152 is P0.
- [ ] T145 [US8] Inventory cryptographic key roles, threat boundaries, canonical serialization, profile/version/algorithm allowlists, nonce/time/revocation and independent verifier fixtures; define protected key registry and rotation per docs/security/cryptographic-coverage-audit.md (FR-056, SC-026)
- [ ] T146 [US2] Implement QES-bound membership agreement enrollment with qualified provider validation and original evidence, bilateral acceptance, unique identity, challenge and member-generated public-key possession; jurisdiction fixtures and privacy tests in services/api and packages/verifier (FR-053, SC-024)
- [ ] T147 [US2] Implement scoped member credential registry, per-device keys, expiry, status/rotation, suspension, revocation, QES-bound recovery and disputed intervals; test stolen key/session, lost device, admin substitution, historical proofs (FR-054, SC-025)
- [ ] T148 [US8] Implement signed intent envelope and independent validation of exact action, domain, role, mandate, policy, target, nonce/expiry and atomic replay consumption; require explicit user confirmation; integrate with T103,T110,T112 (FR-055, SC-025)
- [ ] T149 [US8] Select and test private unique eligibility and independently verifiable tally protocol for binding community review and panel ballots; no public identity-choice link, no server-manufactured ballot; integrate T122,T143 (FR-055, SC-025)
- [ ] T150 [US8] Implement crypto profile conformance and negative fixtures across language runtimes and domains, supply-chain/role confusion, replay, time/revocation, signer and witness fault scenarios; evidence in protected Actions (FR-056, SC-026)
- [ ] T151 [US8] Verify encrypted data/backup, TLS, secrets isolation, restore/rotation, incident/disclosure operations, federation trust/replay before activation and independent external security review; record residual risks and approval (FR-056, SC-026)
- [ ] T152 [P] Enforce Ukrainian/English-only new/changed repository comments and docstrings, workflow comments and review/issue/PR prose via AGENTS, CI flagging unambiguous violations and mandatory review for ambiguous cases; preserve evidence/fixtures and participant content (Constitution Operating Constraints).
FR-053→T146; FR-054→T147; FR-055→T148–149; FR-056→T145,T150–151.
SC-024→T146; SC-025→T147–149; SC-026→T145,T150–151,T128–131.
T102–103 depend on T146–148 for verified authority; T123 document-signature
expansion is later, not an enrollment blocker. T152 is review tooling,
not a claim of perfect automatic language classification.
