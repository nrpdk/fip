# Network & Provider Policy Guide

This document provides operational guidance for networks and identity providers implementing this protocol. Policies are network-local and non-normative; networks retain full sovereignty.

## Network Trust Models

### Trust Horizon

A network MAY establish per-IRA trust horizons defining how long to trust delegations from that IRA.

**Example Policies**:
- Google (trusted for 90 days): accept delegations with `valid_until <= now + 90 days`
- User-managed hardware token (trusted for 1 year): accept delegations valid for up to 1 year
- Network backup IRA (trusted for 30 days): accept delegations valid for up to 30 days

**Offline Grace Period (Recommended)**:

Networks enforcing a strict Trust Horizon may inadvertently lock out users with valid cryptographic credentials who have been offline for extended periods (vacation, poor connectivity, provider downtime).

Networks SHOULD provide:
- A grace period or manual verification workflow for delegations slightly older than the trust horizon (e.g., "we trust for 7 days, but accept 10-day delegations with proof of identity")
- Out-of-band authentication options (security questions, second factor, email verification) to unlock users with valid-but-old credentials
- Clear messaging to users about trust horizon policies before deployment

This preserves security while avoiding UX lockouts of legitimate users.

### IRA Blacklist

Networks MAY maintain a blacklist of IRA public keys for known compromised or abusive identities.

**Use Cases**:
- Provider breach compromises IRA_private
- Institutional account closure (user no longer employed/enrolled)
- Legal action requiring account suspension
- Repeated abuse or platform policy violations

**Operational Mechanics**:
- Networks check IRA_public against blacklist before accepting delegations
- Blacklisted IRAs are rejected immediately; no further processing
- Networks MAY notify users of blacklisting (policy-dependent)
- Users can appeal blacklisting to network operator

### Provider Acceptance Policy

Networks decide which providers to trust for attestations.

**Policy Options**:
- **Open**: Accept attestations from any provider with valid HTTPS certificate
- **Whitelist**: Accept only pre-approved providers (e.g., GitHub, Google, Apple)
- **Tiered**: Different providers have different authority levels (e.g., "GitHub upgrades trust, unknown providers require multi-provider consensus")
- **Reputation-Based**: Accept new providers with restricted permissions; upgrade after proving reliability

**Multi-Provider Policies**:
- Networks MAY require 2+ independent provider attestations for sensitive actions (high-value resources, access grants)
- Networks MAY require specific provider combinations (e.g., "GitHub + SMS" for account recovery)

---

## Provider Unlinking Policy

### What Unlinking Means

Unlinking is the revocation of a provider's authority to issue attestations for an identity.

Unlinking:
- Does NOT destroy the identity
- Does NOT rotate the identity root (identity_id unchanged)
- DOES invalidate future attestations from that provider
- MAY invalidate existing attestations immediately or at expiry (network policy)
- Is identity-local, not global

### Who Can Unlink

A provider MAY be unlinked only by an entity holding valid Identity Root Authority (IRA) privileges for that identity.

**Who Can Act as IRA**:
- **Provider-as-IRA (Profile 1)**: That provider can unlink via recovery flow
- **Multiple-IRA (Profile 2)**: Any IRA meeting quorum requirements
- **Network backup IRA (Profile 2)**: Network (only if explicitly delegated; requires quorum)
- **Self-managed (Profile 3)**: User via their IRA

**Critical Rule**: A provider cannot unlink itself or other providers unless it is also an IRA. This prevents silent self-removal to evade audit or moderation.

### Unlinking Mechanisms

**User-Initiated Unlinking (Normal Case)**:

Used when the user has access to a valid UCK.

Flow:
1. User authenticates to the network
2. User signs an `unlink_request` with UCK (specifying provider domain)
3. Network verifies UCK delegation is valid
4. Network marks provider as unlinked

Properties:
- Immediate
- No recovery flow needed
- Fully user-controlled
- Auditable

**Recovery-Initiated Unlinking (Provider-as-IRA)**:

Used when UCK is lost or compromised and recovery flow is invoked.

Flow:
1. User completes provider recovery process (password reset, parental approval, etc.)
2. Provider (acting as IRA) issues a revocation certificate for specified provider
3. Network verifies IRA authority via signature
4. Network:
   - Revokes affected UCKs (optional)
   - Unlinks specified provider
   - Issues fresh delegation

