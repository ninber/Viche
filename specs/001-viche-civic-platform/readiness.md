# Viche implementation readiness and handoff
Date: 2026-12-11. Baseline main 5464220; Spec Kit cce1956b.
Status: planning only; no source-code changes, no new CI/test execution.
Existing CI has green scaffold runs; main CI run 25966363544 only checks
backend Ruff/three basic tests and web lint. No production readiness inferred.
Known issues from static review: self-declared assurance, unauthenticated
write paths, caller-controlled seed, direct published resolution, verifier
does not recompute hashes, potential concurrent journal fork, federation
receipt stub. Correspondence/polls not implemented on main.
Spec Kit exists in separate branch; preserve existing 98 tasks and converge
rather than initialize again.

| Gate | Status | Evidence |
|---|---|---|
| P0 | planned | current planning commit; baseline tests not rerun |
| P1 | blocked for real issuance / implementation planned | governance and independent custody pending |
| P2 | planned | none |
| P3 | planned | none |
| P4 | planned | none |
| P5 | blocked for public pilot | ratification, external identity/signature access, independent operators, test evidence |
| P6 | deferred | post-pilot separate specs |

## Analysis and execution record
Manual cross-artifact review: US8/9, FR-035–046, SC-014–018, tasks T099–134,
origin contract, data model, research and quickstart mapped; no local Spec Kit
command was executed. Earlier planning tasks not individually verified; T099
requires complete convergence audit and reconciliation. Governance amendment
1.2.0 proposed, not ratified by legal board. Existing architecture keeps hash
chain plus independent checkpoints; public blockchain anchoring optional
research, not an enacted dependency. No guarantee against a fully compromised
trust quorum or deletion before witnessing.
Next action: integrate planning branch via reviewed PR, T099–101 baseline,
then execute P1 trust tasks in dependency order. Update with task, commit,
Actions URL, test/metric, failure, fix/retest, decision and next dependency.

## Owner clarification 2026-12-11
Protected approval default 3/4; threshold changes require max(current,3/4).
Signed compiled distribution, no mandatory hardware attestation. Daily and
pre-board-meeting checks; superficial/full modes and measured schedule.
Confirmed majority compromise triggers mandate revocation, replacement draw,
possible compensating rollback; no journal rewrite. Added FR-047–050,
SC-019–021 and P1 T135–140; all unchecked. Conservative denominator (all eligible
board), schedule details, independent emergency decision/appeal authority and
residual privileged-host risk are explicit design proposals pending approval.
No new application code or tests executed; planning branch only.

## Research candidate R-ORIGIN-05 (2026-12-11)
Owner suggested manufacturer/integrator/customer signature domains. Added
research proposal with layer boundaries, scoped keys, signed manifests,
fingerprint composition, compromise/update/recovery cases, and synthetic
experiment plan. No change to approved execution order, 140 tasks, 50 FR or 21 SC.
No source implementation, tests or benchmark run. Architectural adoption and
role ownership await research and owner approval; T107 can evaluate alongside
R-ORIGIN-01/02 before finalizing trust implementation.

## Owner clarification: critical change community review (2026-12-11)
Added internal organization-wide ratification/confidence mechanism triggered
by qualified critical board changes. FR-051–052, SC-022–023, T141–144,
proposed constitution 1.3.0, critical review contract and R-GOV-02.
Staged activation, critical registry examples, ballot separation, threshold,
electorate, turnout and mixed outcomes require formal approval; no numeric
community threshold adopted. No-confidence distinct from confirmed compromise.
140 prior tasks retained; now 144 total. No source code/tests or ratification.

## Owner clarification: mandate question wording (2026-12-11)
Short board mandates make a personal trust question unsuitable. Replaced the
candidate with a neutral mandate-disposition question (retain until scheduled
expiry / early termination and new sortition / abstain), with equivalent
Ukrainian wording in the critical review contract. No default selected answer,
no inferred recall from unfamiliarity/abstention, no mandate extension.
R-GOV-02 updated; 144 tasks, 52 FR, 23 SC unchanged. No tests or implementation.

## Cryptographic completeness audit and member signature direction (2026-12-11)
Static code and planning audit at 1a9d632; findings in
docs/security/cryptographic-coverage-audit.md. Threat model expanded from
placeholder. Added member-signature contract, FR-053–056, SC-024–026,
T145–152, R-CRYPTO-01 and proposed constitution 1.4.0. Verified membership
requires QES-bound scoped internal credential; observer accounts remain.
Mandatory Ukrainian/English repository comment rule; participant language
policy unchanged. 152 tasks, 56 FR, 26 SC expected, all implementation
additions unchecked. Legal form, provider/algorithm compatibility, ballot
protocol, key/recovery policy and independent custody require approval and
test evidence. No source code, crypto tests, penetration testing or
formal legal/security certification performed. Existing PR remains planning.
