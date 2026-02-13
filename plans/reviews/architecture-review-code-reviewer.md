# Architecture Review -- Code Reviewer

**Artifact:** plans/architecture.md + plans/adr/0001-0008
**Reviewer:** Code Reviewer
**Date:** 2026-02-13
**Verdict:** REQUEST_CHANGES

## Review Summary

This is a second-generation architecture document following 21 findings from the requirements review, and it is substantially improved. The pagination contradiction from the prior review is resolved, new ADRs 0006-0008 address cancellation, security events, and API key lifecycle thoroughly, and the database schema is detailed with concrete DDL. However, two critical issues from the first architecture review remain unfixed (ER diagram ghost entities, LangGraph parallel fan-out using an unsupported API), and new issues have emerged from the expanded scope -- most notably a state enum divergence between the architecture and requirements that would cause confusion at implementation time.

## Checklist Results

| Check | Result | Notes |
|-------|--------|-------|
| Contracts are concrete | PASS (with exceptions) | Database DDL, API endpoints, error codes, state schemas, SSE format, extraction schemas are all concrete. Exceptions: aggregate confidence calculation weights are undefined; `workflow_states` and `roles` entities in ER diagram are phantom references. |
| Data flow covers error paths | PASS | Checkpoint retry (3 attempts, exponential backoff), LLM fallback (ADR-0002), Redis degradation (in-memory fallback), LangFuse degradation (stdout fallback), zero-document failure path, and cancellation during AGENTS_RUNNING are all covered. |
| Exit conditions are machine-verifiable | N/A | Architecture document, not a task document. |
| File structure maps to actual codebase | PASS | Section 2 explicitly notes `packages/` must be created. Proposed paths are consistent with a Turborepo monorepo layout. |
| No TBDs in binding contracts | PASS (with caveat) | Open Questions section (15) cleanly separates open items from binding decisions. However, OQ-9 (embedding model) has a binding decision already embedded in the `knowledge_base_chunks` DDL (`vector(1536)`), and OQ-12 (SSN encryption key) has a binding decision in the `applications` DDL (`borrower_ssn_encrypted BYTEA`). These should be acknowledged as binding defaults, not open questions. |

## Findings

### Critical

#### C1. ER diagram still references undefined `workflow_states` table and phantom `roles` entity

**Location:** architecture.md, Section 4.1 (lines 250-258)

**Description:** The entity relationship overview shows `applications 1--1 workflow_states` and `api_keys *--1 roles`, but neither `workflow_states` nor `roles` exists as a table definition in Section 4.2. Workflow state is tracked via `applications.status` + LangGraph checkpoint tables. Roles are a CHECK constraint on `api_keys.role`, not a normalized table. This issue was flagged in the first architecture review (Critical finding) and has not been corrected.

**Impact:** Implementers reading the ER diagram will expect to create tables that do not exist. Database engineers will attempt to create foreign key relationships to non-existent entities.

**Suggestion:** Replace the ER overview with:
```
applications 1--* documents
applications 1--* audit_events
applications 1--* agent_results
api_keys (role via CHECK constraint)
sessions *--1 api_keys (nullable)
chat_sessions 1--* chat_messages
knowledge_base_documents 1--* knowledge_base_chunks
system_configurations (standalone)
security_events (standalone)
```

#### C2. LangGraph parallel fan-out pseudocode still uses unsupported API pattern

**Location:** architecture.md, Section 6.1, lines 888-896

**Description:** The `add_conditional_edges` call maps `"parallel_agents"` to a list `["credit_analysis", "risk_assessment", "compliance_checking", "fraud_detection"]`. LangGraph's `add_conditional_edges` does not accept a list of node names as a value -- each value must be a single node name or `END`. Parallel fan-out requires either separate `add_edge()` calls from the source node to each parallel target, or using `Send()` objects from `langgraph.constants`. This issue was flagged as Critical in the first architecture review and remains uncorrected.

**Impact:** A Backend Developer implementing this graph definition will encounter a runtime error. The pseudocode will not compile as written and provides no guidance on the correct pattern.

