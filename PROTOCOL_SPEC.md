# FIP (Federated Identity Protocol) Specification (Normative)

This document specifies the core cryptographic protocol for identity and authentication. All sections use normative language (MUST, SHOULD, MAY) as per RFC 2119.

## 1. Cryptographic Primitives

**Required Algorithms**:
- **Public Key Cryptography**: Ed25519 (RFC 8032)
- **Key Derivation**: HKDF (RFC 5869) with SHA-256
- **Authenticated Encryption**: AEAD with AES-256-GCM or ChaCha20-Poly1305
- **Hashing**: SHA-256
- **Data Encoding**: CBOR (RFC 8949) with canonical encoding (RFC 8949, Section 4.2)

## 2. Identity Model (Normative)

**Identity Root Authority (IRA)**:
- Holds IRA_private (private key, never transmitted)
- Publishes IRA_public (Ed25519 public key)
- Issues delegation certificates to User Control Keys
- MUST NEVER sign authorization proofs directly (Sacred Rule)

**User Control Key (UCK)**:
- Holds UCK_private (Ed25519 private key, stored encrypted locally)
- Signs all authorization proofs
- Tied to specific device/client
- Time-limited via delegation certificate
- Rotatable without losing identity

**Identity ID (identity_id)** (Deterministic Derivation):

```
PRK = HKDF-Extract(salt, IRA_public)
identity_id = BASE64(HKDF-Expand(PRK, "identity-anchor", L))
```

Where:
- `salt` MUST be the fixed ASCII string "identity-anchor.v1" (UTF-8, 18 bytes)
- `"identity-anchor"` = fixed context string (UTF-8)
- `L` = output length (minimum 16 bytes; recommend 24-32 bytes)
- `IRA_public` is the input public key

**Properties of identity_id**:
- Deterministic (same IRA_public always produces same identity_id)
- Portable (same across all networks and providers)
- Collision-resistant (≥128 bits)
- Stable across UCK rotation (anchored to IRA, not UCK)

## 3. Delegation Certificate Format (Normative)

A delegation certificate MUST be encoded in canonical CBOR and contain:

```
{
  "identity_id": <base64-encoded-identity_id>,
  "delegated_key": <UCK_public-Ed25519>,
  "valid_from": <ISO8601-timestamp>,
  "valid_until": <ISO8601-timestamp>,
  "issuing_authority": <provider-domain-or-entity-name>,
  "delegation_id": <unique-nonce>,
  "epoch": <monotonic-integer>,
  "authority_signature": <base64-encoded-Ed25519-signature>
}
```

**Signature Input** (Normative):

The `authority_signature` MUST be computed as:

```
signature = Sign_IRA(
  identity_id ||
  delegated_key ||
  valid_from ||
  valid_until ||
  epoch ||
  delegation_id ||
  issuing_authority
)
```

**Canonical Encoding** (Normative):

- Delegation certificates MUST be serialized in CBOR canonical form before transmission
- Any modification to the canonical form MUST invalidate the signature
- Recipients MUST reject non-canonical delegations

## 4. Authorization Proof Format (Normative)

An authorization proof MUST be encoded in canonical CBOR and contain:

```
{
  "identity_id": <base64-encoded-identity_id>,
  "provider_domain": <provider-requesting-authentication>,
  "network_domain": <target-network>,
  "policy_id": <provider-policy-identifier>,
  "nonce": <unique-per-request>,
  "issued_at": <ISO8601-timestamp>,
  "expires_at": <ISO8601-timestamp>,
  "epoch": <network's-last-seen-epoch>,
  "proof": <base64-encoded-Ed25519-signature>
}
```

**Signature Input** (Normative):

The `proof` MUST be computed as:

```
proof = Sign_UCK(
  identity_id ||
  provider_domain ||
  network_domain ||
  policy_id ||
  nonce ||
  issued_at ||
  expires_at ||
  epoch
)
```

**Nonce Requirements** (Normative):

- Nonces MUST be unique per authorization proof
- Networks MUST reject proofs with previously-seen nonces (replay prevention)
- Nonces MUST be valid only within the `expires_at` window
- Networks SHOULD accept proofs with `issued_at` within ±5 minutes of current time (clock skew tolerance)
- Networks MAY discard nonce records after `expires_at + clock_skew_tolerance`

## 5. Epoch and State Management (Normative)

**State Epoch Definition**:

Every identity has a monotonically increasing `epoch` counter. The epoch increments on:
- New delegation issuance
- UCK revocation
- Provider unlinking
- Recovery operations

**Epoch Inclusion** (Normative):

All signed artifacts (delegations, proofs, revocations) MUST include an `epoch` field signed by a valid IRA.

**Epoch Monotonicity Rule** (Normative):

