# Secure elements, TPMs and security keys

Part of the [post-quantum hardware readiness reference](../README.md), version v0.1.

Checked 2026-12-14. Primary sources unless marked "secondary". Maturity scale: Silicon / Firmware / Software-SDK / Announced / Nothing public. "Nothing public" lists the searches run. Silence is never read as support.

## Table

| Device | Class | Signs today | Key non-extractable | PQ signatures (maturity) | ML-KEM (maturity) | PQ secure boot / update | RNG (vendor statement) | Checked |
|---|---|---|---|---|---|---|---|---|
| Microchip ATECC608B | Secure element | ECDSA on NIST P-256 only (plus ECDH). | Configurable per slot ("No Read" = secret); vendor: internally generated private key "can never be known outside of the device". | Nothing public for ATECC608B (Microchip PQC exists on other product lines, e.g. MEC175xB) | Nothing public for ATECC608B | Nothing public | Designed to meet NIST SP 800-90A/B/C (vendor); NIST entropy certificate E46 (SP 800-90B) lists ATECC608B | 2026-12-14 |
| NXP EdgeLock SE050 (SE051 noted) | Secure element | ECDSA, EdDSA; NIST P-192 to P-521, Brainpool, Koblitz incl. secp256k1, Ed25519; RSA up to 4096. | Yes for private keys: ReadObject returns an error for a private key, only the public key of a pair. Transient objects can be exported, always encrypted and MAC'ed by the chip. | Nothing public for SE050/SE051. NXP: next-generation SEs will have PQC hardware: Announced, no date. | Nothing public for SE050/SE051 | Nothing public for SE050/SE051 | TRNG NIST SP800-90B, AIS31; DRBG NIST SP800-90A, AIS20; CC EAL 6+ (OS level); FIPS 140-2 L3 (SE050F only) | 2026-12-14 |
| Infineon OPTIGA Trust M | Secure element | ECC NIST P-256/384/521, Brainpool r1 256/384/512; RSA 1024/2048. No Ed25519 or secp256k1 listed. | Yes for key-store slots (read commands blocked "even if the metadata states the access rights differently"); but key generation can optionally export the private key to the host. | Nothing public | Nothing public | Nothing public | "TRNG, DRNG" (no standard named); CC EAL 6+ certified hardware | 2026-12-14 |
| STMicroelectronics STSAFE-A110 / A120 | Secure element | A120: ECDSA and EdDSA; NIST P-256/384/521, Brainpool 256/384/512, Edwards 25519. A110: ECDSA, NIST or Brainpool 256/384. No secp256k1 or RSA listed. | Not stated for ECC private keys in either datasheet (on-chip key-pair generation is listed; no export claim found, none inferred) | Nothing public for STSAFE-A (ST describes a "Certified NesLib-PQML library" for a different chip, ST33K1M5) | Nothing public for STSAFE-A | Nothing public (A110/A120 offer classical signature verification for host secure boot) | A120: entropy source NIST SP 800-90B compliant; CC EAL5+ AVA_VAN.5. A110: CC EAL5+ AVA_VAN5; no RNG standard stated | 2026-12-14 |
| TCG TPM 2.0 Library Specification | Specification | v185 defines RSA, ECDSA over NIST P-192 to P-521, BN, SM2, Brainpool, plus EdDSA (Curve25519/448) new in v185. No secp256k1 curve ID. | Configurable per object attributes (fixedTPM, fixedParent, sensitiveDataOrigin). | Spec: ML-DSA and HashML-DSA added in Version 185 (published 2026-03-12). No SLH-DSA or FN-DSA. | Spec: ML-KEM added in Version 185 (with Encapsulate/Decapsulate commands) | LMS and XMSS IDs added to the informative Algorithm Registry 1.34 reference in Version 1.83 (2024) | n/a (specification) | 2026-12-14 |
| Infineon OPTIGA TPM SLB 9672 / SLB 9673 | Discrete TPM | TPM 2.0 rev 1.59: RSA 1024/2048/3072/4096; ECC NIST P-256, P-384, BN P-256. | Configurable per TPM 2.0 object attributes; no SLB-specific vendor statement found | XMSS only for firmware-update verification (see the PQ secure boot / update column). ML-DSA: Announced for the *next-generation* OPTIGA TPM, no date; not SLB 9672. | Announced for the next-generation OPTIGA TPM, no date; not SLB 9672 | Shipped in device since 2022: "PQC-protected firmware update mechanism" (vendor datasheet); XMSS in addition to ECDSA (scheme name: secondary press). Vendor does not say ROM vs firmware. | NIST SP 800-90A DRBG with SP 800-90B entropy source; CC EAL4+ AVA_VAN.4 (targeted); FIPS 140-2 L2: CMVP #4347 (SLB 9672 FW 15.25) and #4467 (SLB 9672 FW 16.25 / SLB 9673 FW 26.25), both Historical | 2026-12-14 |
| Yubico YubiKey 5 series (FW 5.7 / 5.8) | Security key | RSA 2048/3072/4096, ECC P-256, P-384, Ed25519 (PIV since 5.7); OpenPGP also secp256k1, secp521r1, Brainpool (since 5.2.3). | Yes: "a YubiKey will never return a private key" | Nothing on YubiKey 5 (firmware cannot be updated). A separate next-gen YubiKey with ML-DSA is in public beta since 2026-11-03, "not production use": Announced/beta, other device. | Same: none on YubiKey 5; ML-KEM in the next-gen beta device only | Not applicable: YubiKey firmware cannot be updated | No RNG statement found. FIPS Series (FW 5.7.4): FIPS 140-3 L2, physical L3 (cert #5291) | 2026-12-14 |
| Nitrokey 3 | Security key | RSA 2048-4096; NIST P-256/384/521; Ed25519/Curve25519; secp256k1; Brainpool 256/384/512 (secure element SE05x, USB only). | Yes per vendor: private keys "cannot be exported/stolen" | Nothing public (vendor 2023: not "in the near future") | Nothing public | No PQ scheme stated; "Only signed firmware updates can be installed." | "Physical random number generator (TRNG)"; secure element CC EAL6+ | 2026-12-14 |
| Google Titan Security Key | Security key | Current FIDO2 model: Google publishes no algorithm list. Older U2F model (FIPS policy, HW H1B2, FW 1.2): ECDSA P-256. | U2F model: origin keys "Never exits the module". Current model: secure element stated; no export statement found. | Nothing public for Titan. Google research: hybrid ECDSA + Dilithium in OpenSK open-source firmware (2023): Software/research, not Titan. | Nothing public | Nothing public | U2F model: HMAC_DRBG per SP 800-90Arev1, NDRNG seed; FIPS 140-2 L1 (cert 4574, now historical). Current model: none stated. | 2026-12-14 |

## Sources per row

All URLs were checked on 2026-12-14 unless noted. "Date" is the date of the vendor statement (document revision, post or release date); "undated" when the page shows none.

### Microchip ATECC608B

Checked: 2026-12-14.

- https://onlinedocs.microchip.com/oxy/GUID-5C346303-A9CB-4341-B67F-4354AB92FE04-en-US-3/GUID-404D6C76-495B-4F8F-B534-2590E9C3102C.html (vendor ATECC608B CryptoAuthentication Device Summary Data Sheet, section 1.3; undated, page footer "© Copyright 1998-2024")
  - Signs: "The device features hardware acceleration for the NIST standard P256 prime curve."
  - Signs: supports "ECDSA signature generation, ECDH key agreement and ECDSA public key signature verification."
  - Key: private key generation happens internally "to ensure that the private key can never be known outside of the device."
  - RNG: "designed to meet the requirements documented in the NIST 800-90A, 800-90B and 800-90C documents."
- https://onlinedocs.microchip.com/oxy/GUID-0D9D3905-C601-42C6-96F8-E8127F9AD3FA-en-US-1/GUID-BC9A7985-FFEF-46A1-88A9-24711F93DF6D.html (vendor ATECC608B-TNGLoRaWAN data sheet, section 2.2.2; undated)
  - Key (configurable): "No Read": "Slot is considered secret and its contents cannot be read with the Read command."
- https://csrc.nist.gov/projects/cryptographic-module-validation-program/entropy-validations/certificate/46 (NIST ESV entropy certificate E46; validation 5/15/2023, update 9/28/2023)
  - RNG: entropy source "ECC608 NRBG Entropy Source", standard "SP 800-90B"; listed devices include ATECC608A, ATECC608B, ATECC608C.
- Context, not this device: https://ir.microchip.com/news-events/press-releases/detail/1312/microchip-brings-hardware-quantum-resistance-to-embedded-controllers (vendor press release, date: May 15, 2025)
  - "MEC175xB embedded controllers" with ML-DSA, LMS verification and ML-KEM "implemented in immutable hardware." This is an embedded controller, not the ATECC608B.
- The page https://www.microchip.com/en-us/product/atecc608b could not be read; the row rests on the vendor data sheets and the NIST entropy certificate above.
- PQ: Nothing public for ATECC608B. Searches run: "Microchip post-quantum ML-DSA ML-KEM secure element CryptoAuthentication 2026"; "Microchip post-quantum ML-DSA secure element announcement". Results named only MEC175xB and root-of-trust controllers, no CryptoAuthentication part. Re-run 2026-12-14: a Microchip release of 2026-12-10 (GlobeNewswire copy, https://finviz.com/news/432603/microchip-and-pmc-solutions-accelerate-transition-to-post-quantum-cryptography; microchip.com could not be read) names TS1800, TS50x, MEC175xB, dsPIC33, PIC64 and other lines, not ATECC608 or CryptoAuthentication.

### NXP EdgeLock SE050 (SE051 noted)

Checked: 2026-12-14.

- https://www.nxp.com/docs/en/data-sheet/SE050-DATASHEET.pdf (vendor product data sheet, Rev. 3.8, date: 18 October 2023)
  - Signs: ECC "ECDSA, ECDH, ECDHE, EdDSA"; curves "ECC NIST (192 to 521 bit)", "Brainpool (160 to 512 bit)", "Twisted Edwards Ed25519 / Montgomery Curve25519", "Koblitz (192 bit to 256 bit)"
  - Signs: "RSA cipher for de-/encryption (up to 4096 bit)"
  - RNG: "TRNG NIST SP800-90B, AIS31"; "DRBG NIST SP800-90A, AIS20"
  - RNG: "AIS20 compliant pseudo random number generator (PRNG) with class DRG.4 generator initialized by a TRNG compliant to AIS31 class PTG.2"
  - Cert: "CC EAL6+ (HW+JCOP), FIPS 140-2 L3"; FIPS note: "FIPS certification require a specific product type."
- https://www.nxp.com/docs/en/application-note/AN12413.pdf (vendor SE050 APDU Specification, Rev. 2.12, date: 24 March 2021)
  - Key: "If the object is a private key or a symmetric key or a userID, the command will return an error."
  - Key: "If the object is a key pair, the command will return the key pair's public key."
  - Key export: "Users can export transient Secure Objects to a non-trusted environment (e.g., host controller)." and "Exported credentials are always encrypted and MAC'ed."
  - Signs: the supported-curve table lists "Secp256k1" alongside NIST_P256 and NIST_P384.
- https://www.nxp.com/products/SE050 (vendor product page, undated; footer ©2006-2026)
  - Cert: "Common Criteria EAL 6+ certified up to OS level"; RNG: "TRNG compliant to NIST SP800-90B"
- https://www.nxp.com/products/SE051 (vendor product page; data sheet listed as Rev 2.0, Jul 8, 2024)
  - SE051 "supports applet updates in the field"; "Common Criteria EAL 6+ certified up to OS level". No PQ text.
- https://www.nxp.com/company/about-nxp/smarter-world-blog/BL-SECURING-TOMORROW-PQC-STRATEGY (vendor blog, date: November 10, 2025)
  - Announced, no date, unnamed parts: next-generation secure elements "will also feature dedicated PQC hardware support and can be included as a ready-to-use solution"
  - LMS is named for NXP processors/MCUs, not SE050: "including the option to use Leighton-Micali Signatures (LMS) as defined in the Special Publication 800-208"
- PQ: Nothing public for SE050/SE051. Searches run: "NXP EdgeLock SE050 post-quantum ML-DSA ML-KEM"; "NXP EdgeLock secure element post-quantum cryptography announcement ML-KEM ML-DSA 2025 2026"; "NXP SE051 secure element datasheet post-quantum OR PQC". SE050 data sheet and SE050/SE051 product pages have no PQ text.

### Infineon OPTIGA Trust M

Checked: 2026-12-14.

- https://github.com/Infineon/optiga-trust-m-overview/blob/main/docs/pdf/OPTIGA_Trust_M_Datasheet_v3.70.pdf (vendor datasheet, Revision 3.70, date: 2024-10-09)
  - Signs: "ECC: NIST curves up to P-521, Brainpool r1 curve up to 512," and "RSA® up to 2048,"
  - Signs: algorithm table rows "ECC NIST P256/384", "ECC NIST P521,", "ECC Brainpool P256/384/512 r1"; "RSA 1024/2048"
  - Cert: "Based on Common Criteria EAL 6+ (high) certified hardware"
  - RNG: "Random generation TRNG, DRNG, Pre-Master secret for RSA® Key exchange"
- https://github.com/Infineon/optiga-trust-m-overview/blob/main/docs/pdf/OPTIGA_Trust_M_Solution_Reference_Manual_v3.70.pdf (vendor reference manual, Revision 3.70, date: 2024-10-09)
  - Key: for device private key objects, "The GetDataObject and SetDataObject commands are not allowed for the data part of the key object even if the metadata states the access rights differently"
  - Key (export option): the generated private key "could be either stored in OPTIGA™ Trust M (static private key from key store or volatile session based) or exported to host"
- The page https://infineon.com/OPTIGA-Trust-M could not be read; the row rests on the vendor datasheet and reference manual above.
- PQ: Nothing public for Trust M. Searches run: "Infineon OPTIGA Trust M post-quantum ML-KEM ML-DSA"; "Infineon OPTIGA Trust PQC 2026 announcement secure element ML-KEM". Datasheet and reference manual v3.70 have no PQ text. Infineon's PQC announcements found name the TPM line and the TEGRION controller, not Trust M.

### STMicroelectronics STSAFE-A110 and STSAFE-A120

Checked: 2026-12-14.

- https://www.st.com/resource/en/datasheet/stsafe-a120.pdf (vendor datasheet DS14609, Rev 3, date: August 2026)
  - Signs: supported curves "NIST P-256 P-384, P-521", "Brainpool P-256 P-384, P-512", "Edwards 25519", "Curve25519"
  - Signs: "Digital signature generation and verification (ECDSA and EdDSA)"
  - RNG: "Random number generator with NIST SP 800-90B compliant entropy source"
  - Cert: "CC EAL5+ AVA_VAN.5, and ALC_DVS.2 Common Criteria certified"
  - Boot: "Signature verification service (secure boot and firmware upgrade)"
  - Key: "On-chip key pair generation". The only "never leaves" statement found concerns the AES local envelope key: "it never leaves the STSAFE-A120."
- https://www.st.com/resource/en/datasheet/stsafe-a110.pdf (vendor datasheet DS13039, Rev 2, date: April 2026)
  - Signs: "Elliptic curve cryptography (ECC) with NIST or Brainpool 256-bit and 384-bit curves"
  - Cert: "CC EAL5+ AVA_VAN5 Common Criteria certified"
- Context, not STSAFE-A: https://www.st.com/resource/en/product_presentation/pqc-presentation-overview.pdf (vendor presentation; PDF created June 15, 2026)
  - "Certified NesLib-PQML library for ST33K1M5 secure MCU"; "ML-KEM for key encryption / ML-DSA for digital signatures". The deck does not name STSAFE-A.
- The pages https://www.st.com/en/secure-mcus/stsafe-a120.html, https://www.st.com/en/secure-mcus/stsafe-a110.html and https://www.st.com/content/st_com/en/about/innovation-and-technology/security/quantum-ready-security.html could not be read; the row rests on the two vendor datasheets above.
- PQ: Nothing public for STSAFE-A. Searches run: "STMicroelectronics STSAFE post-quantum ML-DSA ML-KEM secure element 2026"; "STSAFE-A120 product page ECDSA P-384 brainpool Ed25519 CC EAL5+". A110/A120 datasheets have no PQ text.

### TCG TPM 2.0 Library Specification

Checked: 2026-12-14.

- https://trustedcomputinggroup.org/resource/tpm-library-specification/ (specification body page; read 2026-12-14)
  - "Trusted Platform Module 2.0 Library Specification, Version 185 – March 2026"; prior: "Version 184" (March 2025), Revision 01.83 (March 2024).
- https://cdn.trustedcomputinggroup.org/production/Trusted_Platform_Module_2_0_Library_Part_0_Introduction_Version_185_pub_7b38bc08cb.pdf (Part 0, Version 185, footer "2026/03/12 | Published")
  - Version 185: "Introduced support for ML-DSA, HashML-DSA, and ML-KEM."
  - Version 185: "Introduced support for EdDSA, HashEdDSA, and DHKEM."
  - Version 185: Encapsulate/Decapsulate "can be used with KEMs such as ML-KEM and DHKEM."
  - Version 1.83: "Updated the informative to Algorithm Registry 1.34. Added LMS, XMSS, XOF, KMAC."
- https://cdn.trustedcomputinggroup.org/production/Trusted_Platform_Module_2_0_Library_Part_2_Structures_Version_185_pub_c0a962a931.pdf (Part 2, Version 185, 2026/03/12, Published)
  - Algorithm IDs: "TPM_ALG_MLKEM 0x00A0 NIST FIPS 203 ML-KEM"; "TPM_ALG_MLDSA 0x00A1 NIST FIPS 204 ML-DSA"; "TPM_ALG_HASH_MLDSA 0x00A2". No SLH-DSA or FN-DSA ID in Part 2.
  - Curves: entries include "TPM_ECC_NIST_P256 0x0003" and "TPM_ECC_CURVE_25519 0x0040 curve to support EdDSA"; the curve table has no secp256k1 entry.
  - Key attributes: "fixedTPM does not indicate that key material resides on a single TPM (see sensitiveDataOrigin)."
- https://trustedcomputinggroup.org/new-computing-specification-implements-pqc-measures-to-protect-users-from-quantum-attacks/ (specification body announcement, date: March 22, 2026)
  - "Releasing our first TPM specification with PQC capabilities"; adds "ML-KEM (including Endorsement Keys) and ML-DSA (including Attestation Keys)."
- Note: a specification is not a chip. No TPM product in this file states conformance to Version 185.
- Outside this file (not rows in this version):
  - https://www.sealsq.com/hubfs/Data%20Sheets/QVaultTPM_185_Datasheet.pdf?hsLang=en (SEALSQ QVault TPM 185, "Technical Datasheet (PRELIMINARY)", TPR1026A, Revision A, 29 Jun 2026): "compliant with the Trusted Computing Group (TCG) TPM 2.0 specifications, revision 1.85"; lists ML-KEM and ML-DSA. Product page https://www.sealsq.com/products/secure-element/tpm/qvaulttpm (undated): "Sampling and availability planned for November 2026". No shipment confirmed as of 2026-12-14.
  - https://csrc.nist.gov/projects/cryptographic-algorithm-validation-program/details?product=21804 (NIST CAVP A8937, first validated 9/9/2026): "ST33KTPM Trusted Platform Module cryptographic component", version ST33KTPM_CRYPTO_PQC_1_0; lists ML-DSA, ML-KEM and LMS SigVer. An algorithm validation, not a module certificate and not a claim of Version 185 conformance.

### Infineon OPTIGA TPM SLB 9672 and SLB 9673

Checked: 2026-12-14.

- https://www.infineon.com/assets/row/public/documents/30/49/infineon-slb9672-tpm20-spi-fw15xx-ds-rev1-8-2026-01-07-datasheet-en.pdf (vendor datasheet, SLB 9672 FW15.xx, Revision 1.8, date: 2026-01-07)
  - Spec: "Compliant with TCG TPM Library specification revision 1.59"
  - Update: "PQC-protected firmware update mechanism"
  - Signs: "RSA (1024, 2048, 3072 and 4096 bit)"; "ECC (NIST P256, NIST P384, BN P256)"
  - RNG: "Random Number Generator (RNG) implemented according to NIST SP 800-90A using entropy source according to NIST SP 800-90B"
  - Cert: "Common Criteria, level EAL4+, AVA_VAN.4 (moderate)" (targeted); "FIPS 140-2 Level 2 — (targeted) — Certificate number 4347"
- https://embeddedcomputing.com/technology/security/software-security/infineon-launches-worlds-first-tpm-with-a-pqc-protected-firmware-update-mechanism (secondary; trade press, date: February 17, 2022)
  - Scheme: "a post-quantum cryptography (PQC) protected firmware update mechanism using XMSS signatures."
- https://www.aap.com.au/aapreleases/cision20260603ae74211/ (Infineon press release via PR Newswire syndication, dateline "MUNICH, June 3, 2026")
  - Announced, next-generation part, no date: "The roadmap to full post-quantum security is completed by Infineon's next-generation OPTIGA TPM, embedding algorithms including ML-KEM and ML-DSA"
- https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4347 (NIST CMVP; validated 10/24/2022, last update 4/22/2026)
  - "Trusted Platform Module 2.0 SLB 9672", firmware 15.25.19744; FIPS 140-2, overall level 2; status "Historical". No LMS or XMSS entry. This is the certificate the FW15.xx datasheet above names; the datasheet still says "(targeted)".
- https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4467 (NIST CMVP; validated 4/7/2023, last update 4/23/2026)
  - "Trusted Platform Module 2.0 SLB 9672 FW 16.25 and SLB 9673 FW 26.25"; FIPS 140-2, overall level 2; status "Historical". Approved algorithm list shows no LMS or XMSS entry. A separate firmware line (FW16/FW26), not the FW15.xx line of the datasheet.
- No FIPS 140-3 certificate for SLB 9672/9673 was found (CMVP search and the Modules In Process list, 2026-12-14).
- The 2022 launch release at https://infineon.com/cms/en/about-infineon/press/market-news/2022/INFCSS202202-051.html could not be read; the scheme name rests on the trade-press report above.
- Key non-extractability: no SLB 9672-specific vendor statement found; behavior follows the TPM 2.0 object attributes (see the TCG TPM 2.0 Library Specification row).

### Yubico YubiKey 5 series

Firmware 5.7 / 5.8. Checked: 2026-12-14.

- https://www.yubico.com/ch/store/compare/ (vendor store comparison, undated)
  - Signs, "Cryptographic Specifications": "RSA 2048", "RSA 3072", "RSA 4096", "ECC P256", "ECC P384", "ED25519", "X25519"
- https://docs.yubico.com/hardware/yubikey/yk-tech-manual/yk5-firmware-5.7.html (vendor technical manual, undated; © 2026)
  - PIV: "YubiKey firmware v5.7.x and later firmware supports RSA-3072, RSA-4096, Ed25519, and X25519 key types."
  - Cert: "YubiKeys 5 FIPS Series with firmware v5.7.4 is validated and certified for FIPS 140-3 Security Level 2, Physical Level 3" (CMVP Certificate #5291)
- https://developers.yubico.com/PGP/YubiKey_5.2.3_Enhancements_to_OpenPGP_3.4.html (vendor developer page, undated)
  - "YubiKeys support the following Elliptic Curve algorithms in addition to RSA (Firmware 5.2.3 and above only)": list includes "secp256k1", "secp521r1", "brainpoolP256r1", "ed25519 (sign / auth only)"
- https://docs.yubico.com/hardware/yubikey/yk-tech-manual/yk5-firmware-5.8.html (vendor technical manual, undated)
  - CTAP 2.3 features table: "attestationFormatsPreference for post-quantum enabled ecosystems" (protocol signaling; no PQ algorithm on the device)
  - "There have been no material changes to the other protocols, such as PIV and YubiOTP in firmware 5.8."
- https://docs.yubico.com/hardware/yubikey/yk-tech-manual/yk5-firmware-overview.html (vendor, undated)
  - "Once programmed, YubiKeys cannot be updated to another version."
- https://docs.yubico.com/yesdk/users-manual/application-piv/private-keys.html (vendor SDK manual, undated)
  - Key: "Note that a YubiKey will never return a private key."
- https://developers.yubico.com/U2F/Protocol_details/Key_generation.html (vendor, undated)
  - Key (FIDO U2F device key): "and never leaves the YubiKey in any form"
- https://www.yubico.com/blog/future-proofing-authentication-a-look-at-the-future-of-post-quantum-cryptography/ (vendor blog, date: October 21, 2025)
  - "PQ algorithms have bigger footprints; they don't fit on today's keys."
- https://www.yubico.com/pqc-beta-program (vendor page; beta start date given as November 3, 2026)
  - "The next-gen YubiKey is in Beta, with post-quantum cryptography built in."
  - "ML-DSA (FIPS 204) for digital signatures and ML-KEM (FIPS 203) for key encapsulation"
  - "early access for testing and evaluation, not production use"
- https://www.yubico.com/blog/post-quantum-cryptography-readiness/ (vendor blog, date: December 3, 2026)
  - "We also distributed beta units of our next-generation, PQC-ready YubiKey to customers and partners."
- RNG: no Yubico RNG statement found on the pages read.

### Nitrokey 3

Checked: 2026-12-14.

- https://nitrokey.com/files/doc/Nitrokey_3_factsheet.pdf (vendor factsheet, "Version: 11/2026")
  - Signs: "Secure key storage: RSA 2048-4096, NIST P-256, P-384, P-521"
  - Signs: "Ed25519/Curve25519, Koblitz (secp256k1), brainpoolP256r1, brainpoolP384r1, brainpoolP512r1"
  - Key: "Your private keys are securely stored in Nitrokey and cannot be exported/stolen."
  - SE: "A secure element (SE05x) is used as cryptographic storage"; "the secure element can only be used via USB but not via NFC."
  - Cert: "Certification of the tamper-proof secure element according to CC EAL6+"
  - RNG: "Physical random number generator (TRNG)"
  - Update: "Integrity: Only signed firmware updates can be installed." (signature scheme not named)
- https://www.nitrokey.com/node/593 (vendor blog, dated "10.11.2023")
  - PQ: "No, at least not in the near future, because the FIDO specification doesn't cover post-quantum algorithms yet."
- https://www.nitrokey.com/node/600 (vendor blog, dated "21.12.2023")
  - The SE050 backend "now enables the generation of RSA-3072 and even RSA-4096 keys" (OpenPGP Card application).
- PQ: Nothing public beyond the 2023 statement. Searches run: "Nitrokey 3 secure element post-quantum ML-DSA OR Kyber"; "Nitrokey post-quantum 2026 blog ML-KEM OpenPGP Kyber Nitrokey 3 firmware". The 11/2026 factsheet has no PQ text.

### Google Titan Security Key

Checked: 2026-12-14.

- https://store.google.com/us/product/titan_security_key?hl=en-US (vendor store page, undated)
  - "The Titan Security Key uses a purpose built secure element chip made specifically for high assurance security products."
  - "Titan Security Keys include special firmware engineered by Google to verify the key's integrity"
  - The page gives no algorithm list and no PQ text.
  - On 2026-12-14 the page returned no text to an automated read; the quotes above are as read on 2026-12-07.
- https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp4574.pdf (vendor FIPS 140-2 Non-Proprietary Security Policy v1.0, "Titan Security Key, Chip Boundary", HW H1B2, FW 1.2, date: November 2, 2022; this is the U2F module, not necessarily the current FIDO2 model)
  - Signs: "ECDSA P-256 FIPS 186-4 Signature Generation"
  - RNG: "DRBG HMAC-SHA- SP 800-90Arev1 HMAC_DRBG"; "NDRNG ... Used only to seed the Approved DRBG"
  - Key: origin-specific P-256 key pair: "Never exits the module"
- https://csrc.nist.gov/projects/cryptographic-module-validation-program/certificate/4574 (NIST CMVP; validated 8/31/2023)
  - FIPS 140-2, overall level 1; status "Historical", "Moved to historical list due to sunsetting."
- https://security.googleblog.com/2023/08/toward-quantum-resilient-security-keys.html (vendor blog, date: August 15, 2023)
  - Research, not Titan: "release of the first quantum resilient FIDO2 security key implementation as part of OpenSK, our open source security key firmware"
  - "most can't be upgraded – although we are working toward it for OpenSK."
- The pages https://cloud.google.com/security/products/titan-security-key and https://support.google.com/titansecuritykey/answer/9115487 could not be read; the row rests on the store page and the FIPS security policy above.
- PQ: Nothing public for Titan. Searches run: "Google Titan Security Key specifications ECDSA P-256 secure element firmware post-quantum"; "Titan Security Key secure element firmware engineered by Google FIDO2 specs".
