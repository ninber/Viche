# Critical change community review and internal confidence
Status: owner-directed product capability; implementation/ballot details
are proposed until ratified. FR-051–052 / SC-022–023.

## Scope and classification
Internal governance of the affected Viche organization, not a government
election, popular referendum on public law or ordinary civic signal poll.
"Global" means the full eligible membership of the affected organization,
not anonymous visitors, a discovery-feed sample or all federated nodes.
Federation scope/authority must be separately defined.
Proposed three categories: operational; protected (qualified board);
critical (qualified board plus community review). Proposed registry covers
mandate duration, formation/recall, approval fractions, member review
eligibility/rules, critical classification itself, trust source/root/keys
and issuance policy, journal integrity and recovery authority. The
ratified registry defines exact scope and semantic effects, including
indirect changes through modules, schema, permissions and configuration.
Default ambiguous protected change fails closed pending classification;
no splitting, relabeling, bundling unrelated items or delegation bypass.
Any change to this mechanism itself follows the existing critical process.

## Trigger and state machine
Draft → qualified board approval under prior policy → automatically staged
and review opened → closed/tally verified → appeal/finality →
ratified/rejected/inconclusive → authorized activation or retention/recall.
Exact lifecycle timings require approval.
The proposal fixes canonical Ukrainian text, rationale, old/new values,
affected scope, prior policy/epoch, signed board tally and digest. Create
review and journal commitment atomically or with idempotent durable
outbox; publish independently discoverable review and proof, cannot be
silently cancelled by board/admin. Notify all eligible members uniformly,
neutral comparison and arguments for/against with sources; no personalized
persuasion or targeted campaigning. Freeze electorate under prior rules
and privacy-preserving uniqueness; amendments to proposal require new
approval and case. Concurrent proposals must bind predecessor; stale
approval cannot activate a different successor. No ordinary poll or
sample can substitute for valid community review.
Default stage without activation. On valid approval and other trust
checks, activate exact change as new signed epoch. On rejection,
inconclusive result or invalid evidence, old trusted configuration
remains. No timeout-based approval. Emergency suspension under preexisting
authority is distinct from permanent activation; if change already
applied, authorized compensating rollback as a forward event, never
rewrite history.

## Ballot and outcome options (not enacted)
Owner specifies outcome may accept changes or revoke mandates and roll
back. Research one combined question vs two independent questions:
A: approve/reject exact change; B: choose an explicit mandate disposition.
Do not ask whether members personally trust the incumbent board: short
rotating mandates may not allow personal trust to develop, and unfamiliarity
or uncertainty is not an affirmative decision to revoke a mandate.
Candidate authoritative Ukrainian wording (subject to neutral usability
review and formal approval):
A: «Чи підтримуєте ви запропоновану правлінням зміну правил Віче?»
Options: «Підтримую»; «Не підтримую»; «Утримуюся».
B: «Яке рішення слід ухвалити щодо мандатів чинного правління?»
Options: «Зберегти мандати до завершення встановленого строку»;
«Достроково припинити мандати та провести нове жеребкування»;
«Утримуюся».
Neither substantive answer is preselected. Display both choices with
equal prominence and explain consequences neutrally. Recall requires
an affirmative valid outcome under the previously ratified rule; a lack
of expressed trust, abstention, absence or inconclusive vote is not
automatically a recall. The choice to retain does not extend any mandate.
Two-question candidate allows independent community judgment: reject
change but retain board; approve change and retain board; reject change
and recall board; approve change and recall board (activation timing
requires explicit policy, e.g. replacement board review, not assumed).
If owner prefers a linked outcome (rejection automatically recalls),
define explicitly before implementation. Insufficient participation,
invalid proof or unresolved appeal does not amount to ratification or
automatic recall. No numeric community threshold inferred from 3/4
board rule. Define denominator, eligible membership age/assurance,
quorum, abstention, threshold, duration, appeal, conflicts and finality
under previously ratified rules. Do not call turnout a representative
population sample. Secret/confidential ballot design must allow unique
eligible response and independent aggregate verification without public
identity-choice mapping. No public raw voter list. Disclose actual
denominator/counts, invalid/abstain status where applicable, and privacy
limits; test coercion/privacy risks before choosing protocol.

## Recall and continuity
Valid binding no-confidence under ratified rule revokes affected board
mandates and initiates independent replacement sortition under last
trusted rules; does not require or prove technical compromise, wrongdoing,
or criminal conduct. Define caretaker/emergency authority and scope
before launch; board cannot veto finalized outcome. Only revoke internal
Viche mandates, not public offices or membership rights. Preserve
unaffected civic outputs and legal signatures. Evidence-confirmed
compromise path from FR-050 remains available and distinct.
Record public-safe review policy, proposal, board tally, eligibility
commitment, aggregate outcome, appeal and replacement/activation/
compensation proof linked to witnessed checkpoint. Independent signer
and verifier must validate prior-policy review proof, not trust app flag.
During outage or unresolved dispute, no unauthorized critical activation.

## Test cases
Qualified approval creates review exactly once; unauthorized threshold
amendment rejected before review; direct activation, changed proposal,
new eligibility rules, reclassification, delayed/suppressed trigger,
duplicate ballot, tampered tally, early closure, insufficient turnout,
privacy leak, stale/concurrent successor rejected. Valid approval,
rejection, recall and mixed outcomes follow ratified policy; no-confidence
draw and compensating rollback preserve old witnessed history. External
witness and signer reject unapproved activation even with valid build
and board signature. Exercise with synthetic membership via GitHub Actions.