Networks MUST reject any artifact with `epoch < last_seen_epoch` for that identity_id, provided the issuing IRA is currently trusted for that identity.

**Epoch Authority Boundary** (Normative, Critical):

Epoch monotonicity guarantees only hold within a trusted IRA boundary. A network MUST ignore or reset epoch tracking if the IRA issuing the epoch is no longer trusted (e.g., due to unlinking).

## 6. Network Verification Process (Canonical, Normative)

Networks MUST perform verification in the following order; failure at any step aborts processing:

**Step 0: IRA Blacklist Check (Optional but Recommended)**
- Networks MAY maintain a blacklist of IRA public keys for known compromised or abusive identities
- If IRA_public is blacklisted, REJECT attestation immediately

**Step 1: Delegation Certificate Verification**
- Recompute `identity_id` from `IRA_public`: `identity_id = BASE64(HKDF-Expand(HKDF-Extract("identity-anchor.v1", IRA_public), "identity-anchor", L))`
- Confirm recomputed `identity_id` matches the one in the attestation
- Verify delegation certificate signature using `IRA_public`
- Verify delegation `valid_from <= now <= valid_until`
- Verify delegation `valid_until` does not exceed network's trust horizon for that IRA
- Check if delegation has been revoked; reject if revoked
- Extract `UCK_public` from delegation

**Step 2: Authorization Proof Verification**
- Verify proof signature using `UCK_public`
- Confirm proof is within validity window (`issued_at <= now <= expires_at`)
- Check that `nonce` has not been previously accepted (replay prevention)
- Confirm proof's `epoch >= last_seen_epoch` for that identity (monotonicity)
- Update `last_seen_epoch` to proof's `epoch`

**Step 3: Attestation Acceptance**
- Provider's attestation is accepted
- Network establishes or updates subject mapping: `identity_id -> subject_id`
- Provider credentials are cached and bound to `subject_id`

## 7. Data Encoding and Canonical Format (Normative)

**CBOR Encoding** (Normative, Required):

All protocol artifacts that are signed or verified (attestations, delegations, proofs, revocations) MUST be encoded using CBOR as defined in RFC 8949.

**Canonical Encoding** (Normative, Required):

Implementations MUST use CBOR canonical encoding as defined in RFC 8949, Section 4.2. Any artifact not in canonical CBOR form MUST be rejected.

**No Alternative Encodings** (Normative, Critical):

Implementations MUST NOT accept or emit JSON, CBOR diagnostic notation, or any other text-based or non-canonical binary format for signed protocol artifacts.

**Transport Independence**:

CBOR-encoded artifacts MAY be transported over any protocol (HTTPS, WebSocket, file, QR code, etc.) without re-encoding.

## 8. Sacred Rules (Non-Negotiable)

**Non-Impersonation Invariant** (Normative, Critical):

An IRA MUST NOT directly sign user authorization proofs. Any implementation that violates this rule is insecure and non-compliant.

Consequence of violation: Providers can silently authenticate as users, making recovery and authentication indistinguishable, and auditing impossible.

**Salt Invariance** (Normative, Critical):

The HKDF salt MUST be the fixed ASCII string "identity-anchor.v1". Implementations MUST NOT substitute dynamic, per-network, or per-provider salts. Any implementation using a different salt is non-compliant.

**Epoch Monotonicity Within Trust** (Normative):

Epochs MUST increase monotonically within a trusted IRA boundary. No rollback of epoch is permitted.

**Algorithm Identifiers** (Normative):

All signed artifacts MUST include explicit algorithm identifiers in the `algorithms` field. Example:
```json
"algorithms": {
  "signing": "ed25519",
  "kdf": "hkdf-sha256",
  "encoding": "cbor-canonical"
}
```

This enables future algorithm migration without ambiguity.

**Identity Immutability** (Normative):

`identity_id` is cryptographically bound to `IRA_public` and immutable. Forking is not possible. New IRA = new `identity_id` (no exceptions). Networks MUST NOT attempt to reassign, fork, or alter `identity_id` between IRAs.

## 9. Security Properties (Informative)

FIP ensures:

- **No Identifier Squatting**: identity_id is derived cryptographically, not allocated; cannot be claimed or guessed
- **Deterministic Identity Continuity**: Same identity across all networks (same identity_id)
- **Provider Independence**: No single provider controls identity_id derivation
- **Rotatable Keys**: UCK can be replaced without losing identity
- **Auditable Recovery**: IRA-initiated operations are logged, not silent
- **Bounded Inconsistency**: Revocation is eventually consistent; temporary stale state is acceptable and bounded by TTLs

FIP does NOT ensure:

- Immediate global revocation
- Protection against malicious networks
- Reputation or trust (attestation is process, not social)
- Resistance to Sybil attacks (left to network/policy layer)
