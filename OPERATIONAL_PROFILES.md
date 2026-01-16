# Operational Profiles for Identity Management

This document describes how the core protocol is instantiated in three operational profiles, each with different authority structures, recovery paths, and user responsibilities.

## Profile 1: Provider-Managed IRA (Default, Human-Safe)

**Use Case**: Children, seniors, non-technical users, general population

**Authority Structure**:
- Provider holds IRA_private securely
- User holds UCK_private on device (encrypted by passphrase/PIN/biometric)
- UCK signs all authorization proofs
- IRA issues delegations only (never signs proofs)

**Recovery Process**:
- User lost device / forgot passphrase → Provider password reset or guardian approval
- Provider issues new Delegation Certificate to new UCK
- Old UCK delegations expire or are revoked
- Identity preserved (identity_id unchanged)

**Examples**:
- Google Family Link (parent account = IRA, child has UCK)
- GitHub (user account = their own IRA)
- Apple ID (user account = IRA, devices have UCKs)

**Safety Delay**: Provider SHOULD implement safety delays (24–72 hours) for recovery to prevent immediate re-compromise

**⚠️ WARNING: Provider Is The Identity Sovereign**

In this profile, the provider is the effective identity sovereign. While the protocol prevents **silent** impersonation (all changes are logged and bound to recovery events), the provider can:

- Refuse recovery indefinitely
- Delay recovery for arbitrary periods
- Revoke all delegations and lock the user out
- Force key rotation without user consent

Users who require **guarantees against provider lockout or coercion** MUST use Profile 2 (Multi-IRA) or Profile 3 (Self-Managed IRA).

This is not a protocol flaw. It is the intended trade-off: convenience and automatic recovery for non-technical users, in exchange for provider sovereignty. For children, seniors, and institutional accounts, this trade-off is appropriate and preferable to complex key management.

---

## Profile 2: Multi-Authority IRA (Recommended for Adults)

**Use Case**: Adults who want provider backup without sole control; sovereignty-conscious users

**Authority Structure**:
- User holds primary IRA_private (self-managed, hardware token or encrypted locally)
- Provider holds secondary IRA_private (backup, optional)
- Optional: Network holds tertiary IRA_private (emergency escrow with long delay)

**Recovery Policy**:

- **Provisioning (Non-Destructive)**: Requires any 1-of-N authorities. Example: Adding a device with either hardware token OR Google account
- **Recovery/Revocation (Destructive)**: REQUIRES M-of-N quorum (minimum 2-of-3). Example: Revoking a compromised UCK requires approval from both hardware token AND Google account

**Critical Rule (Normative)**: A single IRA in a multi-IRA setup MUST NOT be allowed to revoke, reset, or partition the others. Any destructive action (key rotation, unlinking providers, revoking other IRAs) requires a quorum.

**Why**: If two IRAs disagree at the same epoch, a single-authority decision allows one IRA to lock out all others. A malicious or compromised IRA would simply send revocation_epoch=100, forcing the user to re-contest from the other IRA at the same epoch. Networks cannot deterministically choose a winner without violating the trust assumption. Quorum resolves this: both IRAs must consent to destruction.

**Recovery Process**:
1. User requests recovery
2. Any designated authority can issue new delegation (for provisioning)
3. Multiple authorities must approve destructive actions (revocation/reset)
4. Old UCK delegations revoked (per multi-IRA policy)
5. Identity preserved

**Lock-In Mitigation**: Multiple IRAs prevent single-provider lock-in while maintaining recovery safety

**Network Backup IRA (Explicit Opt-In Required)**:

If a network is delegated as a backup IRA:
- A network MUST NOT assume or require IRA authority unless explicitly delegated by the user during identity setup
- User MUST give informed, explicit consent; network MUST disclose what authority it holds, what actions it can perform, what delays apply, and how to revoke it
- User can revoke network IRA at any time
- Networks SHOULD present backup IRA delegation as a separate, optional step with clear wording: "Allow [Network] to help you recover your account in 30 days if you lose access"
- Networks SHOULD log all backup IRA activations and notify the user immediately

