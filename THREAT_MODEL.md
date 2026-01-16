# Threat Model & Rationale

This document specifies the security goals, threat assumptions, and design trade-offs for the identity protocol.

## 1. Security Goals

This specification defines a provider-independent identity and authentication protocol intended for use by non-expert human users, including children and seniors. The threat model explicitly prioritizes:

- **Recoverability of identity**: Users should not lose identity permanently due to device loss or forgotten passwords
- **Prevention of provider impersonation**: Providers cannot silently authenticate as users
- **Elimination of account squatting and identifier takeover**: Identity_id is derived cryptographically; cannot be claimed or guessed
- **Minimized blast radius of credential compromise**: Compromise is contained; recovery is possible
- **Explicit, auditable recovery actions**: All IRA-initiated actions are logged and visible

The system does not attempt to eliminate all social or legal risks. Instead, it constrains cryptographic authority to prevent silent or unilateral impersonation.

## 2. Authority Model

**Identity Root Authority (IRA)**:

An IRA is an entity capable of delegating control over an identity.

Properties:
- Recoverable via social or institutional processes
- Never used for routine authentication
- May be implemented by a provider account (Profile 1)
- May be user-managed or shared among multiple authorities (Profile 2)
- May be split cryptographically (Profile 3)

**User Control Key (UCK)**:

A UCK is a cryptographic keypair used for all user authorization proofs.

Properties:
- Device-held
- Rotatable and disposable
- Time-limited via delegation
- Loss or compromise is survivable

**Non-Impersonation Invariant (Sacred Rule)**:

An IRA MUST NOT directly sign user authorization proofs.

This invariant is critical. Any system violating this rule reintroduces OAuth-style provider impersonation and is considered non-compliant.

**Why**: This separation ensures:
1. **Cryptographic isolation**: An IRA can authorize a user to act (issue delegations), but cannot perform the act itself (sign proofs). Impersonation requires the UCK_private, which is user-held and not accessible to the IRA.
2. **Auditability**: All user actions leave cryptographic signatures that the IRA cannot produce. This enables post-hoc auditing and forensics.
3. **Recovery transparency**: Every IRA-initiated recovery action (key rotation, delegation issuance) is visible as a distinct event. Users and networks can detect and challenge unauthorized recovery.

**Consequence of Violation**: If an IRA is allowed to sign authorization proofs, the system degrades to OAuth-style provider impersonation where providers can silently authenticate as users, recovery and authentication become indistinguishable, and auditing becomes impossible.

## 3. Threats Addressed

### 3.1 Identifier Squatting and Takeover

**Threat**: An attacker attempts to pre-register, guess, or reuse an identity identifier to impersonate a user.

**Mitigation**:
- identity_id is deterministically derived from the IRA public key
- identity_id cannot be chosen or claimed
- Binding an identity_id requires a valid delegation certificate

**Residual Risk**: None within realistic cryptographic assumptions.

### 3.2 Provider Impersonation

**Threat**: A provider authenticates to a network as a user without the user's consent.

**Mitigation**:
- Providers acting as IRAs may only issue delegation certificates
- Providers cannot generate valid authorization proofs
- Networks require proofs signed by a delegated UCK

**Residual Risk**: In Profile 1 (Provider-Managed IRA), the provider holds IRA_private and can trigger key rotation events (revoke UCK_A, issue delegation to new UCK_B). This is not cryptographic impersonation—the provider cannot forge proofs with existing keys—but it is a "recovery-path impersonation" that results in the user losing access to their UCK. The security gain is **auditability and detection**: the key rotation is logged as an explicit event that **provided the network or client surfaces it to the user**. If the user's client displays "Your keys were rotated on [date] by [provider]", the user can observe and challenge it. If this event is hidden or never surfaced to the user, the security advantage is negated. In Profile 1, the provider is effectively the identity sovereign; the network-level guarantee is that recovery actions are explicit events in the audit log, not silent or irreversible.

Users who require protection against provider-initiated account resets MUST use Profile 2 (Multi-IRA) or Profile 3 (Self-Managed IRA).

### 3.3 Credential Compromise (User Devices)

**Threat**: An attacker compromises a user device and extracts the UCK.

**Mitigation**:
- Delegations are time-limited
- IRAs can revoke and rotate compromised UCKs
- Compromise does not permanently destroy identity

**Residual Risk**: Short-term impersonation until revocation or expiry. The attacker can use the UCK until the delegation expires (typically 6-12 months). However, loss of the UCK does not result in permanent identity loss.

