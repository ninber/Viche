# Threat model
Status: design baseline, not an implemented security guarantee; 2026-12-11.
See [cryptographic coverage audit](./cryptographic-coverage-audit.md).
Assets: member identity/agreements and private keys, eligibility and ballots,
mandates, governing rules, signed artifacts, source/build manifests, node
identity, journal/witness history, confidential data, recovery keys and
availability. Trust boundaries: user device/QES provider; identity vault;
authentication/session; civic API/policy; signer; CI/build; independent
witness/verifier; governance and recovery authority; federation peers.
Assume untrusted clients, network, ordinary members, compromised devices,
malicious admins/developers/integrators, corrupted board majority, compromised
signer or witness subset, outages and malicious imports. No hardware attestation
required. Fully compromised host can falsify local observations; all
independent trust roots colluding or losing continuity is residual risk.
Do not claim secrecy against compromised endpoints or detection before
witnessing. Safety goal: fail closed authoritative operations, preserve
history and distinguish unverified state; reads may remain safely labeled.
Threat/control/test mappings in audit. Review on every critical policy,
key, deployment or protocol change; retain versioned risk acceptance.
