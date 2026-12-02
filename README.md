🇬🇧 **English** | 🇹🇷 [Türkçe](README.tr.md)

# Post-Quantum Cryptography & Lattice-Based Cryptosystems
### From Shor's Threat to NIST FIPS 203 (ML-KEM) and FIPS 204 (ML-DSA) Standards

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![NIST PQC](https://img.shields.io/badge/Standards-FIPS_203_%7C_FIPS_204-blue.svg)]()

A comprehensive mathematical and architectural review examining the vulnerability of classical public-key infrastructure (RSA, Diffie-Hellman, ECC) against quantum computers and detailing the mathematical foundations, performance evolution, and standardization of lattice-based post-quantum cryptography.

📄 **[Download Full Technical Report (PDF - Turkish)](Kuantum_Sonrasi_Kriptografi_ve_Kafes_Tabanli_Kriptosistemler_Rapor_TR.pdf)**

---

## 📌 Key Topics Covered

* **The Quantum Threat & Mosca's Theorem:** Polynomial-time breaking of RSA/ECC via Shor's Algorithm ($O((\log N)^3)$), *Harvest Now, Decrypt Later (HNDL)* attack models, and physical precision (decoherence) bottlenecks.
* **Symmetric Resilience:** Security margins of AES-256 and SHA3-512 against Grover's square-root speedup ($\sqrt{N}$).
* **Comparative Analysis of PQC Families:** Evaluation of Hash-Based, Code-Based, Multivariate, Isogeny-Based, and Lattice-Based candidates across the NIST standardization process.
* **Lattice Theory & Hard Problems:** Good vs. Bad basis asymmetry via unimodular transformations ($B' = B \cdot U$), Shortest Vector Problem (SVP), Closest Vector / Bounded Distance Decoding (CVP/BDD), and Ajtai's worst-case to average-case reduction.
* **Evolution to Module-LWE:** Transition from Standard LWE ($O(n^2)$) to Ring-LWE ($O(n \log n)$ via NTT) and Module-LWE ($k \times k$ polynomial modules with $n=256$).
* **NIST Official Standards (August 2024):** Architectural deep dive into **FIPS 203 (ML-KEM / CRYSTALS-Kyber)** with Fujisaki-Okamoto transform and **FIPS 204 (ML-DSA / CRYSTALS-Dilithium)** with Fiat-Shamir with Aborts (Rejection Sampling).
* **Hybrid Deployment & Hardware Security:** Industry transition via `X25519 + ML-KEM-768` in TLS 1.3, FPGA/ASIC NTT accelerators, and constant-time countermeasures against Side-Channel Attacks (SCA).

---

## 📊 PQC Families Comparison

| PQC Family | Representative Scheme | Use Case | Key / Signature Size | Status & Assessment |
| :--- | :--- | :--- | :--- | :--- |
| **Hash-Based** | SPHINCS+ (SLH-DSA) | Digital Signature | Very Large Signature (17–40 KB) | Standardized (FIPS 205); conservative security, slow signing |
| **Code-Based** | Classic McEliece | Encryption / KEM | Huge Public Key (~1 MB) | Secure since 1978, impractical PK size for standard web TLS |
| **Multivariate** | Rainbow | Digital Signature | Small Signature, Large PK | **Broken** in 53 hours on a standard laptop (2022) |
| **Isogeny-Based** | SIKE | Encryption / KEM | Smallest Footprint (~330 B) | **Broken** in 1 hour via Castryck-Decru attack (2022) |
| **Lattice-Based** | **ML-KEM & ML-DSA** | **KEM & Signature** | **Balanced (1–3 KB)** | **Primary NIST Standards (FIPS 203 & 204); fast & compact** |

---

## 📐 Classical vs. NIST PQC Size Benchmark

| Algorithm | Mathematical Foundation | Public Key | Ciphertext / Signature | Quantum Security |
| :--- | :--- | :---: | :---: | :--- |
| **ECC P-256** | Elliptic Curve DLP | 64 B | 64 B (Sig) | ❌ Broken (Shor) |
| **RSA-2048** | Integer Factorization | 256 B | 256 B (CT/Sig) | ❌ Broken (Shor) |
| **ML-KEM-768 (FIPS 203)** | Module-LWE | 1,184 B | 1,088 B (CT) | ✅ Secure (NIST Level 3) |
| **ML-DSA-65 (FIPS 204)** | Module-LWE & Module-SIS | 1,952 B | 3,309 B (Sig) | ✅ Secure (NIST Level 3) |
| **SPHINCS+-128f (FIPS 205)** | Stateless Hash (SHA/SHAKE) | 32 B | 17,088 B (Sig) | ✅ Secure (NIST Level 1) |

---

## 📁 Repository Structure

```text
pqc-lattice-cryptography-review/
├── README.md                                                                 # English overview and architectural summary
├── README.tr.md                                                              # Turkish overview and architectural summary
└── Kuantum_Sonrasi_Kriptografi_ve_Kafes_Tabanli_Kriptosistemler_Rapor_TR.pdf # Full 20-page PDF technical report
```

---

## 👤 Author & Academic Context

* **Author:** Hüseyin Arda Hoşcan
* **Program:** M.Sc. in Cybersecurity, Institute of Graduate Studies — Istanbul University-Cerrahpaşa
* **Course:** SBRG7000 – Cryptography (November 2026)

## 📄 License

[![License: CC BY-NC-ND 4.0](https://img.shields.io/badge/License-CC_BY--NC--ND_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-nd/4.0/)
This work is licensed under a [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License (CC BY-NC-ND 4.0)](https://creativecommons.org/licenses/by-nc-nd/4.0/).


