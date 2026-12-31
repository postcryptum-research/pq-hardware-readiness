# Research prototypes and context (not rows)

Items that bear on post-quantum signing in hardware but are not rows of this reference: a research prototype, a measurement on a chip, an estimate for an unnamed device, or a platform that does not hold a user's signing key. None of them is a product statement. Each entry gives its source, a short quote, the date of the source and the date we checked it. The rules of the [README](../README.md) apply: "announced" is never recorded as "shipped", and silence is never read as support.

All entries checked 2026-12-31.

## Signers on general-purpose microcontrollers and application processors

### eth-hw-signer (leanXMSS on an STM32U585 board)

- What it is: open firmware for an Ethereum validator signer on a WeAct board with an STMicroelectronics STM32U585; a grant proposal with a bench measurement, not a product. The authors: "It is a general-purpose chip, not a certified secure element."
- Measured (2026-12-29, STM32U585 at 160 MHz): 68 leanXMSS signatures; "median 42 ms, range 38–71 ms over 64 in a row"; the board's own share is 35 ms; the search for the scheme's random value ran on a host laptop.
- Calculated by the authors, not measured: "about 68 in 3 s"; key generation with its tree "about 11 days per key", "so keys are made on an offline computer".
- Not built: message parsing, duty rules, a permanent leaf record, rollback protection, sealed keys, secure boot, signed updates. In the test the leaf counter was in RAM: "after each of three resets it signed the same first message on the same first leaf: 68 signatures, 65 leaves."
- Repository README: "Status: early. ... It does not yet store keys, parse messages, apply duty rules or prevent leaf reuse. Don't use it with real validator keys."
- Sources: https://research.lido.fi/t/12354 (the project's own proposal, 2026-12-29; checked 2026-12-31); https://github.com/Vany/eth-hw-signer (project repository; checked 2026-12-31). Not an STMicroelectronics statement.

### tz-eth-signer (Arm TrustZone / OP-TEE, leanXMSS behind a feature gate)

- What it is: an individual's open-source Rust remote signer for Ethereum validators that keeps BLS12-381 keys, and experimental leanXMSS code, inside Arm TrustZone under OP-TEE. No vendor and no device.
- State: releases v0.5.0-rc.1 to rc.4 (2026-12-21 to 2026-12-28) are source-only pre-releases with no assets. The post-quantum path is off in default builds: "`tz_v5::production_pq_enabled()` is hardcoded to **`false`**".
- Evidence named in the release notes is QEMU with emulated storage, not a physical board; the rc.3 notes say the release "does **not** extend to physical-board production sign-off."
- Sources: https://github.com/kannon007/tz-eth-signer (README of v0.5.0-rc.4, undated; repository created 2026-12-13; checked 2026-12-31); https://github.com/kannon007/tz-eth-signer/releases (2026-12-21 to 2026-12-28; checked 2026-12-31).

### Zirah (ML-DSA-65 on an STM32F407 with an ATECC608)

- What it is: an academic prototype of a hardware signer (arXiv, one author, 2026-11-05). Only the abstract was read.
- It signs with ML-DSA-65 on the microcontroller and with ECDSA P-256 from the ATECC608 over the same digest.
- Key storage, per the abstract: "The ATECC608 can neither store the 4,032-byte ML-DSA-65 key nor compute with it, so that key sits in ordinary flash behind readout protection, and on an earlier board, before that protection was enabled, a debugger copied it out".
- Reported: "At 168 MHz the masked signature took a median of 157 ms over 20 runs and a complete signing operation under 0.8 s". The author adds that "the leakage results come from an instruction-level emulator and nothing here is certified".
- Source: https://arxiv.org/abs/2611.08200 (submitted 2026-11-05; checked 2026-12-31). Not an STMicroelectronics or Microchip statement.

## Measurements and estimates for hardware wallets that are not releases

### Krux contributor: SHRINCS on the Kendryte K210

