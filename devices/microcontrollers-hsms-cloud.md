# Microcontrollers, HSMs and cloud key services

Part of the [post-quantum hardware readiness reference](../README.md), version v0.1.

Checked 2026-12-14. Primary sources only unless marked "secondary". Maturity scale for devices: Silicon / Firmware / Software-SDK / Announced / Nothing public. For cloud services: GA / Preview / Announced / Nothing public.

## Table

| Device / service | Class | Signs today (wallet-relevant) | Key non-extractable | PQ signatures (maturity) | ML-KEM (maturity) | PQ secure boot / certs | Checked |
|---|---|---|---|---|---|---|---|
| Espressif ESP32 family | Microcontroller (DIY/open wallets) | Hardware ECDSA peripheral with P-192, P-256, P-384 (documented for ESP32-C5); secp256k1 is not in that hardware curve list. Secure Boot V2 uses RSA-3072 or ECDSA-P256, depending on chip. | Classical: yes for the ECDSA peripheral key in eFuse, "not readable by software" (ESP32-C5). PQ keys: no, "no eFuse-backed storage". | **Software-SDK (evaluation).** esp-pqc component (liboqs) with ML-DSA (ML-DSA-65 named), runs on the CPU; vendor: "experimentation and evaluation only". No PQ hardware. | **Software-SDK (evaluation).** ML-KEM-768; hybrid X25519MLKEM768 in TLS 1.3. | **Experimental ML-DSA-65 check in the 2nd-stage bootloader** (ESP32-C3, C5, C6), placed in front of classical Secure Boot V2; the ROM verifies classical signatures only. No PQ certifications stated. | 2026-12-14 (vendor blog 2026-10-14) |
| Raspberry Pi RP2350 and RP2040 | Microcontroller (DIY/open wallets) | No signing hardware. RP2350 boot ROM verifies secp256k1 ECDSA with SHA-256 (secure boot); RP2350 has a SHA-256 accelerator. Pico SDK wraps mbedtls (software). RP2040 datasheet describes no secure boot, OTP or crypto hardware (search below). | No hardware signing-key store stated. RP2350 OTP holds boot-key fingerprints and an optional boot decryption key. | **Nothing public.** No PQ term in the RP2350 datasheet (build 19/11/2026) or RP2040 datasheet (build 19/11/2026); no official Raspberry Pi page on Pico PQ support found. | **Nothing public** (same searches). | RP2350 secure boot: secp256k1 ECDSA (classical), no PQ option documented. RP2040: no secure boot documented. No PQ certifications. | 2026-12-14 |
| STMicroelectronics STM32H7 (X-CUBE-CRYPTOLIB; X-CUBE-PQC) | Microcontroller (DIY/open wallets) | Software library X-CUBE-CRYPTOLIB: ECDSA over NIST P-curves and a curve ST labels "NIST-K P-256" (the data brief does not name secp256k1); EdDSA Ed25519. | No hardware key store for wallet keys stated. | **Software-SDK.** X-CUBE-CRYPTOLIB v5 (data brief Rev 14, June 2026) adds ML-DSA keygen/sign/verify plus LMS and XMSS verification; STM32H7 series is in scope. NIST CAVP A8601/A8602 (Cortex-M7, first validated 2026-06-17) list ML-DSA. The earlier X-CUBE-PQC package targets STM32H563xx only. | **Software-SDK.** ML-KEM keygen/encaps/decaps in the same library; CAVP A8601/A8602 (Cortex-M7) list ML-KEM. | No PQ secure boot found for STM32H7. ST describes LMS/XMSS verification as "mainly for secure boot code authentication" (library feature, documented on STM32H563xx). Certs: CAVP algorithm validation only; no FIPS 140-3 module certificate stated. | 2026-12-14 |
| Raspberry Pi Linux boards (OpenSSL 3.5+) | Single-board computer (software) | Software via OpenSSL: secp256k1, P-256, Ed25519 (and others). | No. No secure element or TPM mentioned; a device-unique secret in OTP is "protected by software mechanisms". | **Software-SDK.** OpenSSL 3.5+: ML-DSA-44/65/87 and SLH-DSA (12 parameter sets). Raspberry Pi OS Trixie is based on Debian 13, whose openssl package is 3.5.10. | **Software-SDK.** OpenSSL 3.5+: ML-KEM-512/768/1024. | Secure boot uses an RSA 2048-bit key (classical). No PQ secure boot; no PQ certification for this stack. | 2026-12-14 |
| Entrust nShield (5s, 5c; Solo XC, Connect XC) | HSM | secp256k1 is a named curve pre-coded in firmware (in FIPS 140 Level 3 Security Worlds, ECDSA on secp256k1 "forbidden before V13.8"); NIST P-256; Ed25519. | Yes. Application keys outside the HSM exist only as key blobs "encrypted using the Security World key". | **Firmware.** ML-DSA-44/65/87 (pure from firmware v13.7, pre-hash from v13.8) and SLH-DSA (from v13.8); always enabled on nShield 5, feature license needed on XC. CAVP for ML-DSA, ML-KEM, SLH-DSA per vendor (secondary report, 2025-09-15). | **Firmware.** ML-KEM-512/768/1024 from firmware v13.8 (nCore; JCE added in Security World 13.9.9). | PQ needs firmware v13.8+. The 13.9.9 release notes (2026-10-30) list the "Latest FIPS Certified nShield 5s 13.4 firmware", so PQ firmware is not yet the FIPS-certified line; firmware submitted to CMVP per vendor (secondary, 2025-09). No PQ-signed firmware or secure boot found. | 2026-12-14 |
| Thales Luna HSM 7 (and Luna T-Series) | HSM | secp256k1, Ed25519, P-256 (listed in Luna 7 ECC curve reference). | Yes by default: CKA_EXTRACTABLE defaults to FALSE for generated private keys. | **Firmware.** ML-DSA native from Luna firmware 7.9.0 (announced 2025-07-29); docs mark CKM_ML_DSA "FIPS approved? Yes" for firmware 7.9.0+. | **Firmware.** ML-KEM from firmware 7.9.0 (CKM_ML_KEM). | Luna K7 FIPS 140-3 L3 certificate #4684 covers firmware 7.8.4 and 7.8.5 only, with no PQ algorithms listed. Luna T-Series (Thales TCT) FIPS 140-3 L3 certificate #5450, firmware 7.15.1, lists ML-DSA, ML-KEM, LMS; validated 2026-07-29. T-Series firmware load is verified with RSA-4096 (not PQ). | 2026-12-14 |
| Utimaco u.trust General Purpose HSM Se-Series + Quantum Protect | HSM | Blockchain Protect package adds BIP-32, BIP-44, SLIP-0010. Current pages checked do not name secp256k1 or Ed25519. | Not stated in the pages checked (keys generated "within the HSM's protected environment"). | **Firmware (application package, in-field upgrade).** ML-DSA, LMS/HSS, XMSS/XMSS-MT; SLH-DSA "in progress". ML-DSA, ML-KEM and LMS passed NIST CAVP testing (vendor, 2025-10-14). | **Firmware (application package).** ML-KEM. | Se-Series obtained FIPS 140-3 Level 3 (vendor, 2026-05-12); whether Quantum Protect algorithms are in the validated scope is not stated. No PQ firmware signing stated. | 2026-12-14 |
| AWS KMS | Cloud key service | ECC_SECG_P256K1 (secp256k1), ECC_NIST_P256, ECC_NIST_EDWARDS25519 (Ed25519, added 2025-11-07). | Yes: the private key "never leaves AWS KMS unencrypted". | **GA** 2025-06-13: ML-DSA-44/65/87 (ML_DSA_SHAKE_256; RAW up to 4 KB or EXTERNAL_MU). | **Launched 2026-10-26** (no preview label; the page does not use the words "generally available"): ML-KEM-512/768/1024 in all KMS Regions except Middle East (UAE), Middle East (Bahrain) and China (the developer guide's ML-KEM section names only the China Regions as excluded). | Keys in "FIPS 140-3 Security Level 3 validated hardware security modules". Secure boot n/a. | 2026-12-14 |
| Google Cloud KMS | Cloud key service | secp256k1 (HSM and HSM_SINGLE_TENANT protection levels only), P-256 (all levels), Ed25519 (SOFTWARE only). | Yes: key material "can never be viewed or exported". | **GA** 2026-07-16 (release notes; announced on the blog 2026-07-29): ML-DSA-44/65/87 (pure and external-µ), SLH-DSA-SHA2-128s (pure and pre-hash). **SOFTWARE protection level only**, not HSM (algorithms page updated 2026-12-03). Preview had started 2025-02-21. Cloud HSM support is on the roadmap, no date. | **GA** per the vendor blog (2026-07-29; the release notes list only a Preview entry, 2025-09-23): ML-KEM-768, ML-KEM-1024, X-Wing (ML-KEM-768 + X25519); SOFTWARE only. | No FIPS 140-3 statement for PQ keys (they are software-protected). Secure boot n/a. | 2026-12-14 |
| Azure Key Vault / Managed HSM | Cloud key service | EC P-256, P-256K (secp256k1), P-384, P-521 (ES256K); Ed25519 not listed. | Yes (Managed HSM): the service "doesn't support EXPORT operations"; backup only in protected form; optional attested Release to a TEE. | **Nothing public** at product level: Key Vault and Managed HSM docs list RSA, EC and AES keys only. Microsoft's program-level goal is PQC "by 2029" (2026-06-30), with no Key Vault date. | **Nothing public** (same docs). | Key Vault HSM Platform 2: FIPS 140-3 Level 3 (classical keys). Secure boot n/a. | 2026-12-14 |

## Sources per row

Statement date = the date on the page (publication date, revision date, "updated" date or document build date). "No date" means the page shows none. All sources were checked on 2026-12-14.

### Espressif ESP32 family

Checked: 2026-12-14 (vendor blog 2026-10-14).

- https://developer.espressif.com/blog/2026/10/esp32-post-quantum-cryptography/ (2026-10-14)
  - "designed for evaluation and benchmarking on current ESP32 SoCs"
  - "Because the on-chip Mask ROM exclusively supports classical Secure Boot V2 (RSA/ECDSA), post-quantum verification is introduced in the mutable 2nd-stage bootloader in software."
  - "Bootloader verification supports ESP32-C3, ESP32-C5, and ESP32-C6."
  - "Provides the underlying post-quantum algorithms, including ML-KEM-768 and ML-DSA-65, for Espressif chips."
  - Vendor boot benchmarks run on ESP32-C5 at 80 MHz. No overhead figure is quoted here.
- https://github.com/espressif/esp-pqc (README, no date; read 2026-12-14; no releases published)
  - "`esp-pqc` is for experimentation and evaluation only. It is not a production solution."
  - "Espressif silicon has no hardware support for post-quantum cryptography yet."
  - "post-quantum keys have no eFuse-backed storage, and there is no hardware key revocation for them"
- https://github.com/espressif/esp-pqc/blob/main/examples/pqc_boot_verify/README.md (no date)
  - "This example adds an ML-DSA-65 signature check to the second stage bootloader, in front of the standard ESP-IDF Secure Boot V2 check."
  - "ESP32-C3 | RSA-3072, the only hardware secure boot scheme on the chip." / "ESP32-C6 | RSA-3072 or ECDSA-P256, no restriction."
- https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-reference/peripherals/ecdsa.html (ESP-IDF "latest", no date)
  - "Three different elliptic curves, namely P-192, P-256 and P-384 (FIPS 186-3 specification)"
  - "ECDSA private key used in the signing process is accessible only to the hardware peripheral, and it is not readable by software."

### Raspberry Pi RP2350 and RP2040

Checked: 2026-12-14.

- https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf (build date 19/11/2026)
  - Section 10.1.1: "Signatures use the SHA-256 hash algorithm and secp256k1 ECDSA elliptic curve cipher to authenticate binaries."
  - Features: "Optional boot signing, enforced by on-chip mask ROM, with key fingerprint in OTP"
  - Features: "Protected OTP storage for optional boot decryption key"
  - Search of the full 1,371-page text for "post-quantum", "quantum", "ML-DSA", "dilithium", "SPHINCS", "LMS": no hits.
- https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf (build date 19/11/2026)
  - Search of the full text for "secure boot", "signed boot", "OTP", "one-time", "cryptograph", "SHA-256", "TrustZone": no hits. This is an absence result, so there is no quote.
- https://www.raspberrypi.com/documentation/pico-sdk/third_party.html (no date)
  - "pico-sdk wrapper library for mbedtls"
- Searches run: "Raspberry Pi Pico post-quantum ML-DSA official raspberrypi.com" found no official Raspberry Pi page, SDK component or announcement. Results were third-party only: research, and a third-party bootloader (https://www.wolfssl.com/?p=47714, 2026-05-06: "wolfBoot on the RP2350 also includes support for post-quantum cryptography algorithms like ML-DSA."). Neither is a Raspberry Pi statement.

### STMicroelectronics STM32H7

Checked: 2026-12-14.

- https://www.st.com/resource/en/data_brief/x-cube-cryptolib.pdf (DB2660 Rev 14, June 2026; revision dated 09-Jun-2026)
  - "includes legacy and post-quantum cryptography security algorithms for encryption, hashing, message authentication, key encapsulation, and digital signing"
  - "ML-DSA digital signature verification and generation, key generation"
  - "ML-KEM key encapsulation and decapsulation, key generation"
  - "LMS digital signature verification" / "XMSS digital signature verification"
  - Series list: "STM32H5 series, STM32H7 series, STM32L0 series"
  - "NIST-R (P-224, P-256, P-384, P-521), NIST-K P-256, BRAINPOOL R/T"
  - "Edwards-curve digital signature algorithm (EdDSA): Ed448, Ed25519"
- https://www.st.com/resource/en/data_brief/x-cube-pqc.pdf (DB5492 Rev 3, August 2025)
  - "The X-CUBE-PQC Expansion Package runs on the STM32H563xx microcontrollers"
  - "verification methods, which are used mainly for secure boot code authentication"
  - "The ML-DSA and ML-KEM algorithms are certified according to the NIST cryptographic algorithm validation program (CAVP)"
- https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program/details?product=21437 (CAVP A8601, first validated 6/17/2026)
  - "STM32 STCryptolib X-CUBE-CRYPTOLIB V5 / ARM Cortex M7 series / Fast"
  - Lists "ML-DSA KeyGen", "ML-DSA SigGen", "ML-DSA SigVer", "ML-KEM EncapDecap", "ML-KEM KeyGen", "LMS SigVer" on "STM32 Series with ARM Cortex-M7".
- https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program/details?product=21438 (CAVP A8602, first validated 6/17/2026)
  - "STM32 STCryptolib X-CUBE-CRYPTOLIB v5 / ARM Cortex M7 series / Small" (lists ML-DSA and ML-KEM)
- The st.com product pages for X-CUBE-PQC and X-CUBE-CRYPTOLIB and the STM32 MCU wiki could not be read; the row rests on the data-brief PDFs and the NIST CAVP pages above.

### Raspberry Pi Linux boards

Checked: 2026-12-14.

- https://openssl-library.org/news/openssl-3.5-notes/ (OpenSSL 3.5.0, 8 Apr 2025)
  - "Support for PQC algorithms (ML-KEM, ML-DSA and SLH-DSA)"
- https://docs.openssl.org/3.5/man7/EVP_SIGNATURE-ML-DSA/ (OpenSSL 3.5 manual, no date)
  - "The ML-DSA-44, ML-DSA-65 and ML-DSA-87 EVP_PKEY implementations support key generation"
  - "This functionality was added in OpenSSL 3.5."
- https://docs.openssl.org/3.5/man7/EVP_SIGNATURE-SLH-DSA/ (no date)
  - "one-shot sign and verify using the SLH-DSA signature schemes described in FIPS 205"
- https://docs.openssl.org/3.5/man7/EVP_KEM-ML-KEM/ (no date)
  - "EVP_KEM-ML-KEM-512, EVP_KEM-ML-KEM-768, EVP_KEM-ML-KEM-1024"
- https://docs.openssl.org/3.5/man7/EVP_SIGNATURE-ED25519/ (no date)
  - "The Ed25519 and Ed448 EVP_PKEY implementation supports key generation, one-shot digest-sign and digest-verify"
- https://github.com/openssl/openssl/blob/openssl-3.5/crypto/ec/ec_curve.c (source, branch openssl-3.5)
  - Built-in curve table entry: "{ NID_secp256k1, &_EC_SECG_PRIME_256K1.h, 0,"
- https://packages.debian.org/trixie/openssl (read 2026-12-14)
  - Version "3.5.10-1~deb13u1", built for arm64 and armhf.
- https://www.raspberrypi.com/news/trixie-the-new-version-of-raspberry-pi-os/ (2025-10-02)
  - "This year's version of Debian is called Trixie" ... "which in turn means there is a new major release of Raspberry Pi OS."
- https://www.raspberrypi.com/documentation/security/security-architecture.html (no date)
  - "RSA 2048-bit public key"
  - "The key is stored in OTP and protected by software mechanisms."

### Entrust nShield

Checked: 2026-12-14.

- https://nshielddocs.entrust.com/security-world-docs/release-notes/release-notes.html (v13.9.9 release notes, revision 1.0 dated 2026-10-30; ISOs released 2026-11-09)
  - "Use of ML-DSA requires a firmware version of v13.8 or greater and the PostQuantum feature to be enabled"
  - "Security World v13.9 STS Release 5 updates the nCipherKM JCE provider to now support ML-KEM key generation, encapsulation, and decapsulation."
  - "Use of SLH-DSA requires a firmware version of v13.8 or later with the PostQuantum feature enabled."
  - "13.9 nShield 5c image with the Latest FIPS Certified nShield 5s 13.4 firmware"
  - "Security World 13.9.9 is a Standard-Term Supported (STS) release."
- https://nshielddocs.entrust.com/security-world-docs/v13.9.0/release-notes/release-notes.html (latest revision 1.4, 2026-09-14)
  - "Security World v13.9 introduces support for the FIPS-204 ML-DSA Post Quantum Cryptographic algorithm in PKCS #11."
- https://nshielddocs.entrust.com/security-world-docs/hsm-user-guide/hsm-mgmt/features.html (no date)
  - "This table lists the supported named curves that are pre-coded in nShield module firmware." (the table includes "SECP256k1")
  - "Post-quantum algorithms are always enabled on nShield 5 HSMs. The feature licence is only required for nShield XC."
- https://nshielddocs.entrust.com/security-world-docs/key-mgmt/crypto-asymmetric.html (no date)
  - Elliptic Curve Signature, FIPS 140 Level 3 column: "224 minimum; SECP256k1 forbidden before V13.8; non-named curves forbidden"
  - Ed25519 (Mech_Ed25519), FIPS 140 Level 3 column: "Forbidden up to V13.6;" "Permitted from V13.7"
- https://nshielddocs.entrust.com/app-notes/crypto-support/intro.html (page says "correct as of July 2023", with later edits)
  - ML-DSA key generation (KeyType_MLDSAPrivate): "Supported from V13.7"; pre-hashed ML-DSA: "Supported from V13.8"; ML-KEM: "Supported from V13.8"
- https://nshielddocs.entrust.com/security-world-docs/security-manual/key-management.html (no date)
  - "application key blobs, stored on the host or RFS is encrypted using the Security World key"
- Secondary: https://www.biometricupdate.com/202509/entrust-hardware-security-module-running-pqc-algorithms-validated-by-nist-program (2025-09-15)
  - "natively supports the ML-DSA, ML-KEM, and SLH-DSA algorithms"
  - "has also submitted the HSM firmware with the three post-quantum cryptography (PQC) algorithms" (to CMVP for FIPS 140-3 Level 3)
- The entrust.com newsroom and product pages and the Business Wire copy of the vendor press release could not be read; the CAVP statement rests on the secondary report above.

### Thales Luna HSM

Checked: 2026-12-14.

- https://cpl.thalesgroup.com/blog/encryption/luna-hsm-pqc-quantum-safe-encryption (2025-07-29)
  - "fully integrated into firmware, eliminating the need for external functionality modules"
  - "FIPS 140-3 Level 3 validation in progress"
- https://thalesdocs.com/gphsm/luna/7/docs/network/Content/sdk/mechanisms/CKM_ML_DSA.htm (no date)
  - "Firmware 7.9.0 and Newer Summary"; "FIPS approved?" Yes; "Sign | Verify"; minimum key length 1312, maximum 2592 bits.
- https://thalesdocs.com/gphsm/luna/7/docs/network/Content/sdk/mechanisms/CKM_ML_KEM.htm (no date)
  - "Firmware 7.9.0 and Newer Summary"; "Encapsulate | Decapsulate"
- https://www.thalesdocs.com/gphsm/luna/7/docs/network/Content/sdk/using/ecc_curve_cross-reference.htm (no date)
  - "| secp256k1 | 1.3.132.0.10 | 06 05 2B 81 04 00 0A | 128 |"
  - "| Ed25519 (edwards25519) | 1.3.6.1.4.1.11591.15.1 |"
- https://thalesdocs.com/gphsm/luna/7/docs/network/Content/sdk/design/attribute_defaults.htm (no date)
  - CKA_EXTRACTABLE default for generated private keys: "0 (FALSE)"
- https://thalesdocs.com/gphsm/luna/7/docs/network/Content/CRN/Luna/CRN.htm (no date)
  - "The following Luna HSM firmware versions are FIPS 140-3 Level 3 certified per certificate #4684:" (it lists 7.8.5 and 7.8.4)
- https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4684 (initial 4/2/2024, update 7/7/2025)
  - "7.8.4 with bootloader version 1.1.1, 1.1.2, 1.1.4 or 1.1.5; 7.8.5 with bootloader version 1.1.1, 1.1.2, 1.1.4 or 1.1.5"
  - No ML-DSA, ML-KEM or LMS entry in its approved or allowed algorithms.
- https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5450 (validated 7/29/2026; sunset 7/28/2031)
  - Module "Luna T7", vendor "Thales Trusted Cyber Technologies", FIPS 140-3, Overall Level 3; "ML-DSA KeyGen" A7879, A7880; "ML-KEM KeyGen" A7879, A7880; "LMS SigGen"
- https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp5450.pdf (release date May 1, 2026)
  - "Firmware: 7.15.1"
  - Revision F, January 14, 2026: "Updates to include the supported PQC algorithms (ML-DSA and ML-KEM)."
  - Firmware load test: "RSA 4096-bit, SHA2-384"

### Utimaco u.trust General Purpose HSM Se-Series

Checked: 2026-12-14.

- https://utimaco.com/products/firmware/quantum-protect (no date)
  - "the application package that adds Post Quantum Cryptography to the u.trust General Purpose HSM Se-Series"
  - "offers the lattice-based algorithms ML-KEM and ML-DSA and the stateful hash-based signature schemes LMS and XMSS"
  - SLH-DSA (FIPS 205): "in progress"; delivered as an "in-field upgrade"
- https://utimaco.com/news/press-releases/utimaco-launches-quantum-protect-solution-and-free-pqc-simulator (2025-04-02)
  - "the Post Quantum Cryptography application package for its u.trust General Purpose HSM (Hardware Security Modules) Se-Series"
- https://utimaco.com/news/press-releases/utimacos-quantum-protect-algorithms-successfully-passed-nist-testing (2025-10-14)
  - "the implementations of the Post Quantum-Crypto (PQC) algorithms LMS, ML-KEM and ML-DSA, successfully passed the CAVP testing"
- https://utimaco.com/news/press-releases/utimaco-only-vendor-offer-full-fips-140-3-certification-its-hardware-security (2026-05-12)
  - "u.trust GP HSM Se-Series, has obtained FIPS 140-3 Level 3 certification"
  - No certificate number or firmware version; Quantum Protect is not mentioned in the certified scope.
- https://utimaco.com/data-protection/gp-hsm/application-package/blockchain-protect (no date)
  - "Upgrades your HSM with algorithms such as BIP-32, BIP-44, SLIP-0010"
  - "enables the secure generation of blockchain-specific public and private keys within the HSM's protected environment"
- Searches run: "Utimaco CryptoServer secp256k1 ECDSA supported curves" and "Utimaco HSM secp256k1 site:utimaco.com" found no current Utimaco page naming secp256k1.

### AWS KMS

Checked: 2026-12-14.

- https://aws.amazon.com/about-aws/whats-new/2025/06/aws-kms-post-quantum-ml-dsa-digital-signatures (2025-06-13)
  - "three new key specs (ML_DSA_44, ML_DSA_65, and ML_DSA_87)"
  - "This new feature is generally available"
- https://aws.amazon.com/about-aws/whats-new/2026/10/kms-ml-kem-post-quantum/ (2026-10-26)
  - "KMS supports all three ML-KEM key specs defined in NIST FIPS 203: ML-KEM-512, ML-KEM-768, and ML-KEM-1024."
  - "KMS protects the private key of an ML-KEM key pair in FIPS 140-3 Level 3 validated hardware security modules (HSMs)."
  - "ML-KEM is available in all AWS Regions where KMS is available, except the the Middle East (UAE)" (the duplicated "the" is on the page)
- https://docs.aws.amazon.com/kms/latest/developerguide/dochistory.html (entries dated 2025-06-13, 2025-11-07, 2026-10-23)
  - "With AWS KMS, you can now create post-quantum ML-KEM keys (ML_KEM_512, ML_KEM_768, and ML_KEM_1024)" (October 23, 2026)
  - "AWS KMS supports new KeySpec ECC_NIST_EDWARDS25519." (November 7, 2025)
- https://docs.aws.amazon.com/kms/latest/developerguide/pqkeys.html (no date)
  - "ML-KEM keys are not available in the China Regions." (UAE and Bahrain are not named here.)
  - "AWS KMS creates and protects all ML-DSA keys and signature operations in FIPS 140-3 Security Level 3 validated hardware security modules."
- https://docs.aws.amazon.com/kms/latest/developerguide/symm-asymm-choose-key-spec.html (no date)
  - "ECC_SECG_P256K1 (secp256k1), commonly used for cryptocurrencies."
  - "The private key that generates signatures never leaves AWS KMS unencrypted."

### Google Cloud KMS

Checked: 2026-12-14.

- https://cloud.google.com/blog/products/identity-security/future-proofing-data-integrity-quantum-safe-digital-signatures-in-cloud-kms (2026-07-29 as shown on the page; one search index listed July 28)
  - "we are announcing the general availability of our quantum-safe digital signatures (ML-DSA, SLH-DSA) and post-quantum key encapsulation (ML-KEM)"
- https://docs.cloud.google.com/kms/docs/release-notes (read 2026-12-14): under July 16, 2026: "Cloud KMS supports the following post-quantum computing (PQC) signing algorithms in General Availability". For ML-KEM and X-Wing the release notes show only the Preview entry of 2025-09-23, no GA entry.
- https://docs.cloud.google.com/kms/docs/algorithms (last updated 2026-12-03)
  - PQ_SIGN_ML_DSA_44/65/87, the _EXTERNAL_MU variants, PQ_SIGN_SLH_DSA_SHA2_128S, PQ_SIGN_HASH_SLH_DSA_SHA2_128S_SHA256, ML_KEM_768, ML_KEM_1024 and KEM_XWING appear under the "software" protection level only (none appear under hsm, hsm-single-tenant or external).
  - "Pure module-lattice-based digital signature algorithm using the ML-DSA-65 parameter set (FIPS 204)"
  - EC_SIGN_SECP256K1_SHA256 is listed under hsm and hsm-single-tenant: "ECDSA on the Secp256k1 Curve with a SHA-256 digest"
  - EC_SIGN_ED25519 is listed under software only.
- https://cloud.google.com/blog/products/identity-security/announcing-quantum-safe-digital-signatures-in-cloud-kms (2025-02-21)
  - "quantum-safe digital signatures (FIPS 204/FIPS 205) in Google Cloud Key Management Service (Cloud KMS) for software-based keys, available in preview"
  - "in both software (Cloud KMS) and hardware (Cloud HSM)" (roadmap, no date given)
- https://docs.cloud.google.com/kms/docs/reference/rest/v1/projects.locations.keyRings.cryptoKeys.cryptoKeyVersions (no date)
  - "For security reasons, the raw cryptographic key material represented by a CryptoKeyVersion can never be viewed or exported."

### Azure Key Vault and Managed HSM

Checked: 2026-12-14.

- https://learn.microsoft.com/en-us/azure/key-vault/keys/about-keys (updated 2026-11-17)
  - "EC-HSM: Elliptic Curve key | P-256, P-384, P-521, secp256k1/P-256K"
  - "HSM Platform 2 protects key versions with FIPS 140-3 Level 3 HSMs"
  - "256-bit symmetric (oct-HSM / AES) keys used with the AES algorithms offered by Azure Key Vault Premium and Managed HSM are quantum-resistant." (This is the only post-quantum statement on the page; no ML-DSA or ML-KEM key type is listed.)
- https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/about-keys-details (updated 2026-06-12)
  - "Managed HSM supports RSA, Elliptic Curve, and symmetric (AES) keys."
  - "ES256K — ECDSA for SHA-256 digests and keys created with curve P-256K."
  - "The service doesn't support EXPORT operations. Once a key is provisioned, you can't extract it or modify its key material."
  - "Release: Securely releases a key to authorized code running within a confidential compute environment."
- https://microsoft.com/en-us/security/blog/2026/06/30/microsoft-advances-quantum-safe-security-as-the-risk-timeline-shifts (2026-06-30)
  - "the goal is to transition products and services to PQC by 2029" (Microsoft Quantum Safe Program; Key Vault and Managed HSM are not named)
- Searches run: "Azure Key Vault Managed HSM ML-DSA ML-KEM post-quantum support preview" and ""Key Vault" OR "Managed HSM" ML-DSA post-quantum signatures Microsoft Learn 2026" found no Microsoft page announcing ML-DSA or ML-KEM keys, in preview or otherwise.
