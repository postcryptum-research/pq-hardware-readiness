# Research prototypes and server TEEs

Part of the [post-quantum hardware readiness reference](../README.md), version v0.2.

Checked: 2026-12-31 (6 rows; rows added 2026-12-31). Primary sources only unless marked "secondary". Maturity scale: Silicon / Firmware (shipped for this device) / Software-SDK / Announced / Nothing public. A research prototype is not a product statement. For the three server TEE rows, "Signs today" is the signature algorithm of the attestation report, quote or document, and "Key non-extractable" is about the attestation signing key. "Announced" is never recorded as "shipped", and silence is never read as support.

## Table

| Device / platform | Class | Main chips | Signs today | Key non-extractable | PQ signatures (maturity) | ML-KEM (maturity) | PQ secure boot / attestation | Checked |
|---|---|---|---|---|---|---|---|---|
| eth-hw-signer (leanXMSS on an STM32U585 board) | Research prototype (validator signer) | STMicroelectronics STM32U585 on a WeAct board; authors: "It is a general-purpose chip, not a certified secure element." | Bench test only: leanXMSS signatures measured on the board. Not a working signer: "It does not yet store keys, parse messages, apply duty rules or prevent leaf reuse." | No: not built. The authors list sealed keys, a permanent leaf record and rollback protection as not built; in the test the leaf counter was in RAM | **Software-SDK, experimental (bench prototype; authors: "Status: early")**: 68 leanXMSS signatures measured on 2026-12-29 at 160 MHz, "median 42 ms, range 38–71 ms over 64 in a row"; the search for the scheme's random value ran on a host laptop. Key generation is calculated by the authors, not measured: "about 11 days per key", "so keys are made on an offline computer". "Don't use it with real validator keys." | Not stated in the pages read | Not built: secure boot and signed updates are in the authors' list of what is not built | 2026-12-31 |
| tz-eth-signer (Arm TrustZone / OP-TEE) | Research prototype (remote signer in a TEE; no device) | None named: software for Arm TrustZone under OP-TEE. No vendor and no device; the evidence named in the release notes is QEMU with emulated storage | BLS12-381 (Ethereum validator keys). Experimental leanXMSS code, off in default builds | Design: the keys are kept inside Arm TrustZone under OP-TEE. Not shown on hardware: the rc.3 notes say the release "does **not** extend to physical-board production sign-off." | **Software-SDK, experimental (pre-release, source only; post-quantum path off by default; no hardware evidence)**: leanXMSS behind a feature gate; "`tz_v5::production_pq_enabled()` is hardcoded to **`false`**". Releases v0.5.0-rc.1 to rc.4 (2026-12-21 to 2026-12-28) are source-only pre-releases with no assets | Not stated in the pages read | Not stated in the pages read | 2026-12-31 |
| Zirah (ML-DSA-65 on an STM32F407 with an ATECC608) | Academic prototype | STMicroelectronics STM32F407 microcontroller; Microchip ATECC608 | ML-DSA-65 on the microcontroller and ECDSA P-256 from the ATECC608, over the same digest (per the abstract) | No for the ML-DSA-65 key: "that key sits in ordinary flash behind readout protection, and on an earlier board, before that protection was enabled, a debugger copied it out". ECDSA P-256 key: in the ATECC608; not checked further in this version | **Software-SDK, research prototype**: ML-DSA-65 signing on the microcontroller; "At 168 MHz the masked signature took a median of 157 ms over 20 runs and a complete signing operation under 0.8 s". The author: "the leakage results come from an instruction-level emulator and nothing here is certified". Only the abstract was read | Not stated in the abstract | Not stated in the abstract | 2026-12-31 |
| AMD SEV-SNP (attestation) | Server TEE | AMD EPYC processors; the attestation report is signed by the SNP firmware | Attestation report: "ECDSA P-384 with SHA-384", the only signing algorithm encoded in the firmware ABI specification ("All other encodings are reserved."). Signing key: VCEK, or VLEK as an alternative | Not checked in this version. The specification read says the VCEK is "derived from chip-unique secrets and a TCB_VERSION" and the VLEK "is derived from a seed maintained by the AMD Key Derivation Service (KDS)"; it was not read for a statement on export | **Nothing public** for a post-quantum attestation signature. The firmware ABI specification (Rev. 1.58, May 2025) encodes ECDSA P-384 with SHA-384 only | Not checked in this version | Nothing public on the attestation report or its certificates. AMD's SEV developer page lists under AMD EPYC 9006 "Integrated Caliptra Post Quantum computing (PQC) support (LMS only)"; the page does not say what the LMS support signs | 2026-12-31 |
| Intel TDX and SGX (attestation) | Server TEE | Intel Xeon processors (family named in the Intel piece cited below); the quote is signed by a Quoting Enclave, an Intel SGX enclave, for Intel TDX too | Quote: ECDSA on P-256. Intel SGX: the Quoting Enclave generates "a 256 bit ECC signing key. The key is on the p256 curve." Intel TDX: quote signature type "ECDSA P-256"; attestation key type "3 (ECDSA-384-with-P-384 curve)" is listed as "currently not supported" | Not checked in this version. The Intel SGX document read says the attestation key "is derived from the QE seal key at the current TCB level"; it was not read for a statement on export | **Nothing public** for a post-quantum attestation signature. An Intel newsroom opinion piece (2026-10-09): "Intel continues to invest in Intel TDX enhancements, including trusted I/O with Intel TDX Connect, post-quantum cryptography and enhanced attestation, to help customers protect increasingly sensitive workloads." No algorithm, no date. The same piece says the Xeon platform code-named Diamond Rapids "will be the last to include Intel SGX" | Not checked in this version | Nothing public | 2026-12-31 |
| AWS Nitro Enclaves (attestation) | Server TEE | Not checked in this version | Attestation document: a COSE_Sign1 object with protected header algorithm -35, which AWS labels ECDSA 384 ("{1: -35}, /* This is equivalent with {algorithm: ECDS 384} */", AWS's spelling) | Not checked in this version | **Nothing public** for a post-quantum attestation signature. No post-quantum text on the page read | Not checked in this version | Nothing public | 2026-12-31 |

Arm CCA: not checked in this version (the Arm specification was not read).

A server TEE does not hold a user's signing key as a device row does, but a signer that runs inside one is trusted through the TEE's attestation signature. No vendor page read states a post-quantum attestation signature.

## Sources per row

The date in parentheses is the date of the source where the page shows one ("undated" when it shows none). All source lines below were read on 2026-12-31.

### eth-hw-signer (leanXMSS on an STM32U585 board)

Checked: 2026-12-31. Row added on that date.

- https://research.lido.fi/t/12354 (the project's own grant proposal, 2026-12-29; read 2026-12-31): open firmware for an Ethereum validator signer on a WeAct board with an STMicroelectronics STM32U585; a proposal with a bench measurement, not a product. "It is a general-purpose chip, not a certified secure element."
  - Measured (2026-12-29, STM32U585 at 160 MHz): 68 leanXMSS signatures; "median 42 ms, range 38–71 ms over 64 in a row"; the board's own share is 35 ms; the search for the scheme's random value ran on a host laptop.
  - Calculated by the authors, not measured: "about 68 in 3 s"; key generation with its tree "about 11 days per key", "so keys are made on an offline computer".
  - Not built: message parsing, duty rules, a permanent leaf record, rollback protection, sealed keys, secure boot, signed updates. In the test the leaf counter was in RAM: "after each of three resets it signed the same first message on the same first leaf: 68 signatures, 65 leaves."
- https://github.com/Vany/eth-hw-signer (project repository, README; read 2026-12-31): "Status: early. ... It does not yet store keys, parse messages, apply duty rules or prevent leaf reuse. Don't use it with real validator keys."
- Not an STMicroelectronics statement.
- ML-KEM: no mention in the two pages above.

### tz-eth-signer (Arm TrustZone / OP-TEE)

Checked: 2026-12-31. Row added on that date.

- https://github.com/kannon007/tz-eth-signer (README of v0.5.0-rc.4, undated; repository created 2026-12-13; read 2026-12-31): an individual's open-source Rust remote signer for Ethereum validators that keeps BLS12-381 keys, and experimental leanXMSS code, inside Arm TrustZone under OP-TEE. No vendor and no device. The post-quantum path is off in default builds: "`tz_v5::production_pq_enabled()` is hardcoded to **`false`**".
- https://github.com/kannon007/tz-eth-signer/releases (2026-12-21 to 2026-12-28; read 2026-12-31): releases v0.5.0-rc.1 to rc.4 are source-only pre-releases with no assets. The evidence named in the release notes is QEMU with emulated storage, not a physical board; the rc.3 notes say the release "does **not** extend to physical-board production sign-off."
- ML-KEM, secure boot: no statement found in the two pages above.

### Zirah (ML-DSA-65 on an STM32F407 with an ATECC608)

Checked: 2026-12-31. Row added on that date.

- https://arxiv.org/abs/2611.08200 (arXiv, one author, submitted 2026-11-05; read 2026-12-31): an academic prototype of a hardware signer. Only the abstract was read.
  - Signs: ML-DSA-65 on the microcontroller and ECDSA P-256 from the ATECC608 over the same digest.
  - Key: "The ATECC608 can neither store the 4,032-byte ML-DSA-65 key nor compute with it, so that key sits in ordinary flash behind readout protection, and on an earlier board, before that protection was enabled, a debugger copied it out".
  - Reported: "At 168 MHz the masked signature took a median of 157 ms over 20 runs and a complete signing operation under 0.8 s".
  - Qualifier: "the leakage results come from an instruction-level emulator and nothing here is certified".
- Not an STMicroelectronics or Microchip statement.

### AMD SEV-SNP (attestation)

Checked: 2026-12-31. Row added on that date.

- https://www.amd.com/content/dam/amd/en/documents/developer/56860.pdf (vendor specification "SEV Secure Nested Paging Firmware ABI Specification", Publication # 56860, Revision 1.58, Issue Date May 2025; read 2026-12-31)
  - Signs (Chapter 10, "APPENDIX: Digital Signatures"): "The SNP firmware uses digital signatures to sign objects such as the attestation report and to validate signatures such as the ID block."
  - Signs (Table 139, "Encoding for Signing Algorithms"): "ECDSA P-384 with SHA-384" with encoding "1h"; "All other encodings are reserved." Table 140 lists one curve, "P-384".
  - Signs (attestation report structure): field SIGNATURE_ALGO, "The signature algorithm used to sign this report."; field SIGNATURE, "Signature of bytes 0h to 29Fh inclusive of this report."
  - Key (section 2.3): "The Versioned Chip Endorsement Key (VCEK) is an attestation signing key derived from chip-unique secrets and a TCB_VERSION."
  - Key (section 3.7): "A Versioned Loaded Endorsement Key (VLEK) is a versioned Elliptic Curve Digital Signature Algorithm (ECDSA) P-384 signing key certified by AMD and used by SNP firmware to sign attestation reports as an alternative to the VCEK. While the VCEK is derived from a chip-unique seed, the VLEK is derived from a seed maintained by the AMD Key Derivation Service (KDS)."
  - No post-quantum algorithm is encoded in Rev. 1.58. A later revision was not looked for.
- https://www.amd.com/en/developer/sev.html (vendor developer page, undated; read 2026-12-31): under AMD EPYC 9006, "Integrated Caliptra Post Quantum computing (PQC) support (LMS only)". The page does not say what the LMS support signs and says nothing on the attestation report or its certificates.
- Not checked in this version: whether the VCEK or VLEK can leave the processor (the specification was not read for a statement on export); the algorithms of the certificates above the VCEK (ASK, ARK); ML-KEM.

### Intel TDX and SGX (attestation)

Checked: 2026-12-31. Row added on that date.

- https://download.01.org/intel-sgx/latest/dcap-latest/linux/docs/Intel_SGX_ECDSA_QuoteLibReference_DCAP_API.pdf (vendor document "Intel Software Guard Extensions (Intel SGX) Data Center Attestation Primitives: ECDSA Quote Library API", Rev Production, September 2026; read 2026-12-31)
  - Signs: "The ECDSA Quoting library contains an ECDSA-based Quoting Enclave (QE) that uses a FIPS 186-4 and RFC 6090 compliant algorithm to generate a 256 bit ECC signing key. The key is on the p256 curve."
  - Signs: the libraries "generate the attestation evidence using an ECDSA Attestation Key to sign an identity Report of an Intel® SGX enclave of an application. The signed Report is called an attestation Quote."
  - Key: "The ECDSA Attestation key is derived from the QE seal key at the current TCB level. This allows the QE to regenerate the same attestation key without requiring persistent storage."
- https://download.01.org/intel-sgx/latest/dcap-latest/linux/docs/Intel_TDX_DCAP_Quoting_Library_API.pdf (vendor document "Intel Trust Domain Extensions Data Center Attestation Primitives (Intel TDX DCAP): Quote Generation Library and Quote Verification Library", Rev 0.9, July 2026; read 2026-12-31)
  - Signs: "The released versions of the libraries use ECDSA-based Attestation Keys."
  - Signs: "the TDQE uses a FIPS 186-4 and RFC 6090 compliant algorithm to generate the Attestation Key (AK)—a 256-bit, asymmetric ECC key on the p256 curve."
  - Signs (Appendix A.3.8, "ECDSA 256-bit Quote Signature Data Structure – Version 4"): Quote Signature, type "ECDSA P-256 Signature": "ECDSA signature over the Header and the TD Quote Body calculated using the private part of the Attestation Key generated by the Quoting Enclave."
  - Signs (quote header, attestation key type, supported values): "2 (ECDSA-256-with-P-256 curve)" and "3 (ECDSA-384-with-P-384 curve) (Note: currently not supported)".
  - Chips: the glossary entry for the TD Quoting Enclave (TDQE) reads "By default, an Intel® SGX enclave signed by Intel"; "Note that SGX enclaves cannot be started inside the TD".
  - No post-quantum algorithm is named in either document.
- https://intel.com/content/www/us/en/newsroom/opinion/confidential-computing-growing-momentum-sharpened-focus.html (vendor newsroom opinion piece, 2026-10-09; read 2026-12-31): "Intel continues to invest in Intel TDX enhancements, including trusted I/O with Intel TDX Connect, post-quantum cryptography and enhanced attestation, to help customers protect increasingly sensitive workloads." No algorithm, no date. The same piece says the Xeon platform code-named Diamond Rapids "will be the last to include Intel SGX".
- Not checked in this version: whether the attestation key or the Provisioning Certification Key can leave the platform (the documents were not read for a statement on export); the algorithms of the PCK certificate chain; ML-KEM.

### AWS Nitro Enclaves (attestation)

Checked: 2026-12-31. Row added on that date.

- https://docs.aws.amazon.com/enclaves/latest/user/verify-root.html (vendor documentation, undated; read 2026-12-31): the attestation document is a COSE_Sign1 object with protected header algorithm -35, which AWS labels ECDSA 384: "{1: -35}, /* This is equivalent with {algorithm: ECDS 384} */" (AWS's spelling). No post-quantum text on the page.
- Not checked in this version: the chips; where the attestation signing key is held and whether it can leave; ML-KEM.

### Arm CCA (not a row)

Not checked in this version (the Arm specification was not read).
