# ADR-0007: Security Events and Audit Gap Detection

## Status
Accepted

## Context
REQ-1.7 strengthens the audit trail immutability requirements beyond what was in the original architecture. The updated requirements specify:

1. When a database trigger blocks an UPDATE or DELETE attempt on `audit_events`, the attempt must be logged to a `security_events` table **before** the exception is raised (REQ-1.7, criteria 7)
2. Automated hourly gap detection must run and alert if sequence number gaps are found in the audit trail (REQ-1.7, criteria 4)
3. Role-based read permissions must control audit trail access (REQ-1.7, criteria 6)

The original ADR-0003 established the three-layer immutability approach (INSERT-only role, triggers, sequence gaps) but did not specify where trigger attempt logs are stored or how gap detection is automated.

## Options Considered

### Option 1: Log trigger attempts to application logs only
- **Pros:** Simple; no additional table; uses existing logging infrastructure
- **Cons:** Log entries can be rotated, deleted, or missed; not queryable for security analysis; does not satisfy REQ-1.7 requirement for a dedicated security_events table; logs are not durable evidence

### Option 2: Dedicated security_events table with trigger-level INSERT
- **Pros:** Persistent, queryable record of all mutation attempts; trigger writes directly to the table before raising the exception; provides a forensic trail that is separate from the audit trail itself; satisfies REQ-1.7 explicitly
- **Cons:** Adds one more table; trigger must have INSERT permission on security_events (the audit_writer role already needs this); slightly more complex trigger function

### Option 3: Append to audit_events with a special event_type
- **Pros:** No new table; reuses existing infrastructure
- **Cons:** Circular dependency -- the trigger that blocks mutations on audit_events would need to INSERT into audit_events, which could create issues if the INSERT itself triggers other logic; conflates audit trail events with security events; harder to query security events separately

## Decision
**Option 2: Dedicated security_events table with trigger-level INSERT.**

The `security_events` table captures:
- Audit mutation attempts (trigger fires before exception)
- Audit gap detection results (hourly background task)
- Other security-relevant events (prompt injection detections, rate limit abuse patterns, unauthorized access attempts)

The trigger function in `prevent_audit_mutation()` INSERTs into `security_events` before raising the exception. This ensures the attempt is recorded even though the mutation is blocked.

**Hourly gap detection** is implemented as an `asyncio` background task within the FastAPI lifespan. It queries for sequence number gaps in `audit_events` per `workflow_id` for events created in the last 25 hours (overlapping window to catch edge cases). When gaps are detected:
1. A `security_event` is written with event_type `AUDIT_GAP_DETECTED`
2. A WARNING-level log is emitted for alert routing
3. The gap details (workflow_id, gap_after sequence number) are recorded in the event details

**Role-based read permissions** on `audit_events` are enforced at the application layer through the existing RBAC middleware, not at the database level. The `reviewer` role can read all audit events. The `loan_officer` and `senior_underwriter` roles can only read audit events for applications they have permission to access (based on confidence-level visibility rules).

## Consequences

### Positive
- Every audit mutation attempt is persistently recorded, providing forensic evidence
- Automated gap detection proactively identifies integrity issues before regulatory examination
- Security events are queryable separately from the main audit trail
- The security_events table can be extended for other security monitoring needs (prompt injection, rate limit abuse)

### Negative
- One additional table in the schema
- The `audit_writer` database role needs INSERT permission on `security_events` (in addition to `audit_events`)
- The hourly background task adds minimal but non-zero resource usage
- Gap detection has a 1-hour maximum detection latency (acceptable for MVP; production systems might use real-time streaming)

### Neutral
- The `security_events` table is not itself immutable (it uses the standard `app_user` role for reads) -- this is intentional; security events are operational data, not regulatory audit records
- The background task runs as an asyncio task in the FastAPI lifespan, which is simpler than a separate cron job or celery beat but couples it to the API process lifecycle
