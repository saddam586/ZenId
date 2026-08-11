# ZenID

### Confidential Identity & Sovereign Credentials on Horizen

ZenID is a privacy-first identity and verifiable-credential infrastructure built on the **Horizen Base Appchain**.

It enables users to claim a publicly verifiable, non-transferable **Soulbound Verified Name**, privately verify Web2 social credentials, and selectively disclose specific attributes using **Zero-Knowledge Proofs (ZKPs)** — without exposing the underlying personal data.

> **Verify once. Prove only what you need. Reveal nothing else.**

---

## ✨ Overview

Traditional Web3 identity systems often require users to connect public wallet addresses with social accounts and personal information. This creates unnecessary identity exposure and makes privacy difficult to maintain.

ZenID separates **verification from identity exposure**.

The protocol is built around three layers:

* **Public Layer** — a unique, non-transferable Soulbound Verified Name proves that a user has been verified.
* **Private Layer** — social accounts, attestations, and sensitive credentials remain off-chain and private.
* **Proving Layer** — Zero-Knowledge Proofs allow users to prove specific claims without revealing the underlying data.

---

## 🚀 Key Features

### Soulbound Verified Names

Users can claim a unique `.zen` identity that is permanently bound to them and cannot be transferred or resold.

### Private Social Verification

ZenID supports private verification of social accounts such as:

* Twitter / X
* Discord
* Telegram

Social credentials are processed off-chain and are not publicly linked to the user's wallet.

### TEE-Based Attestation

Web2 OAuth credentials are processed inside a **Trusted Execution Environment (TEE)**.

Sensitive social identifiers are never stored or exposed publicly.

### Zero-Knowledge Selective Disclosure

Users can prove individual attributes without revealing their complete identity or credential set.

Examples include:

* `Age ≥ 18`
* Verified DAO membership
* Residency in a specific region
* Social verification

### Private Credentials & Reputation

ZenID can maintain private credential information such as:

* Badges
* DAO memberships
* Location proofs
* Platform reputation
* Social verification status

### Confidentiality by Default

The protocol minimizes the amount of personal information stored on-chain and uses Horizen's privacy-focused infrastructure.

---

## 🏗️ Architecture

ZenID follows an **off-chain trust, on-chain proof** architecture.

```text
┌─────────────────┐
│      User       │
│ Wallet + Social │
└────────┬────────┘
         │
         ▼
┌─────────────────────┐
│   TEE Attestation   │
│                     │
│ OAuth Verification  │
│ Private Processing  │
│ Commitment Creation│
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│  Soulbound Registry │
│   Horizen Appchain  │
│                     │
│ Handle ↔ Commitment │
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│   ZK Proof Layer     │
│                     │
│ Circom / Groth16    │
│ Selective Disclosure│
└────────┬────────────┘
         │
         ▼
┌─────────────────────┐
│     dApp / DAO      │
│                     │
│ Verify Proof Only   │
└─────────────────────┘
```

The core cryptographic architecture uses:

* Trusted Execution Environments
* Cryptographic commitments
* Soulbound registry smart contracts
* Circom circuits
* Groth16 / ZK-SNARK proofs

---

## 🔐 Privacy Model

ZenID is designed so that sensitive identity information does not need to become public blockchain data.

### Social Attestation

The user authenticates through a supported Web2 provider. The credential response is processed inside a TEE enclave.

A cryptographic commitment is generated:

```text
C = PoseidonHash(User Secret Key, Social ID)
```

The TEE signs the commitment without exposing the underlying social identifier.

### Soulbound Name Claim

The signed commitment is submitted to the ZenID Registry.

The registry associates the public Soulbound Name with the cryptographic commitment rather than storing the raw social identity.

### Selective Disclosure

When a dApp needs a particular attribute, the user generates a ZK-SNARK proof.

For example:

```text
Private input:
- Actual age
- User secret
- Attestation signature

Public input:
- Required age threshold
- Nullifier hash
```

The dApp verifies the proof without learning the user's actual age, birth date, or underlying identity.

---

## 🔄 How It Works

The typical ZenID flow consists of four steps:

### 1. Connect Wallet

Connect a Horizen-compatible wallet without providing personal information.

### 2. Verify Social Accounts

Verify supported social accounts through a private attestation process.

### 3. Claim Soulbound Name

Register a unique `.zen` Soulbound Verified Name backed by the user's verified attestations.

### 4. Selectively Disclose

Generate a Zero-Knowledge Proof for exactly the attribute requested by a dApp or DAO.

---

## 🪙 ZEN Token Utility

ZenID uses Horizen's native **ZEN** token as part of the protocol's economic layer.

ZEN is used for:

