# FIP (Federated Identity Protocol) Specification

This repository contains a complete specification for a federated identity and authentication protocol suitable for any decentralized communication or collaboration system.

## Overview

FIP (Federated Identity Protocol) provides:

- **Decentralized identity**: No single central authority controls user identity
- **Provider independence**: Users can use multiple authentication providers; identity is portable
- **Cross-system portability**: Same identity works across all networks and systems
- **Recoverable identity**: Users maintain access through recoverable authorities, not just device-held keys
- **Auditable recovery**: All recovery actions are logged, visible, and explicit
- **Network sovereignty**: Each network controls which providers and policies it trusts
- **Non-impersonation guarantee**: Providers cannot silently authenticate as users or override user consent
- **Profile flexibility**: Three profiles support different use cases (convenience, balance, sovereignty)

## Design Philosophy

- **Infrastructure, not product**: This is an open protocol. Any system (chat, forums, collaboration, gaming, etc.) can implement it. No platform dependency.
- **User agency**: Users choose their recovery authorities and providers. No mandatory central authority.
- **Explicit authority boundaries**: What each party (user, provider, network) can and cannot do is clearly defined.
- **Real human constraints**: Designed for non-technical users, children, seniors, institutions—not just cryptographers.
- **Operational clarity**: All policies and trade-offs are explicit. No hidden assumptions or magic.

## Documents

### 1. [PROTOCOL_SPEC.md](PROTOCOL_SPEC.md) — Normative Protocol Definition

The core specification. Contains:
- Cryptographic primitives and algorithms
- Identity model (IRA, UCK, identity_id)
- Delegation certificate and authorization proof formats
- Epoch-based state management
- Network verification process (canonical ordering)
- CBOR encoding and canonical form requirements
- Sacred rules (non-negotiable security invariants)

**Audience**: Protocol implementers, cryptographers, network architects

**Status**: Normative (MUST/SHOULD/MAY language per RFC 2119)

---

### 2. [OPERATIONAL_PROFILES.md](OPERATIONAL_PROFILES.md) — How the Protocol Is Used

Three operational profiles instantiating the core protocol:

- **Profile 1: Provider-Managed IRA** (Default, human-safe)
  - Provider holds recovery authority
  - User holds day-to-day key
  - Automatic recovery via provider
  - Suitable for children, seniors, non-technical users

- **Profile 2: Multi-Authority IRA** (Recommended for adults)
  - User holds primary authority; provider is backup
  - Quorum required for destructive actions
  - No single point of failure
  - Prevents provider lock-in

- **Profile 3: Self-Managed IRA** (Advanced, high sovereignty)
  - User holds all authority; no provider involvement
  - Cryptographic self-custody
  - Permanent loss if keys are lost
  - For technical users only

Also covers:
- Device provisioning vs account recovery
- UCK storage and concurrency
- Session keys for long-lived sessions
- Institutional identity constraints

**Audience**: Network operators, identity providers, end users

**Status**: Operational guidance (normative for chosen profile; policy-neutral across profiles)

---

### 3. [POLICY_GUIDE.md](POLICY_GUIDE.md) — Network & Provider Policies

Operational guidance for networks and providers:

- Trust horizons and validation policies
- IRA blacklisting
- Provider unlinking procedures
- Attestation TTL policies
- Identity lifecycle states
- Rate limiting and DoS prevention
- Epoch management
- Privacy considerations
- Compliance and auditing

**Audience**: Network operators, identity provider teams, compliance officers

**Status**: Recommended practices (non-normative; networks have full sovereignty)

---

### 4. [THREAT_MODEL.md](THREAT_MODEL.md) — Security Analysis & Design Rationale

Comprehensive threat model and design justification:

- Security goals
- Authority model and sacred rules
- Threats addressed with mitigations
- Explicit non-goals and out-of-scope threats
- Privacy properties
- Network sovereignty
- Compromise scenarios and recovery paths
- Design rationale for key decisions

**Audience**: Security reviewers, researchers, auditors

**Status**: Informative (explains "why" behind design choices)

---

## Quick Start

### For Protocol Implementers

1. Read [PROTOCOL_SPEC.md](PROTOCOL_SPEC.md) (normative reference)
2. Review [THREAT_MODEL.md](THREAT_MODEL.md) for security properties
3. Implement according to normative rules

### For System Operators (Networks, Forums, Platforms)

1. Choose an operational profile from [OPERATIONAL_PROFILES.md](OPERATIONAL_PROFILES.md)
2. Define local policies using [POLICY_GUIDE.md](POLICY_GUIDE.md)
3. Implement network verification process from [PROTOCOL_SPEC.md](PROTOCOL_SPEC.md)
4. Set up audit logging per compliance requirements

### For Identity Providers

1. Understand the authority model in [PROTOCOL_SPEC.md](PROTOCOL_SPEC.md) (Section 2)
2. Choose Profile 1 or 2 in [OPERATIONAL_PROFILES.md](OPERATIONAL_PROFILES.md)
3. Implement delegation certificate issuance and recovery flows
4. Expose `.well-known/verify` endpoint per [POLICY_GUIDE.md](POLICY_GUIDE.md)

### For Security Auditors

1. Review [THREAT_MODEL.md](THREAT_MODEL.md)
2. Check [PROTOCOL_SPEC.md](PROTOCOL_SPEC.md) Section 8 (Sacred Rules)
3. Evaluate system-specific policies against guidance in [POLICY_GUIDE.md](POLICY_GUIDE.md)

