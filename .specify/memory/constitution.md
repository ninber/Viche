<!--
Sync Impact Report
Version change: 1.0.0 -> 1.4.0 (proposed consolidated amendment; effective upon formal ratification)
Modified principles: II extended; new VI on software provenance and independent trust
Added sections: Operating Constraints; Spec-Driven Workflow and Quality Gates
Removed sections: none
Templates requiring updates: checked .specify/templates/spec-template.md, plan-template.md, tasks-template.md
Follow-up TODOs: ratify by authorized governance; establish independent key custody and witnesses before real pilot
-->

# Viche Constitution

## Core Principles

### I. Lawful Civic Advisory Scope
Viche MUST operate as a lawful civic deliberation and recommendation system, not
as an election system, political party, campaign tool, investigative body, police
authority, court, or shadow state. Product requirements MUST keep the platform
inside civic association, public petition, correspondence, deliberation,
recommendation, and accountability workflows.

Any feature that enables candidate promotion, electoral endorsement, coercion,
doxxing, unlawful investigation, private pressure, or personal persecution is
out of scope. Criticism MUST target institutions, offices, policies, procedures,
and public responsibilities rather than personal revenge.

### II. Verifiable Trust Before Convenience
All authoritative civic actions MUST be reproducible or auditable. Sortition,
mandate acceptance, resolutions, formal correspondence, tally artifacts,
publication events, and follow-up status changes MUST produce signed,
append-only, tamper-evident records or proof bundles.

The platform MUST prefer transparent procedure, published policy hashes,
replayable draw transcripts, immutable audit records, and independent public
verification over opaque operator trust. Blockchains are optional notarization
tools only; they are not a substitute for a well-designed audit and transparency
log.

### III. Privacy-Preserving Progressive Identity
Identity assurance MUST be proportional to civic risk. Low-risk observation may
remain anonymous or low-friction; membership, proposal submission, panel service,
mandate confirmation, voting inside panels, and formal signing MUST step up to
stronger identity or signature assurance as required by the action.

The system MUST separate eligibility proof from public identity disclosure.
Personal data MUST be minimized, isolated from public discourse data, protected
by least-privilege access, and excluded from public logs except where explicit
lawful disclosure is required. Public verifiability MUST NOT require exposing
the legal identities of ordinary participants.

### IV. Rotating Deliberative Mandates
Mandates are temporary public responsibilities, not power over people. Viche MUST
use time-limited, rotating, conflict-aware participation for deliberative panels.
Mandate holders MUST disclose conflicts, respect cooldown rules, distinguish
private opinion from adopted Viche outputs, and rotate out when their term ends.

The platform MUST support mass participation for signals and agenda discovery,
while reserving deliberative authority for properly selected, briefed, and
accountable panels. Raw popularity signals MUST NOT be treated as considered
public judgment.

### V. Evidence, Multilingual Access, and Human Accountability
Viche MUST distinguish facts, official claims, expert opinions, testimony,
assumptions, rumors, and emotions. Deliberation outputs MUST preserve consensus
summaries and disagreement maps where material disagreement exists.

Ukrainian is the authoritative language for official recommendations,
resolutions, and correspondence. Multilingual access MUST be provided through
versioned translation layers that identify whether a translation is informative,
machine-assisted, human-verified, or officially certified.

AI and automation MAY assist with search, clustering, summarization,
translation, moderation queues, and drafting support, but MUST NOT be the source
of truth for identity, eligibility, sortition, tallying, mandate authority, or
official Viche will. Human review, provenance, and reversibility are mandatory
for AI-assisted civic outputs.

### VI. Verifiable Software Origin and Continuity
An official Viche node MUST bind every authoritative document, event and
checkpoint to its stable node identity, authorized software release,
effective procedural/security policy and trust epoch. Independent verification
MUST distinguish approved changes, independent forks, unverified deployments,
and broken or conflicting history. A change of authoritative repository or
trust root MUST be explicitly authorized by a signed governance decision
under the previously trusted rules, with a public transition record; a Git
administrator MUST NOT be sufficient to grant that authority.

No operator-controlled application may be its sole verifier or hold unrestricted
authoritative signing power. Signing and checkpoint acceptance MUST fail
closed when independent deployment evidence is absent, expired or inconsistent.
Publicly witnessed checkpoints MUST make subsequent conflicting history
detectable. This guarantees detectability relative to independent trusted
evidence, not the impossibility of compromise or erasure before witnessing.
Independent forks remain permitted; they MUST NOT silently inherit official
node identity, trust keys or journal continuity.

### VII. Qualified Governance and Recovery
Protected governance decisions MUST use a configurable qualified approval
fraction rather than a fixed number of signatures. Default approval is at
least 3/4. A change to the protected threshold MUST satisfy both the current
threshold and a 3/4 amendment floor under the prior policy; simple majority
MUST NOT bypass this protection through changes to quorum, denominator,
membership snapshot or amendment classification. Votes for and against,
abstentions and nonparticipation are distinct, with verified unique mandates
and signed tally proof. The exact denominator/quorum and membership rules
require ratification; the conservative development default is all eligible
members in a precommitted board snapshot.

Official distribution MUST use compiled, signed release artifacts verified
against the independently trusted original manifest and release key. Local
compilation alone MUST NOT confer release authorization. Identical bytes of a
genuine signed release may be verified against the original signature; a
different unsigned artifact or unapproved fork cannot inherit that signature.
Hardware/TPM attestation is not a requirement. Software checks MUST disclose
that a fully privileged compromised host can falsify its own observations.

