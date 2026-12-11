# Quickstart: Validate the Viche Civic Platform Scaffold

**Scope**: This guide validates the documentation scaffold only. There is no
application to run yet.

## Prerequisites

- Read `.specify/memory/constitution.md`
- Read `specs/001-viche-civic-platform/spec.md`
- Read `specs/001-viche-civic-platform/plan.md`
- Read `specs/001-viche-civic-platform/data-model.md`
- Read files under `specs/001-viche-civic-platform/contracts/`
- Read `README.md`, `stack.md`, `services/api/pyproject.toml`,
  `apps/web/package.json`, and `packages/schemas/package.json`

## Validation Scenario 1: Public Proposal to Panel Candidate

1. Start with User Story 1 in `spec.md`.
2. Trace a submitted proposal through `Proposal`, `Proposal Relation`, and
   `Issue` in `data-model.md`.
3. Confirm `interaction-contracts.md` defines submitter and operator handling.
4. Confirm edge cases cover duplicates, incompatible alternatives, moderation,
   and appeals.

**Expected outcome**: A reviewer can explain how public signals become organized
proposal graph entries without implementation details.

## Validation Scenario 2: Verified Member to Mandate Holder

1. Start with User Stories 2 and 3 in `spec.md`.
2. Trace `Member`, `Identity Assertion`, `Eligibility Snapshot`,
   `Sortition Draw`, `Panel`, and `Mandate` in `data-model.md`.
3. Confirm `trust-contracts.md` identifies proof obligations for pool freeze,
   draw, invitation, acceptance, replacement, and mandate changes.
4. Confirm `lifecycle-contracts.md` defines mandate and panel states.

**Expected outcome**: A reviewer can explain how a member becomes a mandate
holder through a verifiable and privacy-preserving process.

## Validation Scenario 3: Resolution to Official Follow-Up

1. Start with User Story 4 in `spec.md`.
2. Trace `Deliberation Session`, `Evidence Artifact`, `Resolution`, and
   `Official Correspondence` in `data-model.md`.
3. Confirm `lifecycle-contracts.md` defines resolution and correspondence
   states.
4. Confirm `trust-contracts.md` defines resolution and correspondence proof
   contracts.

**Expected outcome**: A reviewer can explain how deliberation produces a public
recommendation and trackable institutional response.

## Validation Scenario 4: Public Audit Without Personal Exposure

1. Start with User Story 5 in `spec.md`.
2. Trace `Audit Event` and `Transparency Checkpoint` in `data-model.md`.
3. Confirm public proof contracts exclude raw PII and identity-provider payloads.
4. Check the constitution privacy and trust gates.

**Expected outcome**: A reviewer can explain how an independent observer verifies
procedure integrity without seeing private identities.

## Validation Scenario 5: Safety and Mandate Conduct

1. Start with User Story 6 and FR-014, FR-022 in `spec.md`.
2. Trace `Incident`, `Mandate`, and moderation state in `data-model.md`.
3. Confirm the incident lifecycle includes report, triage, decision, appeal or
   remediation, and closure.
4. Confirm public-safe rationale is required without exposing confidential facts.

**Expected outcome**: A reviewer can explain how abuse, conflicts, and mandate
violations are handled without turning Viche into a coercive platform.

## Validation Scenario 6: External Signature to Internal Attestation

1. Start with User Story 7 and FR-026 through FR-034 in `spec.md`.
2. Trace `Signed Document`, `Signature Validation Report`,
   `Signature Policy Module`, and `Internal Signature Attestation` in
   `data-model.md`.
3. Confirm `contracts/signature-contracts.md` separates external validation,
   country policy modules, internal attestation creation, and public verification
   summary.
4. Confirm `contracts/trust-contracts.md` distinguishes external legal signature
   status from internal Viche attestation status.
5. Confirm Ukraine-specific or other country-specific rules can be added as
   modules without changing civic-core lifecycles.

**Expected outcome**: A reviewer can explain how a validated external signature
becomes source evidence for an internal Viche attestation without replacing the
original legal signature.

## Readiness Checklist

- [ ] Constitution has no placeholder tokens.
- [ ] Spec has no `[NEEDS CLARIFICATION]` markers.
- [ ] Requirements checklist passes.
- [ ] Plan states that implementation is deferred.
- [ ] Data model covers every key entity from the spec.
- [ ] Contracts cover interactions, trust artifacts, and lifecycle states.
- [ ] Signature compatibility contracts cover DSS validation, policy modules,
  and internal attestations.