This prevents networks from quietly becoming identity sovereigns.

---

## Profile 3: Self-Managed IRA (Advanced, High Sovereignty)

**Use Case**: Technical users, high-sovereignty requirements, cryptographic self-custody

**Authority Structure**:
- User holds IRA_private entirely (no provider involvement)
- Optional: Split via Shamir's Secret Sharing (M-of-N relatives/friends)
- No provider recovery available

**Recovery Process**:
- User responsibility only
- Pre-committed recovery scheme (e.g., Shamir shares with trusted contacts)
- No provider or network can assist

**Risk**: Loss of IRA_private and all recovery shares = identity permanently unrecoverable

**UX Warning**: Clients MUST warn users at creation:
> "You are using advanced self-managed identity. If you lose your recovery materials, your identity cannot be recovered by any provider or network. Proceed only if you understand cryptographic key management."

**Subject Irreversibility and Data Loss (Critical)**:

In Profile 3, loss of IRA_private is **permanent and irreversible**. There is no recovery mechanism.

If a user loses their IRA_private:
- They can create a new IRA (new IRA_private, new identity_id)
- This generates a new Subject in all networks
- The old Subject is permanently abandoned
- All history, reputation, friends lists, and chat context are tied to the old Subject
- The user appears as a new person to all networks

**No Merge/Migrate Protocol**: There is no protocol mechanism to merge or migrate Subject history from old identity_id to new identity_id, because:
- Allowing a user to claim "I am actually Subject_A" without IRA_private_A breaks cryptographic enforcement
- Identity continuity depends on cryptographic proof of authority, not user assertion

**Out-of-Band Migration**: Networks MAY offer manual, administrative data migration (e.g., "import chat history," "preserve reputation"). This is an **out-of-protocol, local policy decision** that each network makes independently. The protocol provides no guarantees.

This is the intended trade-off of Profile 3: **absolute cryptographic sovereignty in exchange for absolute responsibility for key management**. Users who cannot reliably protect cryptographic material should use Profile 1 or Profile 2.

---

## Device Provisioning vs Account Recovery (Profile 1)

**Distinction**:

- **Provisioning**: User still has access to an existing valid UCK (e.g., phone still works); wants to add a new device. Provider issues new Delegation to new UCK. User now has two concurrent UCKs.

- **Recovery**: User has lost access to all UCKs (phone lost, device reset); needs to regain access. Provider revokes old UCKs and issues new Delegation. User has one UCK.

**Safety Delay Application**:

- **Provisioning**: No safety delay required. User can authenticate with existing UCK to verify intent.
- **Recovery**: Safety delay REQUIRED (24–72 hours). User cannot authenticate with existing key, so provider must delay to prevent account hijacking via stolen credentials.

**Implementation**: Providers SHOULD require different authentication signals (e.g., "answer recovery questions" or "approve from linked device") for Recovery vs Provisioning flows to make the distinction explicit to the user.

---

## UCK Storage and Concurrency (All Profiles)

Regardless of IRA profile, UCK_private is stored encrypted locally:

```
encrypted_UCK = AEAD_Encrypt(
  key = KDF(passphrase),
  plaintext = UCK_private
)
```

**Concurrent UCKs**: A user MAY have multiple concurrent valid UCKs (e.g., Laptop and Phone delegations issued at the same time, both within validity windows). Epoch-based invalidation does NOT revoke all concurrent UCKs; it only tracks state transitions.

**Revocation Storage**: To support concurrent UCKs, networks MUST track which specific UCK_public keys have been revoked. Storage options:
- **Explicit revocation list**: Store (identity_id, UCK_public, revocation_epoch, valid_until)
- **IRA-signed revocation certificate**: Include UCK_public to be revoked in the revocation message
- **Single-UCK-at-a-time model**: Rotation invalidates all previous UCKs (simpler but less flexible)