- **Secondary** for the Krux project: one contributor's own research, not Krux firmware. Krux itself: nothing public (repository search for "shrincs" and "post-quantum": no hits; latest release v26.11.0, 2026-12-02).
- "I built a small research POC to test whether SHRINCS is practical on an air-gapped signer without a secure element." The chip is "the chip used by Krux, a codebase I actively contribute to".
- Measured on a physical K210 board: stateless SLH-DSA fallback signing 40.473 s; BXMSS-8 key generation with P-521 10.505 s; cached stateful signing 7 ms. Emulator figures are "not calibrated against silicon".
- The chip has no rollback protection, so "stateful mode stays research-only in the POC, and restored or imported keys are forced to stateless-only". "This is research code. Do not use it with real funds."
- Source: https://delvingbitcoin.org/t/4092 (2026-12-29; checked 2026-12-31).

### Trezor firmware developer: estimate for an unnamed next model

- **Secondary** as a vendor statement: a comment in a third party's tracker; the comment does not name Trezor, and the author's profile reads "Firmware Developer @ Trezor". No device name, no date, no release.
- For leanSPHINCS signing "on a fault-injection-hardened implementation": "at least 15 seconds" with pure Keccak against "about 2 seconds" with SHAKE. "These numbers would be for our next model, which would use the STM32H5F4 with SHA3/SHAKE acceleration. We could not find any HW manufacturer supporting pure Keccak."
- Source: https://github.com/ethereum/pm/issues/2353#issuecomment-8187385864 (2026-12-29; checked 2026-12-31). Related request to the specification: https://github.com/ethereum/lean-sphincs-specs/issues/118 (2026-12-16; checked 2026-12-31).

## Secure element hardware named in a certificate

### NXP NSN4XX2M0 Series secure element

- Not an EdgeLock SE05x part: the embedded secure element of a single-chip secure element and NFC controller. No NXP statement was found that links it to the "next-generation secure elements" of NXP's 2025-11-10 blog, so the SE050/SE051 row is unchanged.
- EUCC certificate EUCC-3110-2026-2500173-01, assurance level High, issued 2026-08-12; maintenance certificate EUCC-3110-2026-2500173-01-M-01 with NXP's Security Target Lite Rev. 2.4 of 2026-09-07.
- The Security Target: "The TOE integrates dedicated hardware accelerators to support symmetric-key, public-key, and post-quantum cryptographic operations, as well as a hardware true random number generator." No algorithm is named. Cryptographic libraries and embedded software are outside the evaluated hardware, so no ML-DSA or ML-KEM function is stated.
- Source: https://certification.enisa.europa.eu/certificates/eucc-3110-2026-2500173-01_en (certificate page; the quote is from the Security Target Lite linked there, 2026-09-07; checked 2026-12-31).

## Server TEEs: the attestation signature

A server TEE does not hold a user's signing key as a device row does, but a signer that runs inside one is trusted through the TEE's attestation signature. No vendor page read states a post-quantum attestation signature.

- **AMD SEV-SNP:** nothing public on a post-quantum attestation signature. AMD's SEV developer page lists under AMD EPYC 9006 "Integrated Caliptra Post Quantum computing (PQC) support (LMS only)"; the page does not say what the LMS support signs and says nothing on the attestation report or its certificates. Source: https://www.amd.com/en/developer/sev.html (undated; checked 2026-12-31). AMD's specifications were not opened.
- **Intel TDX / SGX:** nothing public on a post-quantum attestation signature. An Intel newsroom opinion piece (2026-10-09): "Intel continues to invest in Intel TDX enhancements, including trusted I/O with Intel TDX Connect, post-quantum cryptography and enhanced attestation, to help customers protect increasingly sensitive workloads." No algorithm, no date. The same piece says the Xeon platform code-named Diamond Rapids "will be the last to include Intel SGX". Source: https://intel.com/content/www/us/en/newsroom/opinion/confidential-computing-growing-momentum-sharpened-focus.html (2026-10-09; checked 2026-12-31).
- **AWS Nitro Enclaves:** classical. The attestation document is a COSE_Sign1 object with protected header algorithm -35, which AWS labels ECDSA 384 ("{1: -35}, /* This is equivalent with {algorithm: ECDS 384} */", AWS's spelling). No post-quantum text on the page. Source: https://docs.aws.amazon.com/enclaves/latest/user/verify-root.html (undated; checked 2026-12-31).
- **Arm CCA:** not checked in this version (the Arm specification was not read).