- [ ] No source code, source tree, migrations, or executable test files have
  been generated.

## Next Valid Spec Kit Step

Use clarification only if stakeholders want to change major scope boundaries,
such as:

- local-only pilot versus regional/national pilot first;
- named versus pseudonymous panel service defaults;
- required identity providers for the first jurisdiction;
- whether to generate implementation tasks.

Do not proceed to implementation until the scaffold is reviewed and task
generation is explicitly requested.

## Repository Merge Validation

1. Confirm `.specify/`, `.agents/skills/`, and `specs/` exist in the GitHub
   checkout.
2. Confirm existing app skeleton paths remain present: `services/api`,
   `apps/web`, `packages/schemas`, `packages/policy`, `packages/verifier`,
   `infra`, and `docs`.
3. Confirm `plan.md` source structure matches the repository tree.
4. Confirm `tasks.md` does not ask for a parallel source tree.

**Expected outcome**: Spec Kit planning and the existing monorepo implementation
shape are aligned.

## Readiness acceptance walkthrough (future, not implemented)
Run via GitHub Actions with synthetic users: provision clean DB, authenticate
verified and unverified actors, submit/relate a territorial problem and poll,
freeze eligibility snapshot, replay draw, accept/recuse/replace mandates, collect
votes and minority position, validate external signature fixtures, issue a
signed Ukrainian resolution under a verified deployment, publish witnessed
checkpoint, send simulated official correspondence and record reply/outcome.
Use independently obtained verifier/trust root to validate exported artifacts.
Repeat with modified code/policy, unauthorized repository, stale evidence,
tampered journal, duplicate response and backup rollback: authoritative issuance
must fail. Rehearse authorized transition and verify old and new proof sets.
Record Actions run links, metrics, negative outcomes and gate decision in
[readiness.md](./readiness.md); never use actual participants before P5.

## Protected board and signed-build acceptance (future)
Using synthetic board of 20 eligible members, default 3/4: 15 yes passes,
14 fails; abstentions and absences are reported separately under test
denominator. With current threshold 9/10, 15 yes cannot lower it; 18 may if
other requirements pass. Test duplicate signature and attempts to change
denominator/quorum after snapshot or use simple-majority reclassification.
Verify official signed compiled artifact; alter a byte or use unsigned local
build and reject; verify identical copy with original signature. Fake clock:
startup, daily and pre-meeting check required; failed/expired check blocks
board decisions. Full check after update and independent incident evidence.
Simulate unverified accusation (no mandate revocation), independently verified
majority compromise (revoke board mandates, fresh draw, suspend unsafe changes,
authorized compensating rollback with new epoch, original journal untouched);
if no authorized emergency authority, fail closed. Verify old checkpoints and
new recovery record using independent verifier.

## Critical change community review acceptance (future)
Create signed qualified board proposal changing protected threshold; use
prior 3/4 amendment guard and verify automatic review, old policy still
active, immutable proposal and independently witnessed case. Attempt direct
activation, reclassification, changing voter eligibility or review rules
during vote, duplicate ballots and altered tally; reject. Simulate valid
ratification (new authorized epoch), rejection (old configuration remains),
no-confidence (revoke mandates and replacement draw), insufficient turnout/
unavailable proof (no activation and no automatic recall). For mixed
approval/confidence outcomes apply explicitly approved policy only; no
implicit outcome rule. Simulate already applied unsafe change and record
compensating rollback, preserving old journal. Verify confidential ballot
and public aggregate proof. Test separate evidence-based compromise path.

## Internal signature acceptance (future)
Generate independent synthetic member key on device, issue single-use
challenge, sign exact membership agreement/key commitment with synthetic QES
fixture, validate trust/time/status and proof of possession, record both-party
acceptance, activate scoped credential. Reject invalid QES, different key,
duplicate identity, wrong node, expired nonce and unauthorized rebind.
Sign exact action intent and verify role/mandate/current status at atomic
execution; reject content mutation and replay. Suspend lost credential,
recover via fresh QES binding, mark disputed interval, preserve old proof.
Exercise secret ballot without voter-choice links, encrypted restore and
independent negative verifier. No real QES private keys in CI.