Constraints (Normative):
- MUST notify user (or guardian)
- MUST apply safety delay (24–72 hours minimum)
- MUST be auditable and logged
- MUST NOT silently impersonate user

### Existing Attestations Upon Unlinking

Networks choose policy for existing attestations but MUST declare it.

**Recommended Policies**:
- **Immediate Revocation**: All attestations from unlinked provider become invalid immediately
- **Graceful Expiry**: Existing attestations remain valid until their expiry time
- **Session-Bound**: Active sessions allowed; new session attempts rejected

For child accounts and seniors, graceful expiry is usually safest.

### Multiple IRAs and Lock-In Mitigation

If a single provider is the only IRA, that provider can deny recovery indefinitely. This is indistinguishable from permanent identity loss.

Mitigation: Allow and encourage multiple IRAs, e.g.:
- Google (primary provider)
- Apple (device ecosystem)
- Network backup IRA (emergency only, long delay)

**Optional Quorum Model**:
```
Unlinking requires:
  any 1-of-N IRAs (user choice)
or
  M-of-N IRAs (advanced/high-security)
```

### Abuse Mitigation via Unlinking

Networks may unlink a provider as part of moderation policy:
- Provider is compromised or malicious
- Provider's attestations are unreliable
- Network decides to drop that provider

Unlinked accounts may be given a grace period to re-authenticate with another trusted provider or face account suspension.

### Critical Protection Rule

A network MUST NOT permanently orphan an identity due to provider unlinking if at least one valid IRA remains reachable.

This prevents protocol-level identity death and enforces the principle that identity is owned by the IRA layer, not by any single provider.

---

## Attestation Portability and Privacy

### Attestation TTL Policy

Providers SHOULD issue attestations with short TTLs (1–7 days recommended).

**Why**:
- Limits exposure of stale attestations
- Bounds nonce storage requirements
- Forces re-authentication, refreshing network view of identity state
- Limits damage from compromised attestations

**Networks SHOULD reject**:
- Attestations with TTLs > 30 days (unless policy-specific)
- Attestations claiming validity more than N days in the future

### Privacy: Deterministic Identity and Cross-Network Correlation

The deterministic derivation of `identity_id` from `IRA_public` enables cross-network recognition: a user's identity is the same across all networks and providers. This is intentional and required for portability.

However, this also means **privacy-sensitive communities should not rely on identity_id alone for unlinkability**. If a user wishes to maintain separate personas across different networks or communities, they MUST create separate IRAs (separate recovery authorities). A single IRA linked to multiple providers will be correlated globally.

**Privacy Properties** (What This System Does NOT Hide):

- **Provider Correlation**: Providers can correlate a user across all networks where the same identity_id is used
- **Network Correlation**: Networks can correlate a user across all providers that issue attestations for the same identity_id
- **Traffic Analysis**: Third parties observing network traffic can correlate session patterns by identity_id

Users requiring unlinkability across networks or privacy isolation MUST use separate IRAs (separate recovery authorities) for different personas.

---

## Identity Lifecycle States

Networks MAY define subject lifecycle states to manage account liveness and recovery.

**Recommended States**:
- **ACTIVE**: Account in good standing; all operations allowed
- **DEGRADED**: Recent suspicious activity; reduced permissions; recovery available
- **LOCKED**: Potential compromise or policy violation; recovery required before any operations
- **ABANDONED**: No activity for extended period (e.g., 1 year); cleanup candidate

**Transitions**:
- ACTIVE → DEGRADED: Multiple failed auth attempts, unusual access patterns
- ACTIVE/DEGRADED → LOCKED: Provider unlink, backup IRA activation, policy violation
- LOCKED → ACTIVE: Successful recovery or manual admin review
- Any state → ABANDONED: No activity for threshold period

Networks define thresholds and transitions independently.

---

## Rate Limiting and DoS Prevention

### Delegation Issuance Rate Limits

Providers SHOULD enforce limits on delegation issuance to prevent flooding:
- Max delegations per identity per day
- Max concurrent active delegations per identity
- Max delegation validity window (e.g., 5 years)

**Rationale**: A malicious IRA can issue millions of delegations, forcing networks to track revocations or validity windows. Rate limits prevent this attack.

### Nonce Storage Optimization

Networks MUST implement nonce tracking for replay prevention. To prevent storage exhaustion:

1. **Bound the replay window**: Nonces are valid only within the proof's `expires_at` window. Recommended: 5 minutes. Networks MAY reject proofs claiming validity more than N minutes in the future (e.g., 15 minutes) to limit storage load.