| Utility                 | Description                                                         |
| ----------------------- | ------------------------------------------------------------------- |
| **Name Fees**           | Register and renew Soulbound Names                                  |
| **Credential Issuance** | Pay attestors and issuers for credential verification               |
| **Credential Renewals** | Renew credentials and keep proofs current                           |
| **Premium Features**    | Advanced disclosure policies and higher-throughput proof generation |

The broader protocol design also includes potential premium handle auctions and reputation-related features.

---

## 🛡️ Security & Privacy Guarantees

ZenID's architecture is designed around several privacy guarantees:

### Sybil Resistance

Unique nullifiers help prevent the same social account from claiming multiple Soulbound identities.

### Default Confidentiality

Raw personal information is not included in public on-chain state.

### Minimal On-Chain Footprint

Only the information required for verification is exposed on-chain, keeping proof verification lightweight.

---

## 🖥️ Prototype

The current project includes an interactive click-through prototype demonstrating the intended user journey:

1. Landing page
2. Wallet connection
3. Private social verification
4. Soulbound handle minting
5. Identity dashboard
6. Selective disclosure
7. ZK proof generation

The prototype demonstrates the intended product flow and privacy model rather than representing a completed production deployment.

---

## 🛠️ Technology Stack

Based on the current architecture, ZenID uses or plans to use:

* **Blockchain:** Horizen Base Appchain
* **Smart Contracts:** Solidity / EVM-compatible contracts
* **Privacy:** Trusted Execution Environments (TEE)
* **Zero Knowledge:** ZK-SNARKs
* **Circuit Framework:** Circom
* **Proof System:** Groth16
* **Frontend:** HTML, CSS, JavaScript
* **Identity Model:** Soulbound Names
* **Attestation:** Web2 OAuth + TEE-based verification

---

## 🗺️ Roadmap

### Phase 1 — Architecture & Testnet

**Day 0–45**

* Deploy smart contracts on Horizen Testnet
* Audit TEE/ZK social-attestation mechanisms
* Publish technical documentation
* Launch beta testing

### Phase 2 — Mainnet & Early Traction

**Day 45–90**

* Production deployment on Horizen Base Appchain
* Finalize security audits
* Integrate with Horizen ecosystem tools
* Target: **250+ verified users**
* Target: **10K+ transactions**

### Phase 3 — Scaling & Ecosystem Adoption

**Day 90–150**

* Launch Selective Disclosure SDK
* Integrate with Horizen dApps
* Expand into DeFi and gaming use cases
* Target: **500+ verified users**
* Target: **20K+ transactions**
* Target: **$100K TVL**

---

## 👥 Team

The project architecture identifies three primary technical roles:

* **Lead Cryptographer / ZK Engineer** — Groth16/Circom circuit design and TEE-based confidential computing
* **Smart Contract Developer** — Solidity, EVM compatibility, and Horizen Base L3 integration
* **Full-Stack / Web3 UX Engineer** — privacy-focused Web3 onboarding and user experience

The current website contains placeholder team profiles and should be replaced with actual contributor information before publication.

---

## 📌 Project Status

ZenID is currently presented as a **protocol in active development**.

The existing interface includes a functional-looking product prototype and technical architecture overview, while production infrastructure, audits, and mainnet deployment are part of the planned roadmap.

> **Note:** Protocol details are subject to change before mainnet.

---

## 🤝 Contributing

Contributions are welcome as the project moves toward testnet and ecosystem integration.

Potential contribution areas include:

* Zero-Knowledge circuits
* Smart contracts
* TEE infrastructure
* Frontend development
* Wallet integration
* Security research
* Documentation
* Developer tooling

Before contributing, please review the project's development guidelines and issue tracker.

---

## 🔭 Vision

ZenID aims to make privacy-preserving identity a foundational primitive for Web3.

Instead of asking users to reveal everything about themselves, applications should be able to ask a simple question:

> **"Can you prove it?"**

ZenID provides the infrastructure to answer **yes — without revealing the underlying data.**

---

## 📄 Documentation

The project includes a technical whitepaper covering:

* Executive Summary
* Problem Statement
* ZenID Solution
* System Architecture
* Cryptographic Workflow
* Privacy & Security Guarantees
* Key Features
* ZEN Token Utility
* Roadmap
* Team & Expertise

The project documentation is intended to evolve alongside the protocol.

---

## ⚠️ Disclaimer

ZenID is a protocol currently under development. Features, economics, architecture, roadmap targets, and implementation details may change before production deployment.

This repository should not be interpreted as a guarantee of future functionality, token value, or mainnet availability.

---

## Built on Horizen

**ZenID — Confidential Identity & Sovereign Credentials**

*Verify privately. Prove selectively. Stay sovereign.*
