# ADR-0006: Workflow Cancellation Design

## Status
Accepted

## Context
REQ-1.4A introduces a requirement to cancel in-progress workflows. When a borrower withdraws an application or a duplicate is detected, loan officers and senior underwriters need to remove the application from the processing queue by transitioning it to a CANCELLED terminal state. The design must handle cancellation during active agent execution (AGENTS_RUNNING state) without data corruption or orphaned processes.

Key questions:
1. How does cancellation interact with in-progress LangGraph execution?
2. Which roles can cancel, and which states are cancellable?
3. How is the cancellation recorded for audit compliance?

## Options Considered

### Option 1: Immediate LangGraph graph termination
- **Pros:** Instant cancellation; no wasted compute on cancelled applications
- **Cons:** Abruptly terminating mid-execution can corrupt checkpoint state; LangGraph does not natively support forced termination of running nodes; partial results may be lost or inconsistent; complex error handling

### Option 2: Application-level cancellation flag with graceful agent completion
- **Pros:** In-progress agent steps complete naturally (no corruption); the supervisor checks a cancellation flag before dispatching new nodes; clean state transition; works within LangGraph's existing model; simple to implement
- **Cons:** A brief delay between cancellation request and actual stop (current agent step finishes); some compute is "wasted" on the completing step
- **Mitigation:** The delay is bounded by the longest individual agent step (typically a few seconds for an LLM call); this is acceptable for an MVP

### Option 3: Separate cancellation service with event-driven coordination
- **Pros:** Fully decoupled; could support cancellation callbacks and notifications
- **Cons:** Over-engineering for MVP; adds message broker dependency; more failure modes; teaching value is lower

## Decision
**Option 2: Application-level cancellation flag with graceful agent completion.**

When a cancellation request is received:

1. The API validates the caller's role (loan_officer or senior_underwriter only) and the application state (must be non-terminal)
2. The `applications` table is updated: `status = 'CANCELLED'`, `cancellation_reason`, `cancelled_by`, `cancelled_at`, `prior_state_at_cancel`
3. The `LoanProcessingState.is_cancelled` flag is set on the LangGraph checkpoint (if a workflow is active)
4. An audit event is written: `APPLICATION_CANCELLED` with prior_state, reason, user_identity
5. If the workflow is currently executing (AGENTS_RUNNING), in-progress LLM calls are allowed to complete, but the supervisor checks `is_cancelled` before dispatching the next node and routes to END
6. If the workflow is paused (AWAITING_HUMAN_REVIEW, AWAITING_DOCUMENTS), the status update alone is sufficient -- no LangGraph resume is needed

The `reviewer` role cannot cancel applications. Reviewers observe and audit; they do not make operational decisions about application lifecycle. This follows the separation of concerns in the RBAC model.

## Consequences

### Positive
- Works within LangGraph's existing execution model (no forced termination)
- Clean audit trail -- the cancellation is a normal state transition with full context
- No risk of corrupted checkpoint state from interrupted execution
- Simple implementation -- a database update plus a flag check in the supervisor

### Negative
- Brief delay between cancellation request and workflow stop when agents are running
- One extra field on `LoanProcessingState` (is_cancelled) checked at each dispatch point
- Completed agent results from the in-progress step are recorded even though the application is cancelled (this is actually useful for audit purposes)

### Neutral
- CANCELLED is a terminal state alongside APPROVED and DENIED; no further state transitions are possible
- The cancellation reason is stored on the application record and in the audit event for dual accessibility
