# Microcontrollers, HSMs and cloud key services

Part of the [post-quantum hardware readiness reference](../README.md), version v0.2.

Checked 2026-12-31 (first check 2026-12-14). Primary sources only unless marked "secondary". Maturity scale for devices: Silicon / Firmware / Software-SDK / Announced / Nothing public. For cloud services: GA / Preview / Announced / Nothing public.

## Table

| Device / service | Class | Signs today (wallet-relevant) | Key non-extractable | PQ signatures (maturity) | ML-KEM (maturity) | PQ secure boot / certs | Checked |
|---|---|---|---|---|---|---|---|
| Espressif ESP32 family | Microcontroller (DIY/open wallets) | Hardware ECDSA peripheral with P-192, P-256, P-384 (documented for ESP32-C5); secp256k1 is not in that hardware curve list. Secure Boot V2 uses RSA-3072 or ECDSA-P256, depending on chip. | Classical: yes for the ECDSA peripheral key in eFuse, "not readable by software" (ESP32-C5). PQ keys: no, "no eFuse-backed storage". | **Software-SDK (evaluation).** esp-pqc component (liboqs; 0.17.0 per the commit of 2026-12-21) with ML-DSA-44/65/87 built by default, runs on the CPU; vendor: "experimentation and evaluation only". No PQ hardware. No release or tag published. | **Software-SDK (evaluation).** ML-KEM-512/768/1024 built by default (since the commit of 2026-12-21); hybrid X25519MLKEM768 in TLS 1.3. | **Experimental ML-DSA-65 check in the 2nd-stage bootloader** (ESP32-C3, C5, C6), placed in front of classical Secure Boot V2; the ROM verifies classical signatures only. No PQ certifications stated. | 2026-12-31 (vendor blog 2026-10-14) |
| Raspberry Pi RP2350 and RP2040 | Microcontroller (DIY/open wallets) | No signing hardware. RP2350 boot ROM verifies secp256k1 ECDSA with SHA-256 (secure boot); RP2350 has a SHA-256 accelerator. Pico SDK wraps mbedtls (software). RP2040 datasheet describes no secure boot, OTP or crypto hardware (search below). | No hardware signing-key store stated. RP2350 OTP holds boot-key fingerprints and an optional boot decryption key. | **Nothing public.** No PQ term in the RP2350 datasheet (build 19/11/2026) or RP2040 datasheet (build 17/12/2026); no official Raspberry Pi page on Pico PQ support found. | **Nothing public** (same searches). | RP2350 secure boot: secp256k1 ECDSA (classical), no PQ option documented. RP2040: no secure boot documented. No PQ certifications. | 2026-12-31 |
| STMicroelectronics STM32H7 (X-CUBE-CRYPTOLIB; X-CUBE-PQC) | Microcontroller (DIY/open wallets) | Software library X-CUBE-CRYPTOLIB: ECDSA over NIST P-curves and a curve ST labels "NIST-K P-256" (the data brief does not name secp256k1); EdDSA Ed25519. | No hardware key store for wallet keys stated. | **Software-SDK.** X-CUBE-CRYPTOLIB v5 (data brief Rev 14, June 2026) adds ML-DSA keygen/sign/verify plus LMS and XMSS verification; STM32H7 series is in scope. NIST CAVP A8601/A8602 (Cortex-M7, first validated 2026-06-17) list ML-DSA. The earlier X-CUBE-PQC package targets STM32H563xx only. | **Software-SDK.** ML-KEM keygen/encaps/decaps in the same library; CAVP A8601/A8602 (Cortex-M7) list ML-KEM. | No PQ secure boot found for STM32H7. ST describes LMS/XMSS verification as "mainly for secure boot code authentication" (library feature, documented on STM32H563xx). Certs: CAVP algorithm validation only; no FIPS 140-3 module certificate stated. | 2026-12-31 |
| Raspberry Pi Linux boards (OpenSSL 3.5+) | Single-board computer (software) | Software via OpenSSL: secp256k1, P-256, Ed25519 (and others). | No. No secure element or TPM mentioned; a device-unique secret in OTP is "protected by software mechanisms". | **Software-SDK.** OpenSSL 3.5+: ML-DSA-44/65/87 and SLH-DSA (12 parameter sets). Raspberry Pi OS Trixie is based on Debian 13, whose openssl package is 3.5.10. | **Software-SDK.** OpenSSL 3.5+: ML-KEM-512/768/1024. | Secure boot uses an RSA 2048-bit key (classical). No PQ secure boot; no PQ certification for this stack. | 2026-12-31 |
| Entrust nShield (5s, 5c; Solo XC, Connect XC) | HSM | secp256k1 is a named curve pre-coded in firmware (in FIPS 140 Level 3 Security Worlds, ECDSA on secp256k1 "forbidden before V13.8"); NIST P-256; Ed25519. | Yes. Application keys outside the HSM exist only as key blobs "encrypted using the Security World key". | **Firmware.** ML-DSA-44/65/87 (pure from firmware v13.7, pre-hash from v13.8) and SLH-DSA (12 parameter sets, from v13.8); always enabled on nShield 5, feature license needed on XC. Security World v14.3.2 (2026-12-11, STS; nShield 5s and 5c) adds composite signatures and KEMs in the nShield 5s firmware. CAVP for ML-DSA, ML-KEM, SLH-DSA per vendor (secondary report, 2025-09-15). | **Firmware.** ML-KEM-512/768/1024 from firmware v13.8 (nCore; JCE added in Security World 13.9.9). Composite KEMs in the nShield 5s firmware with Security World v14.3.2 (2026-12-11, STS). | PQ needs firmware v13.8+. The 13.9.9 release notes (2026-10-30) list the "Latest FIPS Certified nShield 5s 13.4 firmware", so PQ firmware is not yet the FIPS-certified line; firmware submitted to CMVP per vendor (secondary, 2025-09). No PQ-signed firmware or secure boot found. | 2026-12-31 |
| Thales Luna HSM 7 (and Luna T-Series) | HSM | secp256k1, Ed25519, P-256 (listed in Luna 7 ECC curve reference). | Yes by default: CKA_EXTRACTABLE defaults to FALSE for generated private keys. | **Firmware.** ML-DSA native from Luna firmware 7.9.0 (announced 2025-07-29); docs mark CKM_ML_DSA "FIPS approved? Yes" for firmware 7.9.0+. | **Firmware.** ML-KEM from firmware 7.9.0 (CKM_ML_KEM). | Luna K7 FIPS 140-3 L3 certificate #4684 covers firmware 7.8.4 and 7.8.5 only, with no PQ algorithms listed. The firmware 7.9.2 release notes (firmware released February 2026; page last updated 2026-11-18) call 7.9.2 "the next candidate for FIPS 140 certification"; not certified, and the notes for the later 7.9.3 and 7.10.0 do not repeat the statement. Luna T-Series (Thales TCT) FIPS 140-3 L3 certificate #5450, firmware 7.15.1, lists ML-DSA, ML-KEM, LMS; validated 2026-07-29. T-Series firmware load is verified with RSA-4096 (not PQ). | 2026-12-31 |
| Utimaco u.trust General Purpose HSM Se-Series + Quantum Protect | HSM | Blockchain Protect package adds BIP-32, BIP-44, SLIP-0010. Current pages checked do not name secp256k1 or Ed25519. | Not stated in the pages checked (keys generated "within the HSM's protected environment"). | **Firmware (application package, in-field upgrade).** ML-DSA, LMS/HSS, XMSS/XMSS-MT; SLH-DSA "in progress". ML-DSA, ML-KEM and LMS passed NIST CAVP testing (vendor, 2025-10-14). | **Firmware (application package).** ML-KEM. | Se-Series obtained FIPS 140-3 Level 3 (vendor, 2026-05-12; the press release gives no certificate number). NIST CMVP certificate #5223, module "u.trust Anchor" (Utimaco IS GmbH, FIPS 140-3 Level 3, validated 2026-04-01), lists no ML-DSA, ML-KEM, SLH-DSA, LMS or XMSS; the certificate page does not say "Se-Series", and the link between the two names is the vendor's naming. No PQ firmware signing stated. | 2026-12-31 |
| AWS KMS | Cloud key service | ECC_SECG_P256K1 (secp256k1), ECC_NIST_P256, ECC_NIST_EDWARDS25519 (Ed25519, added 2025-11-07). | Yes: the private key "never leaves AWS KMS unencrypted". | **GA** 2025-06-13: ML-DSA-44/65/87 (ML_DSA_SHAKE_256; RAW up to 4 KB or EXTERNAL_MU). ML-DSA data key pairs added 2026-12-22; data key pairs are used outside AWS KMS, and GenerateDataKeyPair returns a plaintext private key. | **Launched 2026-10-26** (no preview label; the page does not use the words "generally available"): ML-KEM-512/768/1024 in all KMS Regions except Middle East (UAE), Middle East (Bahrain) and China (the developer guide's ML-KEM section names only the China Regions as excluded). ML-KEM data key pairs since 2026-10-23 (used outside AWS KMS, as for ML-DSA). | Keys in "FIPS 140-3 Security Level 3 validated hardware security modules". Secure boot n/a. | 2026-12-31 |
| AWS CloudHSM | Cloud key service | EC keys on secp224r1, secp256r1, secp256k1, secp384r1, secp521r1 and ed25519 (ed25519 only on hsm2m.medium instances in non-FIPS mode); RSA 2048 to 4096 bits. | Not by default. The CloudHSM CLI attribute `extractable` is "Default: True"; it "Can be changed from true to false on hsm2m.medium instances, but not from false to true" and "Cannot be modified on hsm1.medium instances". The PKCS #11 attribute table lists CKA_EXTRACTABLE for ML-DSA private keys with default True. What export an extractable key allows was not checked in this version. | **Launched** (ML-DSA; the pages do not use the words "generally available" and show no preview label): ML-DSA-44/65/87 key generation, signing and verification from Client SDK 5.18.0 (released 2026-08-18). The pages read describe the client SDK; the HSM firmware side is not described there. No SLH-DSA statement on the pages read. | **Nothing public** on the pages read. | "Starting September 1, 2026, ML-DSA is available in FIPS mode for hsm2m.medium clusters"; no other HSM type is named in that footnote. FIPS certificate of the HSM: not checked in this version. Secure boot n/a. | 2026-12-31 |
| Google Cloud KMS | Cloud key service | secp256k1 (HSM and HSM_SINGLE_TENANT protection levels only), P-256 (all levels), Ed25519 (SOFTWARE only). | Yes: key material "can never be viewed or exported". | **GA** 2026-07-16 (release notes; announced on the blog 2026-07-29): ML-DSA-44/65/87 (pure and external-µ), SLH-DSA-SHA2-128s (pure and pre-hash). **SOFTWARE protection level only**, not HSM (algorithms page updated 2026-12-03). Preview had started 2025-02-21. Cloud HSM support is on the roadmap, no date. | **GA** per the vendor blog (2026-07-29; the release notes list only a Preview entry, 2025-09-23): ML-KEM-768, ML-KEM-1024, X-Wing (ML-KEM-768 + X25519); SOFTWARE only. | No FIPS 140-3 statement for PQ keys (they are software-protected). Secure boot n/a. | 2026-12-31 |
| Azure Key Vault / Managed HSM | Cloud key service | EC P-256, P-256K (secp256k1), P-384, P-521 (ES256K); Ed25519 not listed. | Yes (Managed HSM): the service "doesn't support EXPORT operations"; backup only in protected form; optional attested Release to a TEE. | **Nothing public** at product level: Key Vault and Managed HSM docs list RSA, EC and AES keys only. Microsoft's program-level goal is PQC "by 2029" (2026-06-30), with no Key Vault date. | **Nothing public** (same docs). | Key Vault HSM Platform 2: FIPS 140-3 Level 3 (classical keys). Secure boot n/a. | 2026-12-31 |

## Sources per row

Statement date = the date on the page (publication date, revision date, "updated" date or document build date). "No date" means the page shows none. Sources were checked on 2026-12-14 unless a line says "checked 2026-12-31" or "read 2026-12-31". Every row was re-checked on 2026-12-31; the "Re-checked" line under each heading lists what was searched and what could not be read.

### Espressif ESP32 family

Checked: 2026-12-31 (vendor blog 2026-10-14).

Re-checked 2026-12-31: the PQ signatures and ML-KEM cells changed (esp-pqc now builds ML-DSA-44/65/87 and ML-KEM-512/768/1024 by default; level unchanged); searches: esp-pqc READMEs (top level, liboqs component, pqc_boot_verify, esp_hybrid_tls) and idf_component.yml, compared between commit e99dee12 (2026-12-10) and main (0a8bd219, 2026-12-30); GitHub API for esp-pqc commits, releases (none) and tags (none); esp-idf releases v5.5.7 (2026-12-16), v6.2-beta1 and v6.1.1 scanned for PQC, ML-DSA, ML-KEM (no hits); Espressif developer blog feed after 2026-12-14 (nothing on post-quantum); the vendor blog of 2026-10-14 and the ESP32-C5 ECDSA peripheral page re-read (quotes unchanged); web search "Espressif ESP32 post-quantum ML-DSA ML-KEM esp-pqc December 2026"; https://delvingbitcoin.org/t/3583 and the firmware README it links (secondary); not readable on that date: none.

- https://developer.espressif.com/blog/2026/10/esp32-post-quantum-cryptography/ (2026-10-14)
  - "designed for evaluation and benchmarking on current ESP32 SoCs"
  - "Because the on-chip Mask ROM exclusively supports classical Secure Boot V2 (RSA/ECDSA), post-quantum verification is introduced in the mutable 2nd-stage bootloader in software."
  - "Bootloader verification supports ESP32-C3, ESP32-C5, and ESP32-C6."
  - "Provides the underlying post-quantum algorithms, including ML-KEM-768 and ML-DSA-65, for Espressif chips."
  - Vendor boot benchmarks run on ESP32-C5 at 80 MHz. No overhead figure is quoted here.
- https://github.com/espressif/esp-pqc (README, no date; read 2026-12-14 and 2026-12-31; no releases and no tags published)
  - "`esp-pqc` is for experimentation and evaluation only. It is not a production solution."
  - "Espressif silicon has no hardware support for post-quantum cryptography yet."
  - "post-quantum keys have no eFuse-backed storage, and there is no hardware key revocation for them"
- https://github.com/espressif/esp-pqc/blob/main/examples/pqc_boot_verify/README.md (no date)
  - "This example adds an ML-DSA-65 signature check to the second stage bootloader, in front of the standard ESP-IDF Secure Boot V2 check."
  - "ESP32-C3 | RSA-3072, the only hardware secure boot scheme on the chip." / "ESP32-C6 | RSA-3072 or ECDSA-P256, no restriction."
  - Checked 2026-12-31 (commit 7d886b7d, 2026-12-29, "fix(pqc_boot_verify): encrypt the PQC signature block with the app"): "ESP-IDF enables it by default, but it leaves the PQC signature block unencrypted, and the application is then rejected after the first reboot." Under flash encryption the PQC signature block is encrypted with the app, and the build stops if the ESP-IDF option that would leave it unencrypted is enabled. Images that load over the PQC verification memory are rejected (commit 58a5e522, 2026-12-29).
  - "This example is for experimentation on a development board. It is not a production trust model or signing workflow." The top-level README says "`pqc_boot_verify` is experimental." Supported targets are unchanged (ESP32-C3, C5, C6).
- https://github.com/espressif/esp-pqc/blob/main/components/liboqs/README.md (2026-12-21, commit ba0e0727, "feat(liboqs): bump liboqs to 0.17.0 with ML-DSA/ML-KEM level options and port-layer allocators"; checked 2026-12-31)
  - "ML-DSA-44, ML-DSA-65 and ML-DSA-87, and ML-KEM-512, ML-KEM-768 and ML-KEM-1024 are tuned for these chips through a compact 32-bit Keccak layer"
  - The same file on 2026-12-10 (commit e99dee12) read "ML-DSA-65 and ML-KEM-768 tuned for these chips". The build options for ML-DSA-44/65/87 and ML-KEM-512/768/1024 default to on. The version 0.17.0 is in the commit title, not in the README text. idf_component.yml says version "0.1.0".
- https://github.com/espressif/esp-pqc commits 2026-12-17 to 2026-12-30 (checked 2026-12-31)
  - 789b7fb8 (2026-12-22): "feat(mbedtls): update the bundled hybrid-PQC mbedTLS to 4.1.2 and use the liboqs direct ML-DSA API"
- https://docs.espressif.com/projects/esp-idf/en/latest/esp32c5/api-reference/peripherals/ecdsa.html (ESP-IDF "latest", no date)
  - "Three different elliptic curves, namely P-192, P-256 and P-384 (FIPS 186-3 specification)"
  - "ECDSA private key used in the signing process is accessible only to the hardware peripheral, and it is not readable by software."
- **Secondary** (third-party research, not an Espressif statement; decides no cell): https://delvingbitcoin.org/t/3583 (2026-12-12; checked 2026-12-31)
  - "In our implementation on the ESP32-P4, using its SHA peripheral, we measured these key generation times" (SHRINCS key generation by 21 Fruits: UXMSS 5 0.70 s, UXMSS 31 0.72 s, BXMSS 10 1.94 s)
  - The linked firmware README (https://github.com/21Fruits/shrincs-c/blob/7642f1dc5c0283382c2dc53a8838b6cfc1edfec5/firmware/esp32p4/README.md): "Measured on 2026-12-10 on a Waveshare ESP32-P4-Pico, chip revision v3.2, 400 MHz, ESP-IDF 6.1.1"; "This is test firmware, not a signing device."

### Raspberry Pi RP2350 and RP2040

Checked: 2026-12-31.

Re-checked 2026-12-31: the RP2040 datasheet has a new build (17/12/2026); the level is unchanged; searches: rp2350-datasheet.pdf (build 19/11/2026, 1,371 pages, unchanged) and rp2040-datasheet.pdf (build 17/12/2026, 615 pages), full text searched for post-quantum, quantum, ML-DSA, ML-KEM, SLH-DSA, dilithium, SPHINCS, LMS (no hits in either); RP2040 datasheet also for secure boot, signed boot, one-time, cryptograph, SHA-256, TrustZone (no hits); GitHub API for raspberrypi/pico-sdk releases (latest 2.3.1, 2026-09-04) and commits since 2026-12-13 in pico-sdk, picotool, pico-bootrom-rp2350 (none returned); GitHub search org:raspberrypi "ML-DSA" OR "post-quantum" (found picotool issue 378); raspberrypi.com news feed 2026-12-14 to 2026-12-25 (nothing on post-quantum); the white paper "Understanding RP2350's security features" (PDF dated 2025-11-17; no hits for quantum, ML-DSA, LMS, XMSS); web search "Raspberry Pi Pico RP2350 post-quantum ML-DSA secure boot raspberrypi.com 2026" (third-party results only); not readable on that date: none.

- https://datasheets.raspberrypi.com/rp2350/rp2350-datasheet.pdf (build date 19/11/2026)
  - Section 10.1.1: "Signatures use the SHA-256 hash algorithm and secp256k1 ECDSA elliptic curve cipher to authenticate binaries."
  - Features: "Optional boot signing, enforced by on-chip mask ROM, with key fingerprint in OTP"
  - Features: "Protected OTP storage for optional boot decryption key"
  - Search of the full 1,371-page text for "post-quantum", "quantum", "ML-DSA", "dilithium", "SPHINCS", "LMS": no hits.
- https://datasheets.raspberrypi.com/rp2040/rp2040-datasheet.pdf (build date 17/12/2026, 615 pages; checked 2026-12-31; the build read on 2026-12-14 was 19/11/2026)
  - Revision history: "D.1. 17 December 2026 • Update the diagram for 10-bit I2C address format."
  - Search of the full text for "secure boot", "signed boot", "one-time", "cryptograph", "SHA-256", "TrustZone" and for "post-quantum", "quantum", "ML-DSA", "ML-KEM", "SLH-DSA", "dilithium", "SPHINCS", "LMS": no hits. This is an absence result, so there is no quote. (The 19/11/2026 build was also searched for "OTP": no hits.)
- https://www.raspberrypi.com/documentation/pico-sdk/third_party.html (no date)
  - "pico-sdk wrapper library for mbedtls"
- Searches run: "Raspberry Pi Pico post-quantum ML-DSA official raspberrypi.com" found no official Raspberry Pi page, SDK component or announcement. Results were third-party only: research, and a third-party bootloader (https://www.wolfssl.com/?p=47714, 2026-05-06: "wolfBoot on the RP2350 also includes support for post-quantum cryptography algorithms like ML-DSA."). Neither is a Raspberry Pi statement.
- **Secondary** (issue discussion in the vendor's repository; not a Raspberry Pi announcement, plan or release; decides no cell): https://github.com/raspberrypi/picotool/issues/378 (opened 2026-12-14, open; last comment 2026-12-15; checked 2026-12-31)
  - A third party asks for XMSS or LMS signature support in picotool for a custom boot chain on RP2350: "I know the ROM bootloader only supports ECDSA (secp256k1)."
  - A repository contributor replied "i'm very open to the idea". This is an individual comment, not a vendor document.

### STMicroelectronics STM32H7

Checked: 2026-12-31.

Re-checked 2026-12-31: no change; searches: x-cube-cryptolib.pdf (still DB2660 Rev 14, June 2026) and x-cube-pqc.pdf (still DB5492 Rev 3, August 2025) downloaded again; NIST CAVP A8601 and A8602 re-read (first validated 6/17/2026, same algorithm list); NIST CAVP A7125 read; blog.st.com feed 2026-11-25 to 2026-12-23 (nothing on post-quantum); web search "STMicroelectronics STM32 post-quantum X-CUBE-CRYPTOLIB X-CUBE-PQC ML-DSA new release December 2026" (no December item); not readable on that date: https://www.st.com/en/embedded-software/x-cube-cryptolib.html, https://www.st.com/en/embedded-software/x-cube-pqc.html, https://wiki.st.com/stm32mcu/wiki/Security:Introduction_to_post-quantum_cryptography_with_STM32, the NIST CAVP validation search for vendor STMicroelectronics (HTTP 403), https://newsroom.st.com/media-center/press-releases.html (HTTP 404).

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
- https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program/details?product=19884 (CAVP A7125, first validated 7/8/2025; checked 2026-12-31; not new since 2026-12-14, missing from v0.1)
  - "STM32 PQC_CM33 / Size", version V1.0.0: "STM32 PQC Cryptographic library for Cortex-M33 architecture, used with footprint optimized implementation. Delivered in X-CUBE-PQC"
  - Tested operating environment Cortex-M33; lists ML-DSA KeyGen, SigGen, SigVer and ML-KEM KeyGen, EncapDecap. It backs the X-CUBE-PQC data brief's CAVP sentence. The validation names the Cortex-M33 core, not a chip; the data brief (DB5492) ties X-CUBE-PQC to STM32H563. It is not a validation on STM32H7 (Cortex-M7).
- The st.com product pages for X-CUBE-PQC and X-CUBE-CRYPTOLIB and the STM32 MCU wiki could not be read (2026-12-14 and again 2026-12-31); the row rests on the data-brief PDFs and the NIST CAVP pages above.

### Raspberry Pi Linux boards

Checked: 2026-12-31.

Re-checked 2026-12-31: no change; searches: https://openssl-library.org/news/openssl-3.5-notes/ re-read (latest 3.5 release still 3.5.10, 1 Dec 2026); Debian archive indexes read directly (trixie main and trixie-security, binary-arm64 Packages) and the sources.debian.org API for openssl; Raspberry Pi OS arm64 release_notes.txt (entries 2026-12-14 to 2026-12-31 are "Routine package updates"); raspberrypi.com news feed after 2026-12-14 (nothing on OpenSSL or post-quantum); web search "Raspberry Pi OS Trixie OpenSSL post-quantum ML-KEM ML-DSA December 2026"; https://delvingbitcoin.org/t/3980 post 74 read (block validation time on a Raspberry Pi 5; node verification cost, outside this row); not readable on that date: https://packages.debian.org/trixie/openssl (returned a "One moment, please" challenge page), https://archive.raspberrypi.com/debian/dists/trixie/main/binary-arm64/Packages.xz (HTTP 404).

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
- https://packages.debian.org/trixie/openssl (read 2026-12-14; not readable on 2026-12-31)
  - Version "3.5.10-1~deb13u1", built for arm64 and armhf.
- https://security.debian.org/debian-security/dists/trixie-security/main/binary-arm64/Packages.xz (read 2026-12-31)
  - "Package: openssl" ... "Version: 3.5.10-1~deb13u1"
  - The trixie main suite (https://deb.debian.org/debian/dists/trixie/main/binary-arm64/Packages.xz; point release 13.8, 2026-11-21) carries "Version: 3.5.9-1~deb13u1". Both are 3.5.x. Which of the two a given Raspberry Pi OS image has installed was not checked.
- https://www.raspberrypi.com/news/trixie-the-new-version-of-raspberry-pi-os/ (2025-10-02)
  - "This year's version of Debian is called Trixie" ... "which in turn means there is a new major release of Raspberry Pi OS."
- https://www.raspberrypi.com/documentation/security/security-architecture.html (no date)
  - "RSA 2048-bit public key"
  - "The key is stored in OTP and protected by software mechanisms."

### Entrust nShield

Checked: 2026-12-31.

Re-checked 2026-12-31: the PQ signatures and ML-KEM cells changed (Security World v14.3.2 of 2026-12-11, not read at the first check; SLH-DSA parameter-set count added); level unchanged; searches: the v13.9.9 release notes re-read (still rev 1.0, 2026-10-30); the release index https://nshielddocs.entrust.com/release-notes/intro.html (lists Security World v14.3.2 above v13.9.9); the v14.3.2 release notes; the crypto-support application note re-read; https://nshielddocs.entrust.com/app-notes/nshield5-adoption/nshield5-versions.html; NIST CMVP validated-modules search (vendor Entrust, active), certificate #5329 and its security policy; NIST CMVP modules-in-process list (last updated 12/31/2026); web searches "Entrust nShield Security World release notes v13.10 OR "13.9.10" OR "v14" December 2026 post-quantum firmware", "Entrust nShield post-quantum announcement December 2026 FIPS 140-3 ML-DSA firmware certified OR "Security World 14"" and "CMVP FIPS 140-3 certificate December 2026 HSM ML-DSA ML-KEM nShield OR Luna OR Utimaco validated"; https://delvingbitcoin.org/t/3833 read (secondary, opened 2026-12-19); not readable on that date: https://www.entrust.com/company/newsroom/entrust-nshield-hsms-achieve-validation-from-nist-cryptographic-algorithm-validation-program (HTTP 403); https://nshielddocs.entrust.com/security-world-docs/codesafe-5/intro.html (page not found; CodeSafe is not sourced here); the last 16,733 characters of the v14.3.2 release notes (end of the known-issues list) were not read.

- https://nshielddocs.entrust.com/security-world-docs/release-notes/release-notes.html (v13.9.9 release notes, revision 1.0 dated 2026-10-30; ISOs released 2026-11-09)
  - "Use of ML-DSA requires a firmware version of v13.8 or greater and the PostQuantum feature to be enabled"
  - "Security World v13.9 STS Release 5 updates the nCipherKM JCE provider to now support ML-KEM key generation, encapsulation, and decapsulation."
  - "Use of SLH-DSA requires a firmware version of v13.8 or later with the PostQuantum feature enabled."
  - "13.9 nShield 5c image with the Latest FIPS Certified nShield 5s 13.4 firmware"
  - "Security World 13.9.9 is a Standard-Term Supported (STS) release."
- https://nshielddocs.entrust.com/security-world-docs/v14.3.2/release-notes/release-notes.html (revision 1.0, 2026-12-11; checked 2026-12-31; not read at the 2026-12-14 check, which took 13.9.9 as the newest release notes)
  - "Security World v14.3.2 STS Release introduces support for Composite Signatures and Key Encapsulation Mechanisms (KEMs) in the nShield 5s firmware."
  - "Security World 14.3.2 is a Standard-Term Supported (STS) release."
  - "Composite mechanisms are enabled in FIPS mode only if all components are FIPS-approved."
  - Supported hardware: nShield 5s and nShield 5c; Solo XC and Connect XC are not in its hardware list. CNG composite ML-DSA parameter sets: MLDSA44-ECDSA-P256-SHA256, MLDSA65-ECDSA-P256-SHA512, MLDSA65-ECDSA-P384-SHA512, MLDSA87-ECDSA-P384-SHA512.
  - The phrase "Latest FIPS Certified" does not occur on this page; the 13.4 statement rests on the 13.9.9 release notes above.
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
  - Checked 2026-12-31: twelve SLH-DSA parameter sets (SphincsSchemeName_SLHDSA 128/192/256, F and S, hSHA2 and hSHAKE; for example "SphincsSchemeName_SLHDSA128FhSHA2"); "SLHDSA key generation (KeyType_SLHDSAPrivate)": "Supported from V13.8"; pre-hash mechanisms Mech_SLHDSAhSHA256 and Mech_SLHDSAhSHAKE128b256 "can only be used with" the four 128 sets.
- https://nshielddocs.entrust.com/security-world-docs/security-manual/key-management.html (no date)
  - "application key blobs, stored on the host or RFS is encrypted using the Security World key"
- https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5329 (validated 2026-06-15, last update 2026-11-10; sunset 2029-08-18; checked 2026-12-31)
  - Module "nShield 5s Hardware Security Module", FIPS 140-3, Overall Level 3. No ML-DSA, ML-KEM, SLH-DSA or LMS in its approved algorithms.
  - Its security policy (https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp5329.pdf) gives firmware primary 13.4.5, recovery 13.2.4.
- https://csrc.nist.gov/projects/cryptographic-module-validation-program/modules-in-process/modules-in-process-list (last updated 12/31/2026; checked 2026-12-31)
  - "nShield 5s Hardware Security Module", status "Comment Resolution - Lab" (12/22/2026). The list names no firmware version and no algorithms, so it says nothing about post-quantum algorithms.
- Secondary: https://www.biometricupdate.com/202509/entrust-hardware-security-module-running-pqc-algorithms-validated-by-nist-program (2025-09-15)
  - "natively supports the ML-DSA, ML-KEM, and SLH-DSA algorithms"
  - "has also submitted the HSM firmware with the three post-quantum cryptography (PQC) algorithms" (to CMVP for FIPS 140-3 Level 3)
- The entrust.com newsroom and product pages and the Business Wire copy of the vendor press release could not be read; the CAVP statement rests on the secondary report above.

### Thales Luna HSM

Checked: 2026-12-31.

Re-checked 2026-12-31: the PQ secure boot / certs cell changed (firmware 7.9.2 named as certification candidate; not certified); level unchanged; searches: the release notes index CRN.htm re-read (last updated 2026-12-14; lists firmware 7.10.0); the firmware 7.10.0 and 7.9.2 release notes; https://thalesdocs.com/gphsm/luna/7/docs/network/Content/sdk/mechanisms/CKM_HASH_ML_DSA_SHA256.htm; the Functionality Modules preface; NIST CMVP validated-modules search (vendor Thales, active), certificates #4684 and #5300; NIST CMVP modules-in-process list (last updated 12/31/2026); web searches "thalesdocs Luna HSM firmware SLH-DSA mechanism CKM_SLH_DSA "Firmware" Newer Summary" (no Thales SLH-DSA page found) and "Thales Luna HSM post-quantum December 2026 firmware FIPS 140-3 ML-DSA certified announcement" (nothing dated December 2026); https://delvingbitcoin.org/t/3833 read (secondary); not readable on that date: https://thalesdocs.com/gphsm/luna/7/docs/network/Content/sdk/mechanisms/CKM_SLH_DSA.htm (HTTP 403; nothing is reported from it).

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
  - Re-read 2026-12-31 (page last updated 2026-12-14): the firmware list starts 7.10.0, 7.9.3, 7.9.2, 7.9.1, 7.9.0, 7.8.9; 7.8.5 and 7.8.4 are still the versions listed under #4684.
- https://thalesdocs.com/gphsm/luna/7/docs/network/Content/CRN/Luna/firmware/7-9-2.htm (statement undated; page last updated 2026-11-18; checked 2026-12-31)
  - "Luna HSM firmware 7.9.2 was released in February 2026. It includes bug fixes and improvements, and is the next candidate for FIPS 140 certification."
  - A candidate statement, not a certificate. The release notes for 7.9.3 (April 2026) and 7.10.0 do not repeat it.
- https://thalesdocs.com/gphsm/luna/7/docs/network/Content/CRN/Luna/firmware/7-10-0.htm (firmware released November 2026; page last updated 2026-12-02; checked 2026-12-31)
  - "ML-DSA signature performance is increased by 50% or more, depending on the signing parameters." (the one new feature listed; a vendor performance statement)
  - "BIP32 or SLIP10 master/child key generation using secp256k1 are not allowed in FIPS 140 approved configuration generally, so their performance is not affected."
  - No SLH-DSA statement on this page; no Luna 7 SLH-DSA mechanism page was found, so nothing is recorded for SLH-DSA.
- https://thalesdocs.com/gphsm/luna/7/docs/network/Content/FM_SDK/preface.htm (last updated 2023-10-30; checked 2026-12-31)
  - "A Functionality Module (FM) is a custom-developed, customer-specific code that operates within the secure confines of a Hardware Security Module (HSM)." The page says nothing about FIPS status with Functionality Modules enabled.
- https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4684 (initial 4/2/2024, update 7/7/2025)
  - "7.8.4 with bootloader version 1.1.1, 1.1.2, 1.1.4 or 1.1.5; 7.8.5 with bootloader version 1.1.1, 1.1.2, 1.1.4 or 1.1.5"
  - No ML-DSA, ML-KEM or LMS entry in its approved or allowed algorithms. Re-read 2026-12-31: unchanged.
- https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5450 (validated 7/29/2026; sunset 7/28/2031)
  - Module "Luna T7", vendor "Thales Trusted Cyber Technologies", FIPS 140-3, Overall Level 3; "ML-DSA KeyGen" A7879, A7880; "ML-KEM KeyGen" A7879, A7880; "LMS SigGen"
- https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp5450.pdf (release date May 1, 2026)
  - "Firmware: 7.15.1"
  - Revision F, January 14, 2026: "Updates to include the supported PQC algorithms (ML-DSA and ML-KEM)."
  - Firmware load test: "RSA 4096-bit, SHA2-384"
- https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5300 (validated 2026-06-03; sunset 2031-06-02; checked 2026-12-31)
  - Module "Luna M7 Cryptographic Module", vendor Thales Trusted Cyber Technologies, FIPS 140-3, Overall Level 3. Approved algorithms include LMS KeyGen, "LMS SigGen" and LMS SigVer (A5021, A5022); no ML-DSA, ML-KEM or SLH-DSA. The certificate page shows no firmware version. Luna M7 is a separate module from the Luna T7 of certificate #5450; it is listed here for reference and decides no cell.
- https://csrc.nist.gov/projects/cryptographic-module-validation-program/modules-in-process/modules-in-process-list (last updated 12/31/2026; checked 2026-12-31)
  - "Thales Luna K7 Cryptographic Module", status Review (11/4/2026); "Thales Cryptovisor K7 Cryptographic Module", status Comment Resolution - CMVP (12/17/2026). The list names no firmware version, so neither entry is tied to firmware 7.9.2 here.

### Utimaco u.trust General Purpose HSM Se-Series

Checked: 2026-12-31.

Re-checked 2026-12-31: the PQ secure boot / certs cell now names NIST CMVP certificate #5223 (dated April 2026, not read at the first check); the PQ cells are unchanged; searches: https://utimaco.com/products/firmware/quantum-protect re-read (still: SLH-DSA (FIPS 205) "in progress"); the vendor blog post of 2026-04-22; the press-release list (newest 2026-12-10) and the 2026-12-10 release; a reseller article of 2026-11-23 and the Utimaco release-notes PDF it links; NIST CMVP validated-modules search (vendor Utimaco, active) and certificate #5223; NIST CMVP modules-in-process list (last updated 12/31/2026); web searches "Utimaco SecurityServer 6.6 SLH-DSA Quantum Protect release", "Utimaco "SecurityServer" "SLH-DSA" u.trust GP HSM Se-Series release" and "Utimaco "u.trust Anchor" 6.6 release notes SLH-DSA" restricted to Utimaco sites (no vendor-hosted copy found); https://delvingbitcoin.org/t/3833 read (secondary); not readable on that date: https://utimaco.com/data-protection/gp-hsm/application-package/quantum-protect (connection timed out); https://utimaco.com/products/categories/general-purpose-hardware-security-modules-hsms/utrust-general-purpose-hsm-se-series (HTTP 404); https://support.hsm.utimaco.com/ (the vendor portal named in the release notes; not tried).

- https://utimaco.com/products/firmware/quantum-protect (no date; re-read 2026-12-31, unchanged)
  - "the application package that adds Post Quantum Cryptography to the u.trust General Purpose HSM Se-Series"
  - "offers the lattice-based algorithms ML-KEM and ML-DSA and the stateful hash-based signature schemes LMS and XMSS"
  - SLH-DSA (FIPS 205): "in progress"; delivered as an "in-field upgrade"
  - "More algorithms such as SLH-DSA are on the roadmap."
- https://utimaco.com/news/press-releases/utimaco-launches-quantum-protect-solution-and-free-pqc-simulator (2025-04-02)
  - "the Post Quantum Cryptography application package for its u.trust General Purpose HSM (Hardware Security Modules) Se-Series"
- https://utimaco.com/news/press-releases/utimacos-quantum-protect-algorithms-successfully-passed-nist-testing (2025-10-14)
  - "the implementations of the Post Quantum-Crypto (PQC) algorithms LMS, ML-KEM and ML-DSA, successfully passed the CAVP testing"
- https://utimaco.com/news/press-releases/utimaco-only-vendor-offer-full-fips-140-3-certification-its-hardware-security (2026-05-12)
  - "u.trust GP HSM Se-Series, has obtained FIPS 140-3 Level 3 certification"
  - The press release gives no certificate number or firmware version; Quantum Protect is not mentioned in the certified scope.
- https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/5223 (validated 2026-04-01, update 2026-04-22; sunset 2031-03-31; checked 2026-12-31; missing from v0.1)
  - Module "u.trust Anchor", vendor Utimaco IS GmbH, FIPS 140-3, Overall Level 3. Its approved algorithms list has no ML-DSA, ML-KEM, SLH-DSA, LMS or XMSS. The page shows no firmware version.
  - The certificate page does not say "Se-Series". The link between the module name "u.trust Anchor" and the Se-Series is the vendor's naming (the hardware table in the vendor release notes listed below as secondary).
- https://csrc.nist.gov/projects/cryptographic-module-validation-program/modules-in-process/modules-in-process-list (last updated 12/31/2026; checked 2026-12-31)
  - "u.trust Anchor CSe", Utimaco IS GmbH, status "Comment Resolution - Lab" (12/9/2026).
- https://utimaco.com/news/blog-posts/post-quantum-hsm-migration-2029 (2026-04-22; checked 2026-12-31)
  - "Utimaco's Quantum Protect package activates on existing u.trust GP HSM Se-Series and u.trust GP HSM CSe-Series hardware."
  - "ML-DSA (FIPS 204), ML-KEM (FIPS 203) and LMS are NIST CAVP validated and shipping today."
  - "SLH-DSA (FIPS 205) is on the roadmap."
- https://utimaco.com/data-protection/gp-hsm/application-package/blockchain-protect (no date)
  - "Upgrades your HSM with algorithms such as BIP-32, BIP-44, SLIP-0010"
  - "enables the secure generation of blockchain-specific public and private keys within the HSM's protected environment"
- Searches run: "Utimaco CryptoServer secp256k1 ECDSA supported curves" and "Utimaco HSM secp256k1 site:utimaco.com" found no current Utimaco page naming secp256k1.
- **Secondary** (a vendor-authored document read from a reseller's copy; not found on a public Utimaco URL; decides no cell): https://crypto-hsm.com/wp-content/uploads/Security_Server_utrust_Anchor_Release_Notes-6.6.pdf ("u.trust GP HSM Release Notes", Product Version 6.6, Document No. 2023-0031, dated 2026-08-12; checked 2026-12-31)
  - Section 3.2: "The SLH‑DSA algorithm is now exposed through the CXI firmware interface and integrated into the PKCS #11 provider according to the PKCS #11 v3.2 specification."
  - "CKM_SLH_DSA (pure) is supported for single-part operations only"; "cxitool doesn't support pre-hash mechanisms yet". The document does not say whether SLH-DSA needs the Quantum Protect licence.
  - "The u.trust HSM is certified to FIPS 140-3 Level 3, but only with specific firmware versions: 6.0.1-c for u.trust Se Series, 6.0.3-c for u.trust CSe Series"
  - This statement and the vendor's Quantum Protect page (SLH-DSA "in progress", re-read 2026-12-31) differ. The table keeps the vendor page's wording.

### AWS KMS

Checked: 2026-12-31.

Re-checked 2026-12-31: ML-DSA data key pairs added on 2026-12-22 (PQ signatures cell; ML-KEM cell notes data key pairs since 2026-10-23); levels unchanged; searches: the document history re-read (two entries dated 2026-12-22); https://docs.aws.amazon.com/kms/latest/developerguide/data-key-pairs.html; the GenerateDataKeyPair API reference; pqkeys.html re-read (still ML-DSA and ML-KEM only; no SLH-DSA); web searches "AWS KMS post-quantum December 2026 "What's New" ML-DSA OR ML-KEM OR SLH-DSA" and ""AWS KMS" "ML-DSA" "data key pairs" GenerateDataKeyPair aws.amazon.com about-aws whats-new 2026/12" (no What's New post dated December 2026 found; documentation only); https://delvingbitcoin.org/t/3833 read (secondary); not readable on that date: none.

- https://aws.amazon.com/about-aws/whats-new/2025/06/aws-kms-post-quantum-ml-dsa-digital-signatures (2025-06-13)
  - "three new key specs (ML_DSA_44, ML_DSA_65, and ML_DSA_87)"
  - "This new feature is generally available"
- https://aws.amazon.com/about-aws/whats-new/2026/10/kms-ml-kem-post-quantum/ (2026-10-26)
  - "KMS supports all three ML-KEM key specs defined in NIST FIPS 203: ML-KEM-512, ML-KEM-768, and ML-KEM-1024."
  - "KMS protects the private key of an ML-KEM key pair in FIPS 140-3 Level 3 validated hardware security modules (HSMs)."
  - "ML-KEM is available in all AWS Regions where KMS is available, except the the Middle East (UAE)" (the duplicated "the" is on the page)
- https://docs.aws.amazon.com/kms/latest/developerguide/dochistory.html (entries dated 2025-06-13, 2025-11-07, 2026-10-23, 2026-12-22; re-read 2026-12-31)
  - "With AWS KMS, you can now generate ML-DSA data key pairs (ML_DSA_44, ML_DSA_65, and ML_DSA_87)." (December 22, 2026; the entry carries no GA or preview label)
  - "You can also generate ML-KEM data key pairs with the GenerateDataKeyPair and GenerateDataKeyPairWithoutPlaintext operations." (October 23, 2026)
  - "With AWS KMS, you can now create post-quantum ML-KEM keys (ML_KEM_512, ML_KEM_768, and ML_KEM_1024)" (October 23, 2026)
  - "AWS KMS supports new KeySpec ECC_NIST_EDWARDS25519." (November 7, 2025)
- https://docs.aws.amazon.com/kms/latest/developerguide/pqkeys.html (no date)
  - "ML-KEM keys are not available in the China Regions." (UAE and Bahrain are not named here.)
  - "AWS KMS creates and protects all ML-DSA keys and signature operations in FIPS 140-3 Security Level 3 validated hardware security modules."
- https://docs.aws.amazon.com/kms/latest/developerguide/symm-asymm-choose-key-spec.html (no date)
  - "ECC_SECG_P256K1 (secp256k1), commonly used for cryptocurrencies."
  - "The private key that generates signatures never leaves AWS KMS unencrypted."
- https://docs.aws.amazon.com/kms/latest/APIReference/API_GenerateDataKeyPair.html (no date; checked 2026-12-31)
  - "Returns a unique asymmetric data key pair for use outside of AWS KMS. This operation returns a plaintext public key, a plaintext private key, and a copy of the private key that is encrypted under the symmetric encryption KMS key you specify."
  - "The ML-KEM and ML-DSA key specs are not available in the China Regions."
  - Data key pairs are not KMS keys; the "Key non-extractable" cell describes KMS keys.

### AWS CloudHSM

Checked: 2026-12-31.

Row added 2026-12-31. AWS CloudHSM is a separate service from AWS KMS. All vendor dates below precede 2026-12-14; the row was missing from v0.1.

Re-checked 2026-12-31: new row; searches: the AWS CloudHSM user guide pages document-history.html, pkcs11-key-types.html, latest-releases.html, client-version-previous.html, cloudhsm_cli-key-attributes-table.html and pkcs11-attributes-interpreting.html; not readable on that date: of client-version-previous.html only the first 100,000 of 207,644 characters were read (the 5.18.0 notes are inside the part read).

- https://docs.aws.amazon.com/cloudhsm/latest/userguide/pkcs11-key-types.html (no date; checked 2026-12-31)
  - "Generate ML-DSA[3] key pairs with parameter sets ML-DSA-44, ML-DSA-65, and ML-DSA-87."
  - "[3] Starting September 1, 2026, ML-DSA is available in FIPS mode for hsm2m.medium clusters."
  - "Generate keys with the secp224r1 (P-224), secp256r1 (P-256), secp256k1 (Blockchain), secp384r1 (P-384), secp521r1 (P-521), and ed25519[2] curves." / "[2] Only supported on hsm2m.medium instances in non-FIPS mode."
  - "Generate 2048-bit to 4096-bit RSA keys, in increments of 256 bits."
  - No ML-KEM or SLH-DSA string on the page.
- https://docs.aws.amazon.com/cloudhsm/latest/userguide/client-version-previous.html (no date; checked 2026-12-31)
  - Under 5.18.0: "Added support for ML-DSA (Module-Lattice-Based Digital Signature Algorithm, FIPS 204) post-quantum key generation, signing, and verification."
- https://docs.aws.amazon.com/cloudhsm/latest/userguide/document-history.html (entry dated 2026-08-18; checked 2026-12-31)
  - "Released AWS CloudHSM client version 5.18.0." (August 18, 2026; 5.18.1 followed on November 4, 2026)
- https://docs.aws.amazon.com/cloudhsm/latest/userguide/cloudhsm_cli-key-attributes-table.html (no date; checked 2026-12-31)
  - Attribute `extractable`: "Default: True" / "Can be changed from true to false on hsm2m.medium instances, but not from false to true." / "Cannot be modified on hsm1.medium instances."
  - Attribute `key-type`: "Possible values: aes , rsa , ec , and ml-dsa"
- https://docs.aws.amazon.com/cloudhsm/latest/userguide/pkcs11-attributes-interpreting.html (no date; checked 2026-12-31)
  - First attribute table: CKA_EXTRACTABLE is marked supported for "ML-DSA private" keys, default value "True".
  - "ML-DSA key import through C_CreateObject is not supported. To use ML-DSA keys, generate them directly on the HSM using C_GenerateKeyPair ."
- Not checked in this version: what export an extractable key allows (for example key wrapping), which HSM types other than hsm2m.medium support ML-DSA, and the FIPS certificate of the HSM.

### Google Cloud KMS

Checked: 2026-12-31.

Re-checked 2026-12-31: no change; searches: the release notes re-read (entries since September 2026: 2026-09-23 Cloud EKM external key migration, 2026-11-18 Cloud HSM for Google Workspace self-service; none on PQC); the algorithms page re-read (PQ signing and KEM algorithms still under software only; EC_SIGN_SECP256K1_SHA256 under hsm and hsm-single-tenant); web search "Google Cloud KMS post-quantum Cloud HSM ML-DSA OR ML-KEM hardware protection level December 2026" (nothing dated on or after 2026-12-14; no Cloud HSM PQ date); https://delvingbitcoin.org/t/3833 read (secondary; consistent with the row); not readable on that date: none.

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

Checked: 2026-12-31.

Re-checked 2026-12-31: no change; searches: about-keys re-read (still updated 2026-11-17; RSA, EC, oct-HSM only; the AES-256 "quantum-resistant" sentence unchanged); managed-hsm/about-keys-details re-read (still updated 2026-06-12; no ML-DSA or ML-KEM); https://learn.microsoft.com/en-us/azure/cloud-hsm/overview read (Azure Cloud HSM, updated 2026-10-22; no post-quantum statement); web search "Azure Key Vault OR "Managed HSM" OR "Azure Cloud HSM" ML-DSA ML-KEM post-quantum preview December 2026" (no Microsoft page announcing ML-DSA or ML-KEM keys); https://delvingbitcoin.org/t/3833 read (secondary; consistent with the row); not readable on that date: none.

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
