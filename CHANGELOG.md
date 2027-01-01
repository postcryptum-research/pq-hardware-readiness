# Changelog

## v0.2 (2026-12-31)

All 31 rows of v0.1 re-checked on 2026-12-31. Each row's sources now end with a "Re-checked 2026-12-31" line: the result, the searches run, and the pages that could not be read. 44 rows.

Scope widened: research prototypes of post-quantum signers on hardware, and server TEEs (recorded by the signature of their attestation), are now rows.

New rows (13):

- SEALSQ Quantum Shield QS7001 (VaultIC409 noted): hardware support for ML-DSA and ML-KEM per the vendor; evaluation and development kits; volume production not stated.
- NXP NSN4XX2M0 Series secure element: hardware accelerators for post-quantum operations stated in the vendor's security target; no algorithm named.
- Tropic Square TROPIC01: nothing post-quantum; a future chip announced, no date.
- Tangem Wallet (card): announced, no date; the post-quantum signature is computed in the phone app, not in the card.
- Freedom Factory PQ1: announced, pre-sale, vendor date Spring 2027; not shipped.
- Krux: nothing public from the project; a contributor's measurements on the K210 recorded as secondary.
- AWS CloudHSM: ML-DSA from Client SDK 5.18.0 (2026-08-18).
- In the new file `devices/prototypes-and-server-tees.md`: eth-hw-signer, tz-eth-signer and Zirah (research prototypes); AMD SEV-SNP, Intel TDX and SGX, AWS Nitro Enclaves (attestation signature: classical in all three, nothing public on post-quantum).

A Trezor developer's estimate for an unnamed next model is a dated secondary note under the Trezor rows, not a row.

Cells changed by something dated after the first check (2026-12-14):

- Foundation Passport Prime: vendor research apps and measurements for hash-based transaction signing (2026-12-16, 2026-12-18); not a release. Replaces a secondary source. The benchmark's repository (`Foundation-Devices/shrincs-signer`) is now the source for the 4.65 s figure; the vendor calls it "not a production rollback-resistant signer".
- Espressif ESP32: `esp-pqc` builds ML-DSA-44/65/87 and ML-KEM-512/768/1024 by default (2026-12-21); still evaluation only, no release.
- AWS KMS: ML-DSA data key pairs (2026-12-22); these are used outside AWS KMS.
- Raspberry Pi RP2040: new datasheet build (2026-12-17); still no post-quantum text.

Corrections of v0.1 (the source existed before 2026-12-14 and was not read):

- Android: the KeyMint interface text in AOSP says StrongBox implementations do not support ML-DSA (v0.1: "not stated").
- Windows: code signing announced for 2027 (KB 5125813, 2026-08-20); Secure Boot guidance names the composite MLDSA87-ECDSA-P384-SHA512, announced for 2027, off by default (v0.1: "no algorithm named", "no date").
- Ledger: a hardened SDK version announced for 2027, on the page v0.1 already cited.
- Entrust nShield: Security World v14.3.2 (2026-12-11) adds composite signatures and KEMs; SLH-DSA parameter-set count added.
- Thales Luna: firmware 7.9.2 named "the next candidate for FIPS 140 certification"; not certified.
- Utimaco: NIST certificate #5223 named (no post-quantum algorithm in its list).
- Infineon SLB 9672 / 9673: certificate #4468 added to the two already listed; all Historical.
- NXP SE050 / SE051: data sheet revisions and URL updated; no post-quantum text.
- Trezor Safe 7: a contributor's reply on SSH keys recorded as a dated note; no level changed.

Sources added with no cell change: Microchip, Yubico, Nitrokey, TCG, Infineon TPM, Titan, Android, Windows, Trezor, Ledger, Coldcard, Jade, Keystone, Espressif, STM32, Raspberry Pi, Entrust, Thales, Utimaco. No maturity level of a v0.1 row moved up or down except as listed above.

## v0.1 (2026-12-15)

- First version: 31 rows.
  - Secure elements, TPMs and security keys: 9 rows.
  - Phone and laptop key stores, hardware wallets: 12 rows.
  - Microcontrollers, HSMs and cloud key services: 10 rows.
- All rows checked 2026-12-14.
