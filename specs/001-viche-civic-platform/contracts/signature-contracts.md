# Signature Contracts: Viche Civic Platform Foundation

**Purpose**: Define how Viche accepts external signatures, validates them through
a DSS-compatible compatibility layer, applies country policy modules, and creates
internal Viche attestations for platform workflows.

## Compatibility Boundary

The signature compatibility layer must be isolated from the civic workflow core.
The civic core sends documents, signature evidence, requested validation policy,
workflow context, and disclosure requirements. The compatibility layer returns a
normalized validation report and public-safe proof material.

The preferred implementation baseline is eSig DSS for eIDAS/AdES validation,
with adapters for:

| Layer | Candidate library/service |
|---|---|
| PDF | Apache PDFBox / OpenPDF |
| CMS/CAdES | BouncyCastle |
| eIDAS / AdES validation | DSS |
| Crypto primitives | OpenSSL-compatible provider boundary |
| HSM/token | PKCS#11 |
| Trust lists | DSS Trusted Lists / TSL validation |
| OCSP/CRL | DSS validation components |

## Validate External Signature

**Input**:

- signed document or detached signature reference
- document hash or canonical artifact commitment
- claimed signature format
- workflow context: mandate, resolution, correspondence, or evidence
- requested country or jurisdiction policy
- public disclosure mode

**Output**:

- validation result: accepted, rejected, indeterminate, or unsupported
- normalized signature format
- signer certificate summary
- trust source and trusted-list version where applicable
- OCSP/CRL and timestamp status
- policy module ID and version
- raw report commitment
- warnings and errors
- public-safe verification summary

**Rules**:

- Original signed artifacts must be preserved unchanged.
- Validation must separate cryptographic validity, trust-chain validity,
  revocation status, timestamp status, and policy conformance.
- Unsupported country policy must fail closed for authoritative workflows.

## Country Policy Module

**Input**:

- country or jurisdiction identifier
- accepted signature/container formats
- trust anchors and trusted-list sources
- certificate policy rules
- revocation source rules
- timestamp and long-term-validation requirements
- public-safe disclosure rules

**Output**:

- versioned policy module
- conformance fixture list
- negative fixture list
- mapping to normalized validation report fields

**Rules**:

- Ukraine-specific signature support must be implemented as a module, not as a
  civic-core fork.
- Modules must be versioned because validation outcome depends on policy at the
  time of validation.
- Policy modules must be auditable and testable with accepted and rejected
  fixture documents.

## Create Internal Signature Attestation

**Input**:

- accepted external validation report
- original document commitment
- workflow action reference
- signer or authority summary
- public disclosure mode

**Output**:

- internal Viche attestation ID
- attestation status
- linked validation report reference
- linked audit event reference
- public-safe proof summary

**Rules**:

- Internal attestations must reference external evidence; they must not rewrite
  the original signature.
- Internal attestations must not claim to be qualified signatures or seals unless
  the underlying external evidence and jurisdiction policy support that claim.
- If external validation is later revoked, corrected, or superseded, dependent
  internal attestations must show a changed or disputed state.

## Public Verification Summary

Public proof bundles containing signature material must distinguish:

- external signature validation status
- validation policy module and version
- document commitment
- internal Viche attestation status
- audit event and transparency checkpoint references
- any warnings that affect legal or procedural confidence

Public proof bundles must not expose private key material, raw identity-provider
payloads, sealed personal data, or confidential moderation facts.

## Internal member signatures versus platform attestations
A QES-signed membership agreement binds the member's own internal public key
and permitted uses; member-signed actions are not the same as server-created
internal signature attestations of external evidence. Verify proof of
possession, original QES, legal acceptance and current scoped credential
before action. Never treat internal signature as QES or import external
private key. See [member-signature-contract.md](./member-signature-contract.md).
