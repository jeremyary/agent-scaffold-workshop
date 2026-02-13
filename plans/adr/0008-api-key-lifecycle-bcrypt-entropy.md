# ADR-0008: API Key Lifecycle with Bcrypt and Entropy

## Status
Accepted

## Context
REQ-1.10 was significantly strengthened during requirements review. The updated requirements specify:

1. API keys must be generated with 256-bit entropy using a cryptographically secure random number generator (REQ-1.10, criteria 7)
2. Keys must be hashed using bcrypt (work factor 12 or higher) before storage (REQ-1.10, criteria 8)
3. Key rotation must generate audit events (REQ-1.10, criteria 9)
4. Rotation requires re-authentication within the last 5 minutes (REQ-1.10, criteria 10)
5. Rotating a key must terminate all sessions using the old key (REQ-1.10, criteria 11)
6. Default keys must be seeded during setup for all 3 roles (REQ-1.10, criteria 12)

The original architecture stored keys as hashes but did not specify bcrypt, entropy requirements, or the full rotation lifecycle.

## Options Considered

### Option 1: SHA-256 hashing with random key generation
- **Pros:** Fast lookup (can hash once and do a direct database lookup by hash); simple implementation
- **Cons:** SHA-256 is not designed for password/key hashing (no work factor, vulnerable to brute force with GPU); does not satisfy REQ-1.10 criteria 8 which explicitly requires bcrypt

### Option 2: bcrypt hashing with key prefix lookup
- **Pros:** bcrypt is designed for password/key hashing with configurable work factor; resistant to brute force; satisfies REQ-1.10 explicitly; industry standard for secret storage
- **Cons:** bcrypt verification requires comparing against each candidate (cannot do a direct hash lookup); requires iterating over active keys for the given role; slightly slower authentication
- **Mitigation:** Active keys per role are typically 1-3; iterating and bcrypt-verifying 3 keys adds ~30ms total (acceptable)

### Option 3: Argon2 hashing
- **Pros:** More modern than bcrypt; memory-hard (resistant to GPU attacks); configurable memory/time/parallelism
- **Cons:** Less common in the Python ecosystem; requires an additional dependency (argon2-cffi); REQ-1.10 explicitly specifies bcrypt

## Decision
**Option 2: bcrypt hashing with key prefix lookup.**

**Key generation:**
- Raw key: `secrets.token_urlsafe(32)` produces a 43-character base64url string with 256 bits of entropy
- The first 8 characters are stored as `key_prefix` in the `api_keys` table for identification without exposing the full key (useful in logs, admin UI)
- The raw key is shown only once (at generation or rotation) and never stored in plaintext

**Key storage:**
- `bcrypt.hashpw(raw_key.encode(), bcrypt.gensalt(rounds=12))` produces the hash
- The hash is stored in the `key_hash` column of `api_keys`

**Authentication flow:**
1. Parse the `Authorization: Bearer <role>:<key>` header
2. Query active keys for the parsed role: `SELECT * FROM api_keys WHERE role = $1 AND is_active = true`
3. For each returned key, `bcrypt.checkpw(raw_key.encode(), key_hash.encode())`
4. If any match, authentication succeeds; update `last_used_at`
5. If none match, return 401

**Key rotation flow:**
1. Verify caller has `reviewer` role and recent authentication (within 5 minutes)
2. Generate new key with `secrets.token_urlsafe(32)`
3. Hash new key with bcrypt (work factor 12)
4. Mark old key as `is_active = false`, set `rotated_at`
5. Insert new key record with `is_active = true`
6. Terminate all sessions associated with the old key (delete from `sessions` where `api_key_id` matches; clear Redis session data)
7. Write audit event: `API_KEY_ROTATED` with role, user_identity, old_key_prefix, new_key_prefix
8. Return new raw key in response (only time it is visible in plaintext)

**Default key seeding:**
- During `make setup`, the seed data script generates keys for all 3 roles
- Default keys are marked `is_default = true`
- Default key values are documented in the README for immediate quickstart use
- Production mode enforcement prevents starting with default keys on non-localhost

## Consequences

### Positive
- bcrypt with work factor 12 provides strong resistance to brute-force attacks
- 256-bit entropy keys are effectively unguessable
- Full rotation lifecycle with session termination prevents stale key usage
- Audit trail captures all key lifecycle events
- Key prefix allows identification in logs and admin UI without exposing the full key

### Negative
- bcrypt verification is intentionally slow (~30ms per check); with 1-3 active keys per role, authentication adds ~30-90ms
- Cannot do a direct hash lookup (must iterate and verify); this is the trade-off for using a proper key-hashing algorithm
- The raw key is shown exactly once at generation; if the user loses it, a new key must be rotated (no recovery)
- Work factor 12 may need to be increased over time as hardware improves

### Neutral
- The `key_prefix` column is a convenience feature that does not affect security (the first 8 characters of a 43-character key reveal negligible information)
- bcrypt's 72-byte input limit is not a concern with 43-character base64url keys (43 bytes < 72 bytes)
- The dependency on the `bcrypt` Python package is well-maintained and widely used