**Suggestion:** Replace the conditional edge with a routing function that uses `Send()`, or replace with unconditional edges:
```python
# Option A: Unconditional edges (simplest for fixed parallel set)
graph.add_conditional_edges(
    "document_processing",
    route_after_documents,
    {"continue": "fan_out_agents", "failed": END}
)
# Where fan_out_agents dispatches via Send() to each parallel agent

# Option B: Separate edges (if LangGraph supports multi-edge from same node)
graph.add_edge("document_processing", "credit_analysis")
graph.add_edge("document_processing", "risk_assessment")
graph.add_edge("document_processing", "compliance_checking")
graph.add_edge("document_processing", "fraud_detection")
```
Choose one pattern and document it correctly. The current pseudocode must not ship to implementers as-is.

#### C3. Application status enum diverges between architecture and requirements

**Location:** architecture.md, Section 4.2 (lines 278-283) vs. requirements.md REQ-1.4A (line 87), REQ-1.16 (line 276)

**Description:** The architecture defines these application statuses:
```
DRAFT, SUBMITTED, INITIALIZED, DOCUMENT_PROCESSING,
AGENTS_RUNNING, AGGREGATING_RESULTS, ROUTING_DECISION,
AWAITING_HUMAN_REVIEW, AWAITING_DOCUMENTS,
APPROVED, DENIED, CANCELLED
```
The requirements (REQ-1.4A criteria 1, REQ-1.16 criteria 2) reference per-agent states that do not exist in the architecture:
```
CREDIT_ANALYSIS, RISK_ASSESSMENT, COMPLIANCE_CHECK, FRAUD_CHECK
```
These appear where the architecture uses `AGENTS_RUNNING`. The requirements also reference `ROUTING_DECISION` in the UI timeline (REQ-1.16) but not `AGGREGATING_RESULTS`.

**Impact:** If left unresolved, the Tech Lead and Backend Developer will not know which status values to implement. The database CHECK constraint (architecture) and the acceptance criteria (requirements) contradict each other. This is a binding contract disagreement between two authoritative documents.

**Suggestion:** The architecture's approach (`AGENTS_RUNNING` as a single status during parallel execution) is more consistent with the actual LangGraph execution model where multiple agents run concurrently. Per-agent statuses would require updating the application status on each agent start/finish, which is chattier and less accurate when agents run in parallel. Recommend updating the requirements to align with the architecture's status enum. Specifically, update REQ-1.4A criteria 1 and REQ-1.16 criteria 2 to use `AGENTS_RUNNING` and `AGGREGATING_RESULTS` instead of per-agent state names.

### Warning

#### W1. SSN redaction pattern is inconsistent between specification table and code

**Location:** architecture.md, Section 9.1 (PII table at line 1535 vs. code at line 1573)

**Description:** The PII field enumeration table specifies the SSN redaction pattern as `***-**-1234` (preserving last 4 digits), matching REQ-1.19A. However, the `PIIRedactionFilter._redact()` code example at line 1573 uses `SSN_PATTERN.sub("***-**-****", text)` -- which replaces the entire SSN with stars including the last 4 digits. These two specifications contradict each other. The code example is what implementers will copy.

**Impact:** The code implementation will mask SSNs completely (`***-**-****`) instead of preserving the last 4 digits (`***-**-1234`) as required by REQ-1.19A. This defeats the debugging utility that the specification intentionally provides.

**Suggestion:** Fix the regex substitution in the code example to preserve the last 4 digits:
```python
def _redact(self, text: str) -> str:
    text = self.SSN_PATTERN.sub(
        lambda m: f"***-**-{m.group()[-4:]}", text
    )
```
Also update the phone number substitution similarly if the intent is to preserve last 4 digits (the table says `***-***-XXXX` but the code uses `***-***-****`).

#### W2. `datetime.utcnow()` is deprecated in Python 3.12

**Location:** architecture.md, Section 8.3, line 1518

**Description:** The `require_recent_auth` code snippet uses `datetime.utcnow()`, which was deprecated in Python 3.12 (the target runtime per the technology stack table). This was flagged in the prior architecture review and has not been corrected.

