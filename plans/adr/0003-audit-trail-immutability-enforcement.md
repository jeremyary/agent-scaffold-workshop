# ADR-0003: Audit Trail Immutability Enforcement

## Status
Accepted

## Context
The system requires an immutable audit trail for regulatory compliance. Every agent decision, human action, and workflow state transition must be recorded permanently. The audit trail must be tamper-resistant -- not just protected by application code, but enforced at the database level. This is a P0 requirement driven by the mortgage lending domain's regulatory environment (ECOA, Fair Housing Act).

Application-layer-only enforcement is insufficient because:
- Application bugs could accidentally update or delete audit records
- A compromised application could tamper with the trail
- Direct database access (e.g., by an administrator) bypasses application logic
- Regulatory examiners expect database-level integrity guarantees

## Options Considered

### Option 1: Application-layer enforcement only
- **Pros:** Simple; no special database configuration; no separate roles
- **Cons:** Any code path with database access can modify audit records; does not satisfy regulatory expectation of database-level integrity; vulnerable to application bugs

### Option 2: Separate INSERT-only database role
- **Pros:** Audit writes use a restricted role that can only INSERT; application's general role cannot modify audit records
- **Cons:** Does not prevent a database administrator or superuser from modifying records; requires managing two connection pools

### Option 3: INSERT-only role + triggers blocking UPDATE/DELETE + sequence gap detection
- **Pros:** Three layers of protection: role-based access control, trigger-based mutation blocking (even for superusers), and sequence numbers for gap detection; satisfies regulatory audit integrity requirements; demonstrates best practices for the quickstart
- **Cons:** Most complex to set up; triggers add a small overhead to UPDATE/DELETE attempts (which should never happen); two connection pools required

**Enhancement (REQ-1.7 update):** Triggers now log mutation attempts to a dedicated `security_events` table before raising the exception (see ADR-0007). Automated hourly gap detection runs as a background task and writes alerts to `security_events`. Role-based read permissions on audit data are enforced at the application layer.

## Decision
**Option 3: INSERT-only role + triggers + sequence gap detection.**

The audit trail uses three layers of protection:

1. **Separate database role (`audit_writer`):** Created during migration. Has INSERT permission only on `audit_events`. The application maintains a separate connection pool for audit writes using this role.

2. **Database triggers:** `BEFORE UPDATE` and `BEFORE DELETE` triggers on `audit_events` that raise an exception, blocking the operation regardless of which role attempts it (including superusers).

3. **Sequence numbers:** Each audit event has a monotonically increasing `sequence_number` (BIGSERIAL). Gap detection queries identify missing sequence numbers, which would indicate unauthorized deletion.

This is the most defensive option and appropriate for a regulated-industry quickstart that teaches compliance patterns.

## Consequences

### Positive
- Audit trail integrity is enforced at the database level, not just the application level
- Demonstrates production-quality compliance patterns (teaching value)
- Three independent verification layers (role, trigger, sequence) provide defense in depth
- Regulatory examiners can verify integrity by checking sequence continuity

### Negative
- Two connection pools required (one for general operations, one for audit writes)
- Alembic migration must create the `audit_writer` role and configure permissions
- Slightly more complex database setup (documented in quickstart guide)
- Triggers prevent legitimate data correction -- if an audit event has a typo, a correcting event must be appended rather than updating the original

### Neutral
- The trigger overhead is negligible since UPDATE/DELETE should never be attempted on the audit table in normal operation
- The sequence_number column is automatically managed by PostgreSQL (BIGSERIAL)