**Scenario**: Weak passphrase + phishing → attacker extracts UCK_private → temporary impersonation → IRA rotates UCK after learning of compromise → old proofs rejected everywhere.

### 3.4 Credential Compromise (Provider Accounts)

**Threat**: An attacker compromises a provider account acting as an IRA.

**Mitigation**:
- Recovery actions are observable and auditable
- Safety delays are enforced for UCK rotation
- Multiple IRAs may be configured to prevent unilateral takeover

**Residual Risk**: Temporary denial of service or forced rotation, depending on provider controls. In Profile 1, this is fully possible. In Profile 2, quorum requirement prevents single-provider takeover.

### 3.5 Malicious or Negligent Providers

**Threat**: A provider abuses recovery authority or acts maliciously.

**Mitigation**:
- Provider power is constrained to delegation only
- Networks may accept multiple IRAs (Profile 2)
- Users may migrate or add alternative IRAs

**Critical Note**: Profile 1 users (where Provider is the sole IRA) are vulnerable to provider-initiated account lockout. A malicious provider holding IRA_private can refuse to issue new delegations, rendering the user unable to access alternative providers. This is a fundamental tradeoff of Profile 1.

**Mitigation for Profile 1 users**:
- Migrate to Profile 2 (enable multi-IRA)
- Use a provider with strong reputation and legal/governance commitments
- Accept the risk as the cost of convenience and automatic recovery

Residual Risk: Unmitigated in Profile 1. Mitigated in Profile 2 + (Profile 3 for power users). Social or legal coercion remains outside protocol scope.

### 3.6 Replay and Forgery Attacks

**Threat**: An attacker replays old authorization proofs or forges delegations.

**Mitigation**:
- Authorization proofs include nonces and are bound to sessions
- Delegation certificates are signed and time-scoped
- Networks reject expired or revoked delegations
- Epoch monotonicity prevents rollback

**Residual Risk**: None beyond standard cryptographic assumptions.

### 3.7 Sybil Attacks

**Threat**: An attacker creates many identities to manipulate networks.

**Mitigation**:
- Out of scope at the protocol layer
- Left to provider, network, or policy-level controls

**Rationale**: Sybil resistance requires social or economic costs not enforceable by identity protocols alone. This system provides identity continuity, not reputation or trust. Networks must enforce anti-Sybil policy through provider whitelisting, rate-limiting, multi-provider requirements, or other social/economic mechanisms.

### 3.8 Epoch Fork (Profile 2 Multi-IRA)

**Threat**: Two IRAs disagree and issue conflicting epoch increments at the same epoch number, locking the user out.

**Mitigation**:
- Destructive actions (recovery, revocation) require M-of-N quorum in Profile 2
- Single IRA cannot unilaterally revoke other IRAs
- Non-destructive actions (provisioning) require any 1-of-N

**Residual Risk**: If quorum requirement is not enforced, a single malicious IRA can partition the user. With quorum, this is prevented.

## 4. Explicit Non-Goals

The protocol does not attempt to prevent:

- **Social engineering during provider recovery**: If an attacker can convince a provider they are the user, recovery proceeds
- **Legal or governmental account seizure**: Lawful orders to providers are outside protocol scope
- **Human error in trusting recovery authorities**: Users choosing untrustworthy IRAs suffer consequences
- **Coercion by guardians or institutions**: An institution with legitimate IRA authority can coerce users
- **Sybil brigading or sockpuppet farms**: Multiple legitimate identities used for coordinated abuse
- **Reputation attacks**: Identity theft does not grant reputation; attackers still appear as new accounts
- **Malicious network operator behavior**: Networks are sovereign; cryptography cannot constrain them
- **Provider Correlation**: Providers can correlate users across networks where identity_id is reused
- **Network Correlation**: Networks can correlate users across providers issuing attestations for the same identity_id

These risks are acknowledged and made explicit rather than hidden behind opaque systems.

## 5. Privacy Properties

### Deterministic Identity and Cross-Network Correlation

The deterministic derivation of `identity_id` from `IRA_public` enables cross-network recognition: a user's identity is the same across all networks and providers. This is intentional and required for portability.

However, this also means **privacy-sensitive communities should not rely on identity_id alone for unlinkability**. If a user wishes to maintain separate personas across different networks or communities, they MUST create separate IRAs (separate recovery authorities). A single IRA linked to multiple providers will be correlated globally.

