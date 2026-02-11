# Design: OpenSSL PQC & Formal Verification Analysis

## Architecture Overview

OpenSSL 4.0.0-dev implements post-quantum cryptography through its **EVP Provider
framework**, which cleanly separates algorithm implementations from the API layer.

```
┌─────────────────────────────────────────────────────────┐
│                    Application Layer                     │
│              (EVP API: EVP_PKEY, EVP_KEM, etc.)         │
├─────────────────────────────────────────────────────────┤
│                    Provider Interface                    │
│         (OSSL_DISPATCH / OSSL_ALGORITHM tables)         │
├──────────┬──────────┬──────────┬────────────────────────┤
│  ML-KEM  │  ML-DSA  │  SLH-DSA │  Hybrid (MLX-KEM)     │
│ Provider │ Provider │ Provider │  Provider              │
├──────────┴──────────┴──────────┴────────────────────────┤
│              Core Crypto Implementations                 │
│  crypto/ml_kem/  crypto/ml_dsa/  crypto/slh_dsa/       │
├─────────────────────────────────────────────────────────┤
│              External: OQS Provider (optional)           │
│              oqs-provider/ → liboqs                      │
└─────────────────────────────────────────────────────────┘
```

## Key Design Decisions in OpenSSL PQC

### 1. NIST-Standardized Only (Core)
OpenSSL core includes only FIPS 203/204/205 algorithms. Round 4 candidates
(FALCON, BIKE, HQC, Classic McEliece) are left to external providers (OQS).

### 2. Hybrid-First for TLS
TLS integration uses hybrid classical+PQC key exchange (e.g., X25519MLKEM768),
ensuring backward compatibility and defense-in-depth.

### 3. Multiple Key Encoding Formats
Supports seed-only, expanded, seed+expanded, and OQS-compatible formats for
interoperability during the transition period.

### 4. Provider-Based Extensibility
The EVP provider model allows external PQC algorithms (via OQS Provider) without
modifying OpenSSL core.

## Assurance Architecture

```
┌──────────────────────────────────────────────────┐
│                Assurance Layers                   │
├──────────────────────────────────────────────────┤
│  Layer 5: FIPS 140-3 Validation                  │
│  Layer 4: Static Analysis (Coverity, daily)      │
│  Layer 3: Dynamic Analysis (ASAN/UBSAN/MSAN)     │
│  Layer 2: Fuzzing (40+ targets, OSS-Fuzz CI)     │
│  Layer 1: Testing (172+ test programs)           │
├──────────────────────────────────────────────────┤
│  NOT PRESENT: Formal Verification                │
│  (No SPIN, TLA+, LEAN4, Coq, F*, SAW, etc.)     │
└──────────────────────────────────────────────────┘
```

## File Location Map

| Component            | Path                                              |
|----------------------|---------------------------------------------------|
| ML-KEM core          | `crypto/ml_kem/`                                  |
| ML-DSA core          | `crypto/ml_dsa/`                                  |
| SLH-DSA core         | `crypto/slh_dsa/`                                 |
| Hybrid KEM           | `providers/implementations/kem/mlx_kem.c`         |
| KEM providers        | `providers/implementations/kem/`                   |
| Signature providers  | `providers/implementations/signature/`             |
| Key management       | `providers/implementations/keymgmt/`               |
| HPKE                 | `crypto/hpke/`                                     |
| OQS Provider         | `oqs-provider/` (submodule)                        |
| OID definitions      | `crypto/objects/objects.txt`                       |
| Design docs          | `doc/designs/ML-KEM.md`, `ml-dsa.md`, `slh-dsa.md`|
| API docs             | `doc/man7/EVP_PKEY-ML-*.pod`, `EVP_KEM-*.pod`     |
| Fuzz targets         | `fuzz/`                                            |
| Test infrastructure  | `test/`                                            |
| CI/CD                | `.github/workflows/`                               |