**Impact:** The code example will propagate a deprecation warning into every file that copies this pattern. Python 3.12 emits `DeprecationWarning: datetime.utcnow() is deprecated` at runtime.

**Suggestion:** Replace with `datetime.now(datetime.timezone.utc)` or use `from datetime import timezone` and `datetime.now(tz=timezone.utc)`.

#### W3. Aggregate confidence calculation weights are undefined

**Location:** architecture.md, Section 6.1 (Edge Conditions table, line 939) and LoanProcessingState (line 1047)

**Description:** REQ-2.20 criteria 5 specifies "the aggregate confidence score is the weighted average of all successful agents' confidence scores." The architecture stores `aggregate_confidence` in `LoanProcessingState` and uses it in routing decisions, but nowhere does the architecture define: (a) what the weights are for each agent, (b) how the weights are determined, (c) what happens when the denominator changes due to agent failures (failed agents contribute 0.0 but what is their weight?). This was noted in the prior review's checklist ("aggregate confidence calculation is referenced but never defined") and is still absent.

**Impact:** The supervisor agent implementer must invent the weighting scheme. Different developers may interpret "weighted average" differently. The routing thresholds (0.85 auto-approve, 0.50 escalation) are meaningless without knowing how the aggregate score is computed, since the weights determine the score's range and distribution.

**Suggestion:** Define the weights explicitly in the architecture. For example:
```
| Agent | Weight | Rationale |
|-------|--------|-----------|
| credit_analysis | 0.30 | Credit is the strongest predictor |
| risk_assessment | 0.30 | DTI/LTV are critical risk factors |
| compliance_check | 0.20 | Binary compliance is pass/fail |
| fraud_detection | 0.20 | Fraud signals are high-impact |
```
Also specify the formula: `aggregate = sum(agent_confidence * weight) / sum(weights_of_successful_agents)`. Failed agents should be excluded from both numerator and denominator (not contribute 0.0 to the numerator while their weight remains in the denominator).

#### W4. RBAC table grants reviewer role permission to create/update applications and submit review decisions

**Location:** architecture.md, Section 8.2, lines 1469-1483

**Description:** The RBAC table shows `reviewer` can "Create/update applications" (Yes) and "Submit review decisions" (MEDIUM: Yes, LOW: Yes). However, the `reviewer` role is described as an audit/compliance role (David, P3 -- Compliance Officer). There is no requirement for a compliance officer to create loan applications or make loan approval/denial decisions. The role hierarchy note says "reviewer > senior_underwriter > loan_officer" with inheritance, which means reviewer inherits all lower-role permissions -- but this is semantically wrong for a compliance/audit role.

Additionally, the state transition table (Section 5.2) lists `DRAFT -> SUBMITTED` as only `loan_officer, senior_underwriter` (no reviewer), but the endpoint catalog shows `POST /api/applications/{id}/submit` as `loan_officer+` which would include reviewer per the hierarchy.

**Impact:** A compliance officer who should be observing and auditing the process can also create applications, submit them for processing, and make approval/denial decisions. This conflates the audit function with the operational function, which undermines the separation of duties that the system is designed to demonstrate.

**Suggestion:** The role hierarchy approach (reviewer > senior_underwriter > loan_officer) is too simplistic for this domain. Consider making `reviewer` a non-hierarchical role that has read-all + admin permissions but NOT operational permissions (create, submit, review decisions, cancel). This would require changing from `require_role(minimum_role)` to a permission-based check, but it better models the real-world separation between operations and compliance. At minimum, document this as a known simplification if the hierarchy approach is kept for MVP.

#### W5. `documents` and `agent_results` use ON DELETE CASCADE from `applications`, but `audit_events` blocks application deletion via FK

**Location:** architecture.md, Section 4.2 (lines 311, 344, 440)

**Description:** `documents.application_id` and `agent_results.application_id` both use `ON DELETE CASCADE`. `audit_events.application_id` uses the default `ON DELETE RESTRICT` (no action specified). This means any attempt to DELETE an application row will fail with a foreign key violation because `audit_events` references it. The CASCADE on documents and agent_results is therefore dead code -- it can never execute as long as audit events exist for the application.