---

## Key Design Principles

### Sacred Rule (Non-Negotiable)

**An IRA MUST NOT sign authorization proofs directly.**

This is the linchpin of the security model. Violating this allows providers to silently impersonate users, making recovery and authentication indistinguishable and auditing impossible.

### Deterministic Identity

`identity_id` is derived deterministically from `IRA_public`:
- Same identity across all networks
- Provider-equal (no provider has creation privilege)
- Cannot be claimed or squatted
- Portable without infrastructure

### Eventual Consistency

Revocation is eventually consistent, not immediately global. Networks converge naturally through user re-authentication and epoch comparison. This avoids the need for a central revocation authority.

### Multiple Profiles

Three profiles serve different user needs:
- **Convenience** (Profile 1): Automatic recovery, minimal user responsibility
- **Balance** (Profile 2): Multi-IRA prevents provider lock-in
- **Sovereignty** (Profile 3): User has absolute authority and responsibility

Users choose based on their threat model and capabilities.

### Network Sovereignty

Networks are fully sovereign:
- Control which providers they trust
- Enforce local policies
- Blacklist malicious IRAs
- Define recovery procedures

Cryptography ensures non-impersonation. Policy ensures governance.

---

## Comparison to OAuth

| Aspect | OAuth | FIP |
|--------|-------|-----|
| Provider can impersonate user | Yes (silent) | No (prevented by Sacred Rule) |
| Account recovery is visible | No (opaque) | Yes (explicit, logged) |
| Identity portable across systems | No | Yes (same identity_id everywhere) |
| User can lose identity permanently | Rare but possible | Recoverable by design (3 profiles) |
| Central authority required | Yes (provider) | No (federated) |
| Identity = provider account | Yes (coupled) | No (provider-independent) |
| Audit trail | Provider-local only | All networks have access |
| Key continuity across devices | No (must re-auth) | Yes (delegations work locally) |
| Multi-provider support | Limited | First-class citizen |

---

## Protocol Status

**Status**: Ready for Implementation & Deployment

This specification is complete, internally consistent, and ready for implementation in production systems. All normative rules are clearly defined. All trade-offs are explicit.

**Key Properties**:
- ✅ Cryptographically sound (Ed25519, HKDF, CBOR canonical)
- ✅ Implementer-proof (no ambiguities; verification checklist included)
- ✅ Threat model complete (7 threat classes, mitigations, residual risks)
- ✅ Operational guidance included (policies, rates, audit trails)
- ✅ Multiple profiles (convenience, balance, sovereignty)
- ✅ Security properties proven through adversary analysis

**Supported Use Cases**:
- Federated chat (IRC successor, Matrix alternative)
- Forums and community platforms
- Multiplayer games
- Decentralized social networks
- Developer platforms with multi-provider auth
- Enterprise identity for internal tools
- Educational institutions
- Any system requiring decentralized identity

**Known Limitations** (Accepted Trade-Offs):
- Eventual consistency instead of immediate global revocation (required for federation)
- No protection against malicious networks (networks are sovereign; policy-layer concern)
- Sybil resistance deferred to policy layer (inherent to any identity system)
- Privacy-by-default not provided (users can use separate IRAs for isolation)

---

## Implementation Guidance

### Cryptographic Libraries

**Required**:
- Ed25519 (RFC 8032): `libsodium`, `NaCl`, `cryptography` (Python)
- HKDF-SHA256 (RFC 5869): `cryptography`, `boringssl`, `openssl`
- CBOR encoding (RFC 8949): `cbor2` (Python), `cbor-x` (JS), `serde_cbor` (Rust)
- AEAD: `AES-256-GCM` or `ChaCha20-Poly1305` via `libsodium`

### Testing

Networks SHOULD test:
- Delegation certificate verification with malformed/invalid signatures
- Nonce replay prevention (reject duplicate nonces)
- Epoch monotonicity (reject rollback attempts)
- CBOR canonical encoding (reject non-canonical forms)
- Trust horizon validation (reject delegations beyond horizon)

---

## Contributing & Questions

This specification is **complete as-is**. It is published for implementation and use.

For questions about FIP:
- Protocol correctness: See [PROTOCOL_SPEC.md](PROTOCOL_SPEC.md) and [THREAT_MODEL.md](THREAT_MODEL.md)
- Operational guidance: See [POLICY_GUIDE.md](POLICY_GUIDE.md)
- Implementation: Start with [PROTOCOL_SPEC.md](PROTOCOL_SPEC.md) normative sections

---

## License

These specifications are provided as open documentation for public use. No license restrictions apply; free to implement, modify, and deploy.

---

## Document Index

| Document | Purpose | Audience | Status |
|----------|---------|----------|--------|
| [PROTOCOL_SPEC.md](PROTOCOL_SPEC.md) | Core cryptographic protocol | Implementers, cryptographers | Normative |
| [OPERATIONAL_PROFILES.md](OPERATIONAL_PROFILES.md) | How to use the protocol in practice | Operators, providers, users | Guidance |
| [POLICY_GUIDE.md](POLICY_GUIDE.md) | Network and provider policies | Operators, providers | Recommended |
| [THREAT_MODEL.md](THREAT_MODEL.md) | Security analysis and design rationale | Auditors, researchers | Informative |

---

**Version**: 1.0  
**Date**: January 2026  
**Status**: Specification Ready
