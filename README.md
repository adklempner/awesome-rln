# Awesome RLN [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources for Rate Limiting Nullifier (RLN) - a zero-knowledge protocol enabling spam prevention in anonymous environments.

RLN allows decentralized systems to enforce rate limits without revealing user identities, using zero-knowledge proofs and cryptographic slashing mechanisms.

## Contents

- [Implementations](#implementations)
  - [Core Libraries](#core-libraries)
  - [Circuit Implementations](#circuit-implementations)
  - [Smart Contracts](#smart-contracts)
  - [Applications](#applications)
- [Specifications](#specifications)
  - [Core Protocol](#core-protocol)
  - [Integrations](#integrations)
  - [Extensions](#extensions)
- [Research](#research)
- [Articles & Tutorials](#articles--tutorials)
- [Community Discussions](#community-discussions)

---

## Implementations

### Core Libraries

- [zerokit](https://github.com/vacp2p/zerokit) - Rust library for RLN with FFI bindings and WebAssembly support. Powers nwaku and js-rln. Dual-licensed Apache-2.0/MIT.
- [circom-rln](https://github.com/Rate-Limiting-Nullifier/circom-rln) - Reference RLN circuits in Circom. Audited by Veridise and yAcademy. Production-ready.
- [logos-messaging-rlnv2-contract](https://github.com/logos-messaging/logos-messaging-rlnv2-contract) - Solidity contracts for RLNv2 with LazyIMT, linear price calculator, and proxy upgradability. Built with Foundry.

### Circuit Implementations

- [rln-fast](https://github.com/logos-storage/rln-fast/tree/main) - Nim implementation achieving ~3x proof generation speedup through witness precalculation and partial proof generation.
- [noir-rln](https://github.com/Rate-Limiting-Nullifier/noir-rln) - RLN circuits implemented in Noir. Unaudited, experimental.
- [circom-rln-erc5564](https://github.com/rymnc/circom-rln-erc5564) - Modified RLN circuits integrating ERC-5564 stealth address scheme. Unaudited.

### Applications

- [logos-messaging-nim](https://github.com/logos-messaging/logos-messaging-nim) - Nim implementation of Logos Messaging protocols (formerly nwaku) with RLN integration.
- [rln-prover](https://github.com/status-im/status-network-monorepo/tree/develop/rln-prover) - Rust gRPC service for RLN proof generation in Status L2

---

## Specifications

### Core Protocol

- [32/RLN-V1](https://rfc.vac.dev/vac/32/rln-v1) - Foundational RLN specification defining identity commitments, Groth-16 circuits, and Shamir-based slashing.
- [RLN-V2](https://rfc.vac.dev/vac/raw/rln-v2) - Enhanced protocol with configurable per-user rate limits via RLN-Same and RLN-Diff subprotocols.
- [RLN in Details](https://rate-limiting-nullifier.github.io/rln-docs/rln_in_details.html) - Technical deep-dive covering registration, signaling, slashing, and the range check trick.

### Integrations

- [17/WAKU2-RLN-RELAY](https://rfc.vac.dev/waku/standards/core/17/rln-relay) - RLN integration with Waku relay for spam prevention via staking and cryptographic detection.
- [Mix Protocol Spam Protection](https://rfc.vac.dev/vac/raw/mix#63-spam-protection) - Describes RLN usage at the application layer within mixnet architectures.

### Extensions

- [RLN-INTEREP-SPEC](https://rfc.vac.dev/vac/raw/rln-interep-spec) - Sybil-resistant membership using Web2 reputation (InterRep) instead of financial stake.
- [RLN-STEALTH-COMMITMENTS](https://rfc.vac.dev/vac/raw/rln-stealth-commitments) - Third-party registration via ERC-5564 stealth addresses for reduced onboarding friction.
- [MULTI-MESSAGE-ID-BURN-RLN](https://rfc.vac.dev/vac/raw/multi-message_id-burn-rln) - Consume multiple rate-limit credits in a single proof for large messages or transactions.

---

## Research

- [RLN on KZG Polynomial Commitment Scheme](https://zkresear.ch/t/rln-on-kzg-polynomial-commitment-scheme-cross-posted/114) - Achieves ~1000x improvement in proof generation using KZG openings instead of zkSNARKs.
- [Circom-RLN Security Audit](https://thogiti.github.io/2023/06/14/Rate-Limiting-Nullifier-RLN-Protocol-Circom-Circuits-Security-Audit.html) - 13-day audit identifying critical identity secret vulnerability and remediation strategies.

---

## Articles & Tutorials

### Introductory

- [What is RLN?](https://vac.dev/rln) - High-level overview of RLN concepts, components, and real-world applications in Status, Waku, and Railgun.
- [RLN: Anonymous DoS Prevention](https://vac.dev/rlog/rln-anonymous-dos-prevention) - Explains how RLN prevents spam in Waku while preserving anonymity through cryptographic rate limiting.

### Advanced

- [RLN-v3: Variable Epoch Sizes](https://vac.dev/rlog/rln-v3) - User-configurable epochs enabling cost optimization (90ms proof generation, 1.7ms verification).
- [RLN Light Verifiers](https://vac.dev/rlog/rln-light-verifiers) - Tiered commitment trees enabling mobile verification with minimal RPC calls.

---

## Community Discussions

### Protocol Design

- [Signatures Instead of Private Keys](https://forum.vac.dev/t/modify-rln-circuit-signature-as-inputs-instead-of-private-key/539) - Proposal for Metamask-compatible identity using signatures rather than raw secret keys.
- [Pre-Computed Proofs for Mixnets](https://forum.vac.dev/t/rln-with-pre-computed-proofs/606) - Token-based offline proof generation with analysis of replay attack vulnerabilities.

### Applications

- [RLN-Based Micropayments](https://forum.vac.dev/t/rln-based-micropayment-scheme/536) - Exploration of probabilistic payments using RLN proofs (concluded infeasible due to self-slashing).
- [RLN Rollout in Status](https://forum.vac.dev/t/rln-roll-out-in-status/344) - Integration strategy discussion covering RLN-as-a-Service vs end-user memberships.

---

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