2. **Efficient storage**: Networks MAY use bloom filters or bit-window tracking for nonce deduplication rather than storing full nonce lists, accepting negligible false-positive rates.

3. **Garbage collection**: Networks MAY discard nonce records after `expires_at + clock_skew_tolerance`.

Example: A proof with `expires_at = now + 5 minutes` requires nonce storage for at most 5 minutes (plus clock skew). After expiry, the nonce can be forgotten.

---

## Epoch Management

### Epoch as State Machine

Epochs represent identity state version. Networks track:
- `last_seen_epoch` per identity_id
- Which IRAs have issued each epoch
- Revocation records tied to specific epochs

### Eventual Consistency

Revocation and unlinking are **eventually consistent** across networks. Temporary acceptance of stale attestations is expected and bounded by attestation TTLs.

A network may accept an attestation from a provider that another network has already unlinked, until that network receives and processes the updated epoch. This is not a flaw; it is the correct trade-off for a federated system. The alternative (global revocation signaling) would require a central coordinator and re-centralize authority.

**Key property**: Eventual consistency is bounded by:
- Attestation TTL (typically 1–7 days)
- Network cache retention (configurable)
- Epoch propagation (user re-authentication refreshes state)

No attempt to synchronize networks globally; consistency converges naturally through user re-authentication and epoch comparison.

---

## Provider Infrastructure Recommendations

### Verification Endpoint

Providers SHOULD expose a verification endpoint for networks to confirm user identity:

- **Endpoint**: `GET /.well-known/verify?user_identifier=<identifier>`
- **Identifier**: Provider-specific (email, UUID, handle, etc.)
- **Response**: `{ "verified": true, "policy": "email+sms", "policy_version": "v2" }`
- **Purpose**: Networks can query to confirm a user identity and verify provider policy

### Certificate and Domain Binding

Provider identity is established via HTTPS/TLS certificate. Networks verify:
- Domain ownership via CA chain (public or self-signed with pinning)
- Certificate validity and expiry
- Subject Alternative Names (SANs) in certificate

### Rate Limiting

Providers SHOULD rate-limit:
- Attestation issuance per identity (e.g., 5 per hour)
- Verification requests from networks (e.g., 100 per minute)
- Recovery flows (e.g., 1 per day per identity)

---

## Policy Descriptors and Attestation Standards

**Policy Descriptor Format (Normative)**:

Providers MUST publish immutable, versioned policy descriptors at `/.well-known/policies/{policy_id}.cbor`.

Once issued, `policy_id@version` is permanent. New policies get new versions (e.g., `email_sms_v1` → `email_sms_v2`).

**Standard Properties (Recommended)**:

Policy descriptors SHOULD include standard properties:
- `verified_email`: bool
- `verified_phone`: bool
- `identity_verification`: bool (ID document checked)
- `liveness_check`: bool (user present, photo/video)
- `account_age_days`: integer
- `rate_limited`: bool
- `manual_review`: bool

Avoid vague terms: ❌ "verified", ❌ "trusted", ✅ "email_sms_manual_review"

## Compliance and Auditing

### Audit Requirements

Networks and providers SHOULD log:
- All authentication events (success and failure)
- All recovery operations (timing, initiator, changes made)
- All provider linking/unlinking events
- All epoch increments and state transitions
- All blacklist additions/removals
- All recovery policy changes

**Recovery Transparency (Should)**:

Networks SHOULD notify users of all recovery actions within 1 hour with details of who performed recovery and what changed.

**Data Protection (GDPR/CCPA)**:

- `identity_id` is personal data (controller: network, processor: provider if IRA)
- Users have right to audit logs, deletion, portability
- Networks holding IRAs MUST have Data Processing Agreements with providers
- Deletion is complex (other networks may still use identity_id); be transparent with users

### User Rights

Networks SHOULD provide users:
- Audit trail access (view all login events)
- Recovery event disclosure (notify immediately when recovery is initiated)
- Linked provider management (view and revoke provider links)
- Privacy controls (manage which networks/providers can see their identity_id)

### Legal Hold and Institutional Compliance

Institutions using the protocol SHOULD define:
- Legal hold procedures (preserve account state for legal proceedings)
- Data retention policies (how long to keep audit logs)
- Account deletion policies (how to safely delete or anonymize accounts)
- Breach notification policies (who to notify and when)

This transparency makes institutional identity governance compatible with federated systems.