This is actually a good outcome (applications with audit trails should not be deletable), but it is not documented as an intentional design choice. The `app_user` role has DELETE permission on `applications`, so a developer might write application deletion logic and be confused when it fails at the FK level.

**Impact:** Developer confusion. Someone will write a DELETE endpoint or service method for applications, encounter the FK error, and not understand why CASCADE on documents is not sufficient.

**Suggestion:** Add a comment to the `applications` DDL: `-- Note: Applications cannot be deleted once audit_events reference them (FK RESTRICT). This is intentional. Use CANCELLED status for withdrawn applications.` Also consider whether `app_user` should have DELETE permission on `applications` at all -- if the intent is that applications are never deleted (only cancelled), then removing DELETE permission on `applications` for `app_user` would make the intent explicit at the role level.

#### W6. `sessions` table lacks a unique constraint or index for concurrent session prevention

**Location:** architecture.md, Section 4.2 (lines 492-506)

**Description:** The `sessions` table has no unique constraint to prevent multiple active sessions for the same `api_key_id`. The indexes are on `api_key_id`, `expires_at`, and `session_type`, but none enforce that an API key can only have one active session. The key rotation logic (ADR-0008) says "Terminate all sessions associated with the old key" which implies multiple sessions per key are possible. However, the re-authentication check (`require_recent_auth`) queries a single session, not a set of sessions. If multiple sessions exist per key, which one is checked?

**Impact:** Ambiguity in session management behavior. If the system permits multiple concurrent sessions per API key, the re-authentication check may pass against a stale session. If single-session is intended, there is no constraint to enforce it.

**Suggestion:** Define the intended behavior explicitly. If multiple sessions per key are allowed, document how `require_recent_auth` identifies the correct session (most recent? associated with current request?). If single-session is intended, add a partial unique index: `CREATE UNIQUE INDEX idx_sessions_active_key ON sessions(api_key_id) WHERE api_key_id IS NOT NULL AND expires_at > now();`

### Suggestion

#### S1. Phone number redaction pattern in code does not preserve last 4 digits

**Location:** architecture.md, Section 9.1, line 1574

**Description:** The PII table specifies phone redaction as `***-***-XXXX` (show last 4 digits) but the code example uses `PHONE_PATTERN.sub("***-***-****", text)` which masks all digits. Same issue as the SSN pattern (W1) but lower severity since phone numbers are less critical for debugging.

**Suggestion:** Apply a similar lambda-based substitution to preserve the last 4 digits, or document the full-mask behavior as intentional.

#### S2. `security_events` table should have its own immutability protection

**Location:** architecture.md, Section 4.2 (lines 412-431)

**Description:** ADR-0007 notes "The security_events table is not itself immutable (it uses the standard app_user role for reads) -- this is intentional; security events are operational data, not regulatory audit records." However, `security_events` records evidence of tamper attempts against the audit trail (AUDIT_MUTATION_ATTEMPT). If a sufficiently privileged attacker can delete `audit_events` rows AND delete the corresponding `security_events` that logged the attempt, the attack is invisible. The `audit_writer` role has INSERT-only on `security_events`, but `app_user` has full CRUD.

**Suggestion:** Consider making `security_events` append-only for `app_user` as well (INSERT + SELECT only, no UPDATE/DELETE). This adds another layer of protection at minimal cost. The ADR already acknowledges this trade-off; it may be worth reconsidering for the MVP since the pattern is already established for `audit_events`.

#### S3. Open Question 10 (seed data quantity) should specify deterministic seed for test reproducibility

**Location:** architecture.md, Section 15, line 2050

**Description:** Open Question 10 recommends 12 sample applications with a specific outcome distribution (4 approvals, 2 medium escalations, etc.). The mocked credit bureau service (Section 6.6) uses `hash(application_id)` for deterministic generation. The seed data should use fixed UUIDs (not randomly generated) so that the mocked credit bureau produces the same credit scores on every setup, ensuring the expected outcomes are reproducible.

