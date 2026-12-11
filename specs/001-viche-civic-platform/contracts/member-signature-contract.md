# Member-bound internal electronic signature
Owner-directed requirement; technical protocol candidates pending review.
FR-053–056 / SC-024–026. No qualified trust service is created by this design.

## Enrollment
Generate an independent asymmetric key on a user-controlled device (CSPRNG,
prefer non-exportable platform key where available; hardware not mandatory).
No derivation from QES key and no upload of QES private key or PIN. Server
creates a single-use high-entropy challenge bound to organization/node,
agreement version and public-key registration commitment. Member signs
canonical membership application and agreement with approved external QES
(or lawful jurisdiction equivalent). Exact signed bytes include organization,
identity reference, key commitment, permitted internal actions, terms,
expiry/revocation/recovery, dispute procedure and challenge. Verify QES
chain/trust list, certificate validity at reliable signing time, status,
format and identity; indeterminate fails closed. Preserve original
document/container, validation report and timestamp/status evidence in
encrypted private vault. Verify proof of possession of internal key with
challenge; require organization acceptance and deduplicate real identity
privately under approved rules. No externally supplied assurance field
confers eligibility. Issue signed scoped credential referencing agreement,
public key, opaque member ID, issuer/node/audience, allowed purposes,
assurance, validity and status. Publish minimal privacy-safe commitments
and witnessed registration. A signed application alone is not proof of
accepted membership. Low-risk accounts and observer access remain separate.

## Action intent and authorization
Internal credentials only authorize specified Viche protocol purposes,
not QES, external legal transactions or arbitrary documents. Authentication
session alone is not member intent. Construct a canonical, versioned
domain-separated message binding action type, node/organization, credential,
actor/mandate, policy, target/document digest, unique action/challenge,
expiry and expected state/version. User sees actual action and confirms
using member-controlled credential; server verifies exact signed message,
key status, current role, mandate, policy and nonce atomically with execution.
Do not rely on browser-displayed text alone against compromised frontend;
independent verifier verifies canonical evidence. Replay/idempotency:
repeated action cannot execute twice; reject cross-node, cross-purpose,
stale or altered messages. WebAuthn is a candidate: assertion signs
challenge-bound data and RP ID/origin; validate user presence/verification
and challenge binding, never call it arbitrary QES. Dedicated key protocol
is alternative; select established encoding and libraries, no custom crypto.
For protected board decisions require distinct eligible signed votes and
qualified tally, not merely server seal. For official external correspondence
use required QES by legally authorized person; platform proof is additional.

## Confidential voting
A normal member signature on plaintext ballot may reveal choice or enable
coercion. Use scoped private eligibility credentials and independently
verifiable aggregate tally with uniqueness, encrypted ballot or equivalent
reviewed protocol. Separate identity registry from ballot service and keys;
publicly disclose no identity-choice mapping or linkable membership roster.
Assess coercion, small groups, metadata linkage and tally trustee collusion;
no promise of coercion-proof remote voting. Select tested protocol before
binding internal community review goes live.

## Key lifecycle and theft
Each device may have separate scoped credential; keys expire, can be
suspended/revoked and rotated. No unilateral admin key replacement.
New/recovery key binding requires fresh QES-signed agreement/addendum or
approved same-assurance recovery with proof of possession and independent
audit. Lost/stolen key: authenticated emergency suspension, notify owner,
invalidate sessions, revoke key, record effective time and suspected
compromise interval, obtain fresh binding, review disputed actions under
policy. Historical valid signatures are not erased; distinguish status at
signing and current revocation, no blanket retroactive invalidation.
Mandate expiry/revocation invalidates mandate actions even if key still
valid. Member exit revokes internal authority. A stolen internal key can
still forge permitted actions before revocation; domain separation limits
cross-system reuse, not internal impersonation. Step-up for critical actions,
short-lived challenges, independent proofs and optional second device/QES
according to risk. Never promise theft is useless.

## Legal and profile notes
Ukraine Civil Code art. 207 supports written agreement on electronic
signature use; Law 2155-VIII art. 18 and related provisions distinguish QES
from other signatures and evidentiary admissibility. Verify current legal
text, association form, bilateral acceptance and action-specific mandatory
QES with Ukrainian counsel; not a legal certification. Official links:
https://zakon.rada.gov.ua/laws/show/435-15#Text
https://zakon.rada.gov.ua/laws/show/2155-19#Text
https://mfa.gov.ua/npas/tsivilniy-kodeks-ukraini
https://czo.gov.ua/article18
NIST authenticator lifecycle: https://pages.nist.gov/800-63-4/sp800-63b.html
Internal algorithm candidates Ed25519/P-256; QES adapter supports Ukrainian
provider algorithms/containers independently, not assumes DSS alone
supports DSTU/GOST-family Ukrainian profiles. Validate with approved fixtures.
