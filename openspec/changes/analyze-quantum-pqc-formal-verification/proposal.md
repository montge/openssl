# Proposal: Analysis of OpenSSL Post-Quantum Cryptography & Formal Verification Status

## Rationale

NIST finalized its first set of post-quantum cryptography (PQC) standards in 2024
(FIPS 203, 204, 205). Organizations migrating to quantum-resilient cryptography need
to understand what OpenSSL supports natively, what requires external providers, and
what assurance methods are in place. Additionally, formal verification of
cryptographic implementations is increasingly expected for high-assurance environments.

## Scope

1. **Inventory all PQC algorithms** implemented natively in OpenSSL 4.0.0-dev
2. **Map hybrid key exchange** schemes available for TLS 1.3
3. **Assess formal verification** status (SPIN, TLA+, LEAN4, Coq, F*, etc.)
4. **Identify gaps** where PQC algorithms or formal verification are absent
5. **Document external provider** integration paths (OQS Provider)

## Out of Scope

- Performance benchmarking of PQC algorithms
- Compliance audit against specific regulatory frameworks
- Implementation of new PQC algorithms or verification proofs

## Expected Outcome

A structured analysis (OpenSpec format) documenting the current state of quantum
resilience and formal verification in OpenSSL, with actionable findings for
downstream consumers planning PQC migration.