**Suggestion:** Specify that seed data uses hardcoded UUIDs for application IDs, not `gen_random_uuid()`. This ensures the mocked service's hash-based determinism produces the expected outcome distribution. Document the mapping: "Application UUID X -> credit score Y -> expected outcome Z."

#### S4. Consider adding a `workflow_states` table that the ER diagram phantom reference was hinting at

**Location:** architecture.md, Section 4.2

**Description:** While C1 recommends removing the phantom `workflow_states` reference, there is a case for actually creating this table. The `applications.status` column tracks the current state, but the system has no queryable history of state transitions with timestamps. The `audit_events` table contains state transitions, but querying it for "time spent in each state" or "average AWAITING_HUMAN_REVIEW duration" requires filtering by event_type and parsing details. A dedicated `workflow_state_history` table (application_id, from_state, to_state, transitioned_at, actor) would make workflow analytics queries trivial.

**Suggestion:** If state transition analytics are a Phase 5 concern, defer this. If any Phase 1-3 requirement needs "days_in_queue" calculations (REQ-1.17 criteria 2 mentions this), then a state history table would be useful. At minimum, note this as a Phase 5 enhancement opportunity.

#### S5. `chat_sessions` table has redundant `api_key_id` column

**Location:** architecture.md, Section 4.2 (lines 513-521)

**Description:** `chat_sessions` has both `session_id UUID REFERENCES sessions(id)` and `api_key_id UUID REFERENCES api_keys(id)`. The `sessions` table already has `api_key_id`. The `chat_sessions.api_key_id` is redundant -- it can be obtained by joining through `sessions`. Having it in both places creates a risk of inconsistency (the `chat_sessions.api_key_id` could differ from `sessions.api_key_id` for the same session).

**Suggestion:** Remove `api_key_id` from `chat_sessions` and join through `sessions` when the API key is needed. Or add a comment documenting the intentional denormalization for query performance.

### Positive

#### P1. ADRs 0006-0008 are exemplary

The new ADRs for workflow cancellation (0006), security events (0007), and API key lifecycle (0008) are thorough, well-structured, and directly trace to specific requirements criteria. ADR-0008 in particular provides an end-to-end lifecycle (generation, storage, authentication flow, rotation flow, default seeding, production enforcement) that a developer can implement without ambiguity. The "Mitigation" subsections within options (e.g., ADR-0006's bounded delay for graceful cancellation) show mature trade-off analysis.

#### P2. Cancellation design (Section 5.3) is comprehensive and well-contracted

The cancellation API contract includes request format, success response, two distinct error responses (terminal state 400, wrong role 403), and maps precisely to REQ-1.4A's five acceptance criteria. The graceful-completion approach (allow in-progress steps to finish, check flag before dispatch) is the correct pattern for LangGraph and is documented with clear reasoning in ADR-0006.

#### P3. Security events table creates a clean forensic trail

The separation of security events from audit events (ADR-0007) is a good design choice. The trigger function that logs to `security_events` before raising the exception on `audit_events` mutation ensures tamper attempts are recorded even if the mutation is blocked. The hourly gap detection query is concrete SQL (Section 4.5) that can be implemented directly.

#### P4. Input validation bounds table (Section 9.5) is concrete and comprehensive

The bounds table covers all financial fields, identity fields, and text fields with specific constraints. The explicit prohibition of `eval()`, `exec()`, and shell execution is valuable for a teaching quickstart. The constraint that `cancellation_reason` requires minimum 10 characters and `justification` requires minimum 20 characters matches the requirements exactly.

#### P5. Interface stability guarantees table (Section 14) is valuable for phased development

The explicit documentation of which interfaces are stable from which phase, with additive-only evolution, gives downstream implementers confidence that their work will not be invalidated by later phases. This is uncommon in architecture documents and demonstrates thoughtful phased design.

#### P6. Document extraction schemas (Section 6.5) are directly implementable

Each extraction schema (W2, PayStub, BankStatement, Appraisal, TaxReturn) includes per-field confidence scores and maps 1:1 to the requirements (REQ-2.2 through REQ-2.4B). The `field_confidences: dict[str, float]` pattern is a clean approach for per-field confidence that allows the fraud agent to identify which specific fields are unreliable.
