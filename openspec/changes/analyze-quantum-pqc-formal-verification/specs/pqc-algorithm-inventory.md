# Spec: Post-Quantum Cryptography Algorithm Inventory

## Status: COMPLETE

## Findings

### Native PQC Implementations (OpenSSL 4.0.0-dev)

OpenSSL includes **full native implementations** of all three NIST-standardized
post-quantum algorithms:

---

### 1. ML-KEM (Module-Lattice-Based Key Encapsulation) - FIPS 203

| Variant     | Security | Public Key | Private Key | Shared Secret |
|-------------|----------|------------|-------------|---------------|
| ML-KEM-512  | 128-bit  | 800 bytes  | 1632 bytes  | 32 bytes      |
| ML-KEM-768  | 192-bit  | 1184 bytes | 2400 bytes  | 32 bytes      |
| ML-KEM-1024 | 256-bit  | 1568 bytes | 3168 bytes  | 32 bytes      |

- **Source:** `crypto/ml_kem/ml_kem.c` (70KB implementation)
- **Provider:** `providers/implementations/kem/ml_kem_kem.c`
- **Key mgmt:** `providers/implementations/keymgmt/ml_kem_kmgmt.c`
- **Encoders:** `crypto/ml_kem/` (DER/PKCS#8, seed-based, expanded, OQS formats)
- **Design doc:** `doc/designs/ML-KEM.md`
- **API doc:** `doc/man7/EVP_PKEY-ML-KEM.pod`, `doc/man7/EVP_KEM-ML-KEM.pod`

---

### 2. ML-DSA (Module-Lattice-Based Digital Signature) - FIPS 204

| Variant    | Security | Public Key | Private Key | Signature |
|------------|----------|------------|-------------|-----------|
| ML-DSA-44  | 128-bit  | 1312 bytes | 2560 bytes  | ~2420 bytes |
| ML-DSA-65  | 192-bit  | 1952 bytes | 4032 bytes  | ~3309 bytes |
| ML-DSA-87  | 256-bit  | 2592 bytes | 4896 bytes  | ~4627 bytes |

- **Source:** `crypto/ml_dsa/` (16 files)
  - `ml_dsa_sign.c` - Signature operations
  - `ml_dsa_key.c` - Key management
  - `ml_dsa_ntt.c` - Number Theoretic Transform
  - `ml_dsa_sample.c` - Sampling algorithms
  - `ml_dsa_key_compress.c` - Key compression
  - `ml_dsa_matrix.c` - Matrix operations
- **Provider:** `providers/implementations/signature/ml_dsa_sig.c`
- **Key mgmt:** `providers/implementations/keymgmt/ml_dsa_kmgmt.c`
- **Encoders:** `crypto/ml_dsa/ml_dsa_encoders.c` (31KB)
- **Design doc:** `doc/designs/ml-dsa.md`
- **API doc:** `doc/man7/EVP_PKEY-ML-DSA.pod`, `doc/man7/EVP_SIGNATURE-ML-DSA.pod`

---

### 3. SLH-DSA (Stateless Hash-Based Digital Signature) - FIPS 205

12 variants supported across SHA2/SHAKE hash functions and Small/Fast modes:

| Variant              | Public Key | Private Key | Sig Size (bytes) |
|----------------------|------------|-------------|-------------------|
| SLH-DSA-SHA2-128s    | 32 bytes   | 64 bytes    | 7856              |
| SLH-DSA-SHA2-128f    | 32 bytes   | 64 bytes    | 17088             |
| SLH-DSA-SHA2-192s    | 48 bytes   | 96 bytes    | 16224             |
| SLH-DSA-SHA2-192f    | 48 bytes   | 96 bytes    | 35664             |
| SLH-DSA-SHA2-256s    | 64 bytes   | 128 bytes   | 29792             |
| SLH-DSA-SHA2-256f    | 64 bytes   | 128 bytes   | 49856             |
| SLH-DSA-SHAKE-128s   | 32 bytes   | 64 bytes    | 7856              |
| SLH-DSA-SHAKE-128f   | 32 bytes   | 64 bytes    | 17088             |
| SLH-DSA-SHAKE-192s   | 48 bytes   | 96 bytes    | 16224             |
| SLH-DSA-SHAKE-192f   | 48 bytes   | 96 bytes    | 35664             |
| SLH-DSA-SHAKE-256s   | 64 bytes   | 128 bytes   | 29792             |
| SLH-DSA-SHAKE-256f   | 64 bytes   | 128 bytes   | 49856             |

- **Source:** `crypto/slh_dsa/` (11 files)
  - `slh_dsa.c` - Core algorithm
  - `slh_wots.c` - Winternitz OTS
  - `slh_xmss.c` - Extended Merkle Signature Scheme
  - `slh_fors.c` - Forest of Random Subsets
  - `slh_hypertree.c` - Merkle tree operations
  - `slh_hash.c` - Hash operations
  - `slh_adrs.c` - Address structure handling
- **Provider:** `providers/implementations/signature/slh_dsa_sig.c`
- **Key mgmt:** `providers/implementations/keymgmt/slh_dsa_kmgmt.c`
- **Design doc:** `doc/designs/slh-dsa.md`
- **API doc:** `doc/man7/EVP_PKEY-SLH-DSA.pod`, `doc/man7/EVP_SIGNATURE-SLH-DSA.pod`

---

### 4. Hybrid Key Exchange (Classical + PQC for TLS)

| Hybrid Scheme        | Classical Component | PQC Component |
|----------------------|---------------------|---------------|
| X25519MLKEM768       | X25519              | ML-KEM-768    |
| X448MLKEM1024        | X448                | ML-KEM-1024   |
| SecP256r1MLKEM768    | P-256 (NIST)        | ML-KEM-768    |
| SecP384r1MLKEM1024   | P-384 (NIST)        | ML-KEM-1024   |

- **Source:** `providers/implementations/kem/mlx_kem.c` (12.6KB)
- **Key mgmt:** `providers/implementations/keymgmt/mlx_kmgmt.c`
- **Header:** `providers/implementations/include/prov/mlx_kem.h`

---

### 5. Standards Conformance

| Standard   | Description                              | Status      |
|------------|------------------------------------------|-------------|
| FIPS 203   | ML-KEM                                   | Implemented |
| FIPS 204   | ML-DSA                                   | Implemented |
| FIPS 205   | SLH-DSA                                  | Implemented |
| RFC 9180   | HPKE (Hybrid Public Key Encryption)      | Implemented |
| RFC 9629   | CMS KEMRecipientInfo                     | Implemented |
| RFC 9814   | SLH-DSA in X.509 certificates            | Implemented |
| RFC 9882   | ML-DSA in X.509 certificates             | Implemented |

---

### 6. Algorithms NOT Natively Implemented

These algorithms are **not** in OpenSSL core but may be available via OQS Provider:

- FALCON / FN-DSA (NIST Round 4 candidate)
- BIKE (NIST Round 4 candidate)
- HQC (NIST Round 4 candidate)
- Classic McEliece (NIST Round 4 candidate)
- FrodoKEM
- NTRU (superseded)
- SABER (eliminated)

**OQS Provider submodule:** `oqs-provider/` (references `https://github.com/open-quantum-safe/oqs-provider.git`)

---

### 7. OID Registrations

From `crypto/objects/objects.txt`:
```
sigAlgs 17-19:  ML-DSA-44, ML-DSA-65, ML-DSA-87
sigAlgs 20-31:  SLH-DSA variants (SHA2 and SHAKE)
sigAlgs 32-46:  Hash-based composite signatures (Hash-ML-DSA, Hash-SLH-DSA)
nistKems 1-3:   ML-KEM-512, ML-KEM-768, ML-KEM-1024
```