The platform MUST perform scheduled integrity checks, including at least daily
and before a scheduled board meeting, with superficial and full modes.
A failed or stale required check MUST prevent authoritative decisions/issuance;
check schedules and evidence are versioned policy. Exact timing is subject to
measurement. Confirmed majority compromise MUST trigger mandate revocation,
new verifiable sortition and review of affected system changes with possible
authorized compensating rollback. Recovery MUST preserve all original journal
records and independently witnessed checkpoints. An allegation alone MUST NOT
revoke mandates; define independently authorized evidence/appeal and emergency
recovery authority in advance, outside the potentially compromised majority.

### VIII. Community Review of Critical Governance Decisions
Critical changes to the internal governance or trust architecture of Viche
MUST be subject to a pre-established, independently verifiable community
ratification/confidence procedure. A qualified board approval is necessary
but not sufficient for activation of a change classified as requiring
community review. The system MUST initiate the review automatically under
the previously ratified policy; the affected board cannot suppress it or
change its rules for that decision. A valid outcome can authorize a change,
reject it or revoke board mandates and initiate replacement sortition.
No confidence decision is itself proof of criminal conduct or technical
compromise. Scope is internal Viche membership and mandates only, not
government elections or public office. Exact critical classification,
electorate, turnout, approval/recall thresholds, ballot structure, timing,
appeal and continuity arrangements require formal ratification. Pending,
invalid or inconclusive outcomes MUST NOT silently authorize changes.
All votes and outcome commitments, activation/rejection and any
compensating rollback MUST preserve independently witnessed history and
ballot privacy. Critical classification and review rules MUST themselves
be protected from bypass through reclassification or bundled amendments.

### IX. Member-Bound Internal Electronic Signatures
Verified membership MUST be rooted in a membership application and
agreement signed using a qualified electronic signature (QES/КЕП) or an
approved jurisdiction-specific legal equivalent. The agreement MUST bind
the member's independently generated public key (or authenticated
registration commitment), organization identity, authorized internal
purposes, policy/terms version and revocation/dispute rules. Verify QES
and proof of possession of the internal private key before activating
membership credential; retain original signed evidence privately.
The organization must validly accept the agreement. Never collect,
derive from or retain the external QES private key. Internal credentials
are scoped, revocable and time-limited, not QES or unrestricted powers
of attorney; use external QES wherever law or approved policy requires.
Observers/low-risk accounts are not equivalent to verified members.
Every attributable authoritative operation MUST verify the member's
credential, exact signed intent, current authorization, replay protection
and applicable mandate. Confidential ballots use privacy-preserving
eligibility and tally proofs rather than public identity-choice signatures.
Key theft remains harmful within its scope; recovery, revocation and
disputed history MUST be explicit. No server-only impersonation.

## Operating Constraints

Viche MUST be API-first and protocol-first. User interfaces, messenger bots,
mobile apps, public portals, and operator consoles are clients of the same
authoritative civic workflows; none of them may become a separate source of
truth.

Authoritative process data MUST be separated from public discourse data. Signed
resolutions, mandates, correspondence, eligible-pool snapshots, audit events,
and proof bundles have stricter integrity, retention, and access-control
requirements than comments, reactions, public summaries, or search indexes.

Every feature that touches membership, identity, sortition, mandates,
resolutions, official correspondence, public auditability, or safety MUST define
its abuse cases, privacy posture, audit artifacts, and operator accountability
before implementation tasks are created.

## Spec-Driven Workflow and Quality Gates

Specifications MUST describe user value, civic process behavior, functional
requirements, edge cases, key entities, and measurable outcomes before technical
planning begins. Implementation details MUST NOT leak into feature
specifications except as explicit external constraints already established by
project source documents.

Implementation plans MUST pass these gates before tasks are generated:

- Software-origin gate: plans define signed distribution, software integrity
  check schedules, runtime assurance limits, independent signing, witnessed
  continuity, qualified governance and authorized transitions/recovery.

- Legal-scope gate: the feature remains civic, advisory, and non-electoral.
- Trust gate: authoritative actions define audit records and verification paths.
- Privacy gate: personal data exposure is minimized and justified.
- Deliberation gate: mass signals, panel judgment, and official follow-up remain
  distinct.
- Mandate gate: rotation, conflicts, accountability, and exit rules are covered.
- Language gate: Ukrainian authoritative records and translation status are
  represented.
- AI gate: AI assistance is bounded, provenance-aware, and reversible.

Tasks MUST preserve independent user-story delivery, include requirement
traceability, and place trust, privacy, and abuse-prevention work before feature
polish. If a plan violates a constitutional gate, the violation MUST be recorded
with a simpler alternative and an explicit reason.

Development comments, docstrings, TODOs and repository collaboration
comments MUST be Ukrainian or English; enforce through code review and
appropriate CI checks. Existing legal originals, third-party text and
multilingual participant content are not silently altered.

## Governance

This constitution supersedes conflicting product, architecture, and task-level
preferences. Amendments require a documented rationale, impact analysis across
active specs/templates, and a semantic version update.

Versioning rules:

- MAJOR: removal or redefinition of a core principle or governance authority.
- MINOR: addition of a principle, operating constraint, or mandatory gate.
- PATCH: clarifications that do not change required behavior.

Every new feature spec and implementation plan MUST include a constitution check.
Reviewers MUST block work that violates the constitution unless the plan records
an approved exception, a mitigation, and a follow-up governance decision.

**Version**: 1.4.0 (proposed consolidated amendment) | **Original ratification**: 2026-07-11 | **Proposed**: 2026-12-11

This repository amendment records the project owner's technical requirement; it is not itself a legal board resolution or a production trust-root authorization.