**Privacy Properties** (What This System Does NOT Hide):
- **Provider Correlation**: Providers can correlate a user across all networks where the same identity_id is used
- **Network Correlation**: Networks can correlate a user across all providers that issue attestations for the same identity_id
- **Traffic Analysis**: Third parties observing network traffic can correlate session patterns by identity_id

Users requiring unlinkability across networks or privacy isolation MUST use separate IRAs (separate recovery authorities) for different personas.

## 6. Network Sovereignty

Networks are fully sovereign and can:

- Blacklist IRA public keys
- Ignore epoch increments from specific IRAs
- Soft-lock identities (reject all proofs without delisting)
- Require specific providers for attestations
- Enforce local policies without provider approval

This is **correct and intentional**. There is no cryptographic protection against malicious or policy-shifting networks. Users who trust networks implicitly are accepting that trade-off.

**Implication**: Users must choose networks carefully. Identity is portable across networks, but networks are not obligated to accept it. This is analogous to choosing which countries recognize your passport.

## 7. Compromise Scenarios and Recovery

| Scenario | Result | Recovery |
|----------|--------|----------|
| UCK leaked (passphrase weak/phished) | Temporary impersonation until expiry | IRA rotates UCK; epoch increments; old proofs rejected |
| IRA credentials compromised (provider breach) | Forced recovery possible; access denied | Multi-IRA prevents single-provider lockout |
| Provider acts maliciously | Can refuse recovery; can delay indefinitely | Migrate to Multi-IRA; networks can unlink provider |
| Network operator acts maliciously | Can blacklist IRAs; can ignore epochs | Cryptographic protection unavailable; user must change networks |
| Passphrase compromised | Full access to UCK_private until session expires | Session key revocation limits damage; long-lived UCK protected by encryption |

## 8. Security Trade-Off Summary

| Threat | Outcome |
|--------|---------|
| Identity squatting | Prevented |
| Provider impersonation (without recovery) | Prevented |
| Provider impersonation (via recovery) | Visible, auditable, rate-limited |
| Device key loss | Recoverable |
| Provider breach | Contained; multi-IRA mitigates |
| Silent account reset | Prevented; all recovery is logged |
| Human recovery | Supported across profiles |
| Malicious network operator | Out of scope; cryptographically unprotectable |
| Sybil attacks | Out of scope; policy-layer mitigation required |

## 9. Design Rationale

### Why Deterministic identity_id?

Deterministic derivation ensures:
- Same identity across all networks (portability)
- No provider can claim or allocate identity_id (prevents squatting)
- Users can verify their own identity_id locally
- No centralized registry required

Alternative: Provider-issued random identity_id would allow provider to allocate and fragment identity across networks.

### Why CBOR + Canonical Encoding?

CBOR was chosen over JSON because:
- JSON canonicalization (RFC 8785) is complex and brittle
- CBOR canonical encoding is simple, well-defined, widely implemented
- Designed for signed objects; reduces implementation bugs
- Binary format is more efficient; suitable for QR codes and other transport media

### Why Epoch-Based Consistency Over Global Revocation?

Epoch-based consistency enables:
- No central revocation authority (federated)
- Eventual consistency converges naturally
- Networks operate independently
- Revocation is bounded by TTLs, not coordination overhead

Alternative: Global revocation signaling would require central coordinator and re-centralize authority.

### Why Allow Multiple Profiles?

Profiles address the spectrum of users:
- **Profile 1**: Non-technical users, children, seniors; recovery is more important than sovereignty
- **Profile 2**: Adults who want backup without sole provider control
- **Profile 3**: Technical users with sovereign requirements

No single profile suits everyone. Choice enables both usability and sovereignty.

### Why Quorum for Destructive Actions in Profile 2?

Quorum prevents fork scenarios where single IRAs can lock out all others. Single-authority decisions at the same epoch create ambiguity that networks cannot resolve.

Alternative: Single-authority destructive actions would allow one IRA to partition the user.

## 10. Summary

This threat model assumes adversaries ranging from remote attackers to malicious providers to malicious networks. By separating recoverable authority (IRA) from cryptographic control (UCK), the system prevents irreversible loss of identity while maintaining strong non-impersonation guarantees. All recovery actions are explicit, bounded, and auditable.

The system does not protect against malicious networks, institutional coercion, or coordinated social attacks. These are governance and policy questions, not cryptographic ones.

**Core Principle**: This system is designed to prevent cryptographic impersonation while maximizing recoverability for real humans. It is infrastructure for decentralized systems, not a product. Adoption requires networks and providers to enforce policy and governance; cryptography alone is insufficient.
