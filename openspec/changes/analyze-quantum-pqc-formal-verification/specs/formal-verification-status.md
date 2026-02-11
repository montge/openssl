# Spec: Formal Verification Status

## Status: COMPLETE

## Summary

**OpenSSL does NOT employ formal verification techniques.** No theorem provers,
model checkers, or proof assistants are used anywhere in the codebase. OpenSSL
relies instead on a pragmatic, empirical assurance strategy.

---

## Formal Verification Tools Searched

| Tool / Framework        | File Extensions          | Found? |
|-------------------------|--------------------------|--------|
| SPIN model checker      | `.pml`, `.promela`       | No     |
| TLA+                    | `.tla`                   | No     |
| LEAN4                   | `.lean`                  | No     |
| Coq                     | `.v`                     | No     |
| Isabelle/HOL            | `.thy`                   | No     |
| F* (FStar)              | `.fst`, `.fsti`          | No     |
| CBMC (model checker)    | CBMC configs             | No     |
| SAW (Galois)            | SAW scripts              | No     |
| Cryptol                 | `.cry`                   | No     |
| EasyCrypt               | `.ec`                    | No     |
| HACL* / Vale / EverCrypt| source references        | No     |
| Project Everest         | source references        | No     |

---

## What OpenSSL Uses Instead

### A. Fuzzing (Primary Assurance Mechanism)

- **Location:** `fuzz/` directory with 40+ fuzzer targets
- **Frameworks:** LibFuzzer and AFL support
- **CI Integration:** `.github/workflows/oss-fuzz.yml` (600s per run)
- **PQC-specific fuzzers:**
  - `test/recipes/99-test_fuzz_ml-kem.t`
  - `test/recipes/99-test_fuzz_ml-dsa.t`
- **Targets include:** ASN.1 parsing, CMS, PKCS12, X.509, TLS client/server,
  DTLS, QUIC, ML-KEM, ML-DSA, SLH-DSA, EdDSA, BigNum

### B. Static Analysis

- **Coverity Scan:** Daily automated analysis (v2024.3.1)
- **CI:** `.github/workflows/static-analysis.yml`, `static-analysis-on-prem.yml`
- **On-premises infrastructure** with strict warnings and debug flags

### C. Dynamic Analysis / Sanitizers

- **Address Sanitizer (ASAN):** Memory error detection
- **Undefined Behavior Sanitizer (UBSAN):** UB detection
- **Memory Sanitizer (MSAN):** Uninitialized memory detection
- **Valgrind/Memcheck:** `NOTES-VALGRIND.md`, `util/valgrind.suppression`
- **Constant-time validation:** `OPENSSL_CONSTANT_TIME_VALIDATION` with
  Valgrind integration (472 references to constant_time patterns)

### D. FIPS 140-3 Compliance

- **Documentation:** `README-FIPS.md`
- **Design:** `doc/designs/fips_indicator.md`
- **Status:** Active FIPS 140-3 validation pathway

### E. Testing Infrastructure

- **172+ test programs** in `test/`
- **Wycheproof test vectors** for ML-DSA and SLH-DSA
- **EVP test vectors:** 30+ test data files for PQC keygen, encap/decap, sign/verify
- **Certificate chain tests:** Test certs for ML-DSA-44 server/root chains
- **CI pipelines:**
  - `ci.yml` - Primary CI with sanitizers
  - `run-checker-ci.yml` - Per-PR testing
  - `run-checker-daily.yml` - Daily comprehensive (ASAN/UBSAN)
  - `run-checker-merge.yml` - Pre-merge validation
  - `fuzz-checker.yml` - Fuzzing CI

---

## Gap Analysis: What Formal Verification Could Add

| Area                          | Current Assurance        | Formal Verification Opportunity        |
|-------------------------------|--------------------------|----------------------------------------|
| PQC algorithm correctness     | Test vectors, fuzzing    | Coq/LEAN4 proofs of spec conformance   |
| TLS state machine             | Testing, fuzzing         | TLA+ or SPIN model of protocol states  |
| Constant-time guarantees      | Valgrind checks          | ct-verif or Jasmin/EasyCrypt proofs    |
| Memory safety                 | ASAN, fuzzing            | F* / HACL* verified implementations    |
| Key management logic          | Testing                  | TLA+ specification of key lifecycle    |
| Side-channel resistance       | Manual review            | Cryptol + SAW verification             |

---

## Notable External Projects

These projects provide formally verified alternatives to portions of what
OpenSSL implements. They are NOT integrated into OpenSSL:

1. **Project Everest / HACL*** - Formally verified crypto primitives in F*
   (Curve25519, ChaCha20-Poly1305, SHA-2, AES-GCM)
2. **Jasmin** - Verified assembly implementations of crypto primitives
3. **CryptoVerif / ProVerif** - Protocol verification tools (not code-level)
4. **AWS LibCrypto (AWS-LC)** - Uses CBMC for some verification of crypto code
5. **BoringSSL** - Uses some formally verified primitives from fiat-crypto

---

## Conclusion

OpenSSL's assurance model is **empirical, not formal**. It depends on extensive
testing, fuzzing, static analysis, and sanitizers rather than mathematical proofs.
This is a recognized gap in the cryptographic community - no formal verification
has been performed on any OpenSSL algorithm implementation, including the new PQC code.