**Revocation Record Garbage Collection**:

A revocation record for UCK_A only needs to be stored until UCK_A's natural `valid_until` date has passed. Once `now > valid_until`, the key is mathematically invalid anyway (expired) and the revocation record can be garbage collected. Networks MAY discard revocation records after the delegated UCK's validity window expires plus a clock skew tolerance (e.g., 1 week). This prevents unbounded storage growth while maintaining security.

**Passphrase Changes**: Re-encrypt UCK_private; identity_id unchanged

**UCK Rotation**: IRA issues new Delegation Certificate; old UCK expires or is explicitly revoked

**Recommended Storage**: OS secure enclave, hardware keystore (TPM, Secure Enclave, YubiKey), or passphrase-encrypted local storage

---

## Session Keys (Multi-Device, Always-On Sessions)

UCK_private is a high-value key meant for occasional authentication and recovery flows. For continuous, multi-device usage (e.g., mobile apps, browser sessions), networks MAY support **Session Keys**:

**Definition**: Short-lived keys derived from UCK, specific to a network, without global identity implications.

**Properties**:
- Derived from UCK using HKDF with network-specific context
- Valid for hours to days (not weeks/months)
- Network-local (other networks don't know them)
- Revocable independently of UCK rotation
- Enable "log out of all devices" without rotating UCK

**Recommended Flow**:
1. User authenticates with UCK → Network issues session key
2. User's device uses session key for all API calls
3. Session expires → Device re-authenticates with UCK
4. If compromised → Network revokes session without affecting other identities

**UCK vs Session Key**:
- **UCK**: Identity-level authority, portable, recoverable, used for linking and recovery
- **Session Key**: Network-local convenience, short-lived, replaceable, used for continuity

This design allows users to maintain long-lived sessions across devices without exposing high-value keys to every network interaction.

---

## Institutional Identity Constraints (Enterprises, Schools, Organizations)

Organizations may implement Profile 1 or Profile 2 with explicit institutional governance:

**Authority Structure**:
- Institution acts as IRA (holds IRA_private)
- Employee/member receives UCK_private (encrypted locally)
- Institution defines recovery policies (e.g., "IT help desk can reset after 2FA")
- Optional: Legal hold capability (institution can preserve identity state for audit)

**Institutional Powers**:
- Issue delegations (no different from provider-managed IRA)
- Enforce safety delays and recovery workflows
- Audit all identity events (fully logged)
- Unlink providers (e.g., remove personal Gmail from corporate account)
- Mandate profile requirements (e.g., "must use Multi-IRA")

**Transparency Property (Critical)**:
- All institutional actions are **visible and auditable**
- No silent impersonation; all recovery is logged
- Employees can request audit trails
- Legal holds are explicit and timestamped, not hidden

**Use Cases**:
- Schools managing student accounts with parental recovery
- Enterprises linking corporate identity to federated networks
- Non-profits managing member identities with governance
- Government agencies with legal audit requirements

This visibility and auditability make institutional identity governance compatible with federated systems, unlike centralized OAuth where institutional authority is opaque.

**Custody and Guardianship** (Networks Serving Minors):

Networks serving minors SHOULD implement custody policies:

```
"custody_policy": {
  "minor_account_recovery": "any_legal_guardian",
  "custody_dispute_handling": "freeze_pending_court_order",
  "age_of_majority_transition": 18,
  "transition_process": "requires_user_opt_in"
}
```

This prevents one parent from locking out another or disputes turning into network moderation issues.

**Legacy Delegations** (Networks Serving Seniors, Families):

Networks MAY implement optional legacy delegation policies:

```
"legacy_delegation": {
  "enabled": true,
  "inactivity_trigger_days": 180,
  "legacy_contact": {"type": "email", "verified": true},
  "notification": "6_months_before_trigger"
}
```

Inactive accounts after 180 days → legacy contact notified → contact has 30 days to claim account → after 30 days, account transitions to "MEMORIAL" state.
