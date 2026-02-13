# Requirements Review -- Architect

**Artifact:** plans/requirements.md
**Reviewer:** Architect
**Date:** 2026-02-13
**Verdict:** REQUEST_CHANGES

## Summary

The requirements document is well-structured and thorough. It faithfully decomposes the product plan into testable user stories with Given/When/Then acceptance criteria for every requirement. Phase alignment is largely correct and requirement traceability to the product plan is strong. However, there are several gaps, contradictions, and feasibility concerns that need to be addressed before this document can serve as the authoritative input for downstream technical design and implementation work.

---

## Findings

### Critical

#### C1: Authenticated user rate limiting is missing from requirements

**Location:** Phase 3b (Rate Limiting), REQ-3B.3 through REQ-3B.6

**Description:** The product plan explicitly includes "rate limiting for authenticated users with per-user and per-role limits to prevent abuse from compromised accounts" as part of the P1 "Public access tier with rate limiting" feature. The product plan NFRs also state "authenticated users subject to per-user and per-role limits." REQ-3B.5 AC5 mentions that authenticated users are NOT subject to the global limit and references "per-user and per-role limits" -- but no requirement defines what those limits are, how they are enforced, or what the limits should be.

This is a completeness gap for a P1 feature that has security implications. Without per-user rate limiting, a compromised API key could be used to drain LLM budget.

**Recommended fix:** Add a new requirement (e.g., REQ-3B.6a or renumber) that defines per-user and per-role rate limits for authenticated users. Include acceptance criteria for: per-user request limits (e.g., per hour), per-role differentiation (reviewer vs. loan_officer), and what happens when limits are exceeded (429 response).

---

#### C2: REQ-1.20 (PII redaction for observability) is assigned to Phase 1 but architecture places it in Phase 2

**Location:** REQ-1.20, Phase 1 section

**Description:** REQ-1.20 "Apply PII redaction to observability traces" is placed in Phase 1 under the PII Protection feature. However, the architecture document (Section 9.1) explicitly defines the PII redaction pipeline as three layers with specific phase assignments: Layer 1 (logs) in Phase 1, Layer 2 (LLM observability traces) in Phase 2, and Layer 3 (errors) in Phase 1. The product plan also places PII protection for "LLM calls and observability" in Phase 2.

This creates a contradiction. Phase 1 uses stub agents that make no real LLM calls, so there are no observability traces to redact in Phase 1. The architecture's phasing is correct -- this requirement should be in Phase 2.

**Recommended fix:** Move REQ-1.20 from Phase 1 to Phase 2. In Phase 1, PII redaction scope should be limited to application logs (REQ-1.19) and error messages (which is covered implicitly in REQ-1.19 AC3). Optionally, add a note to REQ-1.19 clarifying that observability trace redaction follows in Phase 2.

---

#### C3: DTI preview and standalone comparison mode missing from mortgage calculator requirements

**Location:** Phase 3a, REQ-3A.3 through REQ-3A.6

**Description:** The product plan explicitly lists the mortgage calculator as including "DTI preview, affordability estimate, amortization schedule, comparison mode (side-by-side scenarios), and auto-populated current rates from external data feeds; available as both a standalone UI widget and a tool the intake agent can invoke."

The requirements cover monthly payment, total interest, amortization, and affordability. However:

1. **DTI preview** is not covered as a standalone calculator feature. REQ-3A.6 (affordability) touches DTI tangentially but does not provide a "DTI preview" where a user enters their income and debts to see their DTI ratio and how it compares to lending thresholds.
2. **Comparison mode** (side-by-side scenarios) is only covered when the intake agent invokes the calculator (REQ-3A.2 AC4). There is no requirement for the standalone calculator UI widget to support comparison mode.
3. **Standalone UI widget** is not explicitly required. The calculator appears only as API endpoints invoked by the intake agent. The product plan specifies it should be "available as both a standalone UI widget and a tool the intake agent can invoke."

These are P1 features that are missing requirements.

**Recommended fix:** Add a requirement for DTI preview as a calculator feature (user inputs income and debts, sees DTI ratio with color-coded threshold indicators). Add a requirement for the standalone calculator UI widget at a dedicated route (e.g., /calculator). Add acceptance criteria for comparison mode in the standalone widget (not just via the intake agent).

---

### Warning

#### W1: REQ-1.7 AC3 claims triggers block UPDATE/DELETE "even for admin users" -- technically infeasible without superuser restrictions

**Location:** REQ-1.7 AC3

**Description:** The acceptance criterion states "the database raises an exception and blocks the operation (even for admin users)." In PostgreSQL, a superuser can disable triggers (`SET session_replication_role = replica;` or `ALTER TABLE ... DISABLE TRIGGER ALL`). A database trigger alone cannot prevent a superuser from modifying data.

The architecture document (ADR-0003) correctly identifies the three-layer approach: INSERT-only role, triggers, and sequence gaps. It acknowledges that the trigger is a defense-in-depth measure, not an absolute guarantee against superusers.

The acceptance criterion as written is not fully achievable and sets an unrealistic expectation.

**Recommended fix:** Reword AC3 to: "when an UPDATE or DELETE operation is attempted on the audit_events table using the application's database roles (app_user, audit_writer), then the database raises an exception and blocks the operation." Add a note that superuser access is controlled via operational procedures, not application-level enforcement. This aligns with the architecture's defense-in-depth approach.

---

#### W2: REQ-1.2 and REQ-1.5 overlap significantly -- redundant requirements

**Location:** REQ-1.2 (Persist workflow state across service restarts), REQ-1.5 (Checkpoint workflow at each state transition)

**Description:** REQ-1.2 covers workflow state persistence and resume-after-restart behavior. REQ-1.5 covers checkpointing at each state transition. These overlap substantially:
- REQ-1.2 AC1 (state persisted on change) duplicates REQ-1.5 AC1 (checkpoint at every transition)
- REQ-1.2 AC2 (resume from last checkpoint) duplicates REQ-1.5 AC3 (resume from highest sequence number)
- Both address the same underlying capability (LangGraph PostgresSaver checkpointing)

Downstream agents (Tech Lead, implementers) will face ambiguity about which requirement governs specific behaviors.

**Recommended fix:** Consolidate into a single requirement or clearly delineate scope. REQ-1.2 should focus on the operational behavior (resume after restart, no data loss, idempotent retry) while REQ-1.5 should focus on the checkpointing mechanism (what is stored, how it is stored, error handling). Remove duplicated acceptance criteria.

---

#### W3: REQ-3B.9 AC5 specifies a hard latency target (< 200ms) that contradicts product plan NFR philosophy

**Location:** REQ-3B.9 AC5

**Description:** The product plan explicitly frames NFRs as user-facing expectations (e.g., "feels responsive"), not implementation targets. REQ-3B.9 AC5 specifies "the classifier uses a lightweight model to minimize latency (< 200ms overhead)." This is an implementation target, not a user-facing expectation.

Similarly, REQ-3B.11 AC5 specifies "overhead is kept below 50ms." And REQ-3B.1 AC3 specifies "< 100ms" for mock responses.

These hard latency numbers are design decisions that belong to the Tech Lead and architecture, not requirements. The requirement should express the user-facing need: "the injection classifier adds negligible perceived latency to the chat experience."

**Recommended fix:** Replace hard latency targets in requirements with user-facing phrasing. For example: "the classifier completes quickly enough that users do not perceive additional delay." Let the Technical Design Document define concrete latency budgets.

---

#### W4: No requirement for the mocked credit bureau data service

**Location:** Phase 2

**Description:** The product plan (Mocked vs. Real Services table) explicitly lists the Credit Bureau API as a mocked service: "Realistic credit report data with randomized scores, payment history patterns, and derogatory marks." REQ-2.6 references "mocked credit report data" but there is no requirement defining the mock service itself -- what fields it returns, how it generates data, whether it is deterministic for testing, or how it interfaces with the credit agent.

The same gap exists for the mocked Employment Verification service.

Without a requirement for the mock service, implementers will have to invent the mock contract, which may not produce the diverse data needed to exercise all credit analysis paths.

**Recommended fix:** Add a requirement (e.g., REQ-2.6a) for the mocked credit bureau service defining: the response schema (credit_score, payment_history array, derogatory_marks array, credit_utilization, credit_age), deterministic mode for testing (same application_id produces same mock data), and realistic variation (scores from 550-800, various derogatory mark combinations).

---

#### W5: Phase 6 has only one requirement (REQ-6.1) -- significantly under-specified compared to product plan

**Location:** Phase 6

**Description:** The product plan lists five features for Phase 6: performance optimization, accessibility audit, additional security hardening, real property data API integration, and local model support exploration. The requirements document acknowledges Phase 6 is "intentionally minimal" but only includes REQ-6.1 (performance optimization). The other four features have no requirements at all.

While Phase 6 is post-MVP and the document states lighter coverage, having zero requirements for four of five features means downstream agents have nothing to work from for those features.

**Recommended fix:** Add at least stub requirements (1-2 acceptance criteria each) for accessibility audit, security hardening, real API integration, and local model exploration. These can be brief since they are post-MVP, but they should exist to maintain traceability.

---

#### W6: REQ-2.23 AC3 states "only newly uploaded documents are processed" -- may conflict with fraud detection needs

**Location:** REQ-2.23 AC3

**Description:** When a workflow resumes after document resubmission, REQ-2.23 AC3 says "only the newly uploaded documents are processed (previously processed documents are not re-processed)." However, REQ-2.23 AC4 says "agents execute again with the updated document data (credit, risk, compliance, fraud agents re-run)."

This creates an ambiguity: if only new documents are processed by the document processing agent but fraud, risk, and credit agents re-run, do those agents see the combined data (old + new extractions) or only the new extractions? The fraud detection agent (REQ-2.17, REQ-2.18) specifically cross-validates across multiple documents. If it only sees newly extracted data, it cannot perform cross-validation.

**Recommended fix:** Clarify that the document processing agent processes only new documents, but the resulting extracted data is merged with previously extracted data. Downstream agents (credit, risk, compliance, fraud) operate on the complete merged data set.

---

### Suggestion

#### S1: Consider adding a requirement for API key provisioning and initial setup

**Location:** REQ-1.10

**Description:** REQ-1.10 covers authentication mechanics (header format, validation, production mode checks) and key rotation. But there is no requirement for how API keys are initially provisioned. The developer quickstart flow (Alex, P1) needs to understand: How are default API keys created during `make setup`? How does a developer get their first working key? Are default keys seeded in the database or configured in environment variables?

This is critical for the 30-minute setup experience. Without it, the developer flow has a gap between "services are running" and "I can make an authenticated API call."

**Recommended fix:** Add acceptance criteria to REQ-1.10 (or create REQ-1.10a) covering: default API keys are seeded during setup for all three roles, default keys are documented in the README, and the developer can make authenticated requests immediately after setup.

---

#### S2: REQ-1.12 AC2 references agents that do not exist in Phase 1

**Location:** REQ-1.12 AC2

**Description:** REQ-1.12 AC2 states "the response includes summaries from each completed agent (document, credit, risk, compliance, fraud) with confidence scores." This is Phase 1 where only stub agents exist. The acceptance criterion should clarify that in Phase 1 the response includes stub/mock agent summaries, and in Phase 2+ it includes real agent summaries.

This is a minor testability concern -- a test written against this AC in Phase 1 would fail because the listed agents do not produce real summaries yet.

**Recommended fix:** Add a note or qualifier: "In Phase 1, agent summaries are stub values. In Phase 2+, summaries reflect actual agent analysis."

---

#### S3: Open questions in the requirements duplicate the product plan open questions

**Location:** Open Questions section

**Description:** All seven open questions in the requirements document are direct passthroughs from the product plan. The requirements analysis phase should either resolve these questions (by making reasonable defaults explicit in acceptance criteria) or identify new questions discovered during decomposition.

Several of these could be resolved with defaults: confidence threshold defaults are already specified in the requirements (0.85, 0.50), fraud sensitivity default is specified as MEDIUM in REQ-4.4, and cost cap default is specified as $0.50 in REQ-3B.6.

**Recommended fix:** For questions that already have defaults embedded in the requirements, mark them as resolved. Reserve the open questions section for genuinely unresolved items.

---

#### S4: Consider a requirement for workflow cancellation

**Location:** Phase 1 workflow requirements

**Description:** The product plan mentions "CANCELLED" as a terminal workflow state, and the architecture defines it in the state machine. However, no requirement covers how an application is cancelled. There is no user story for a loan officer cancelling an in-progress application, no acceptance criteria for what happens to a workflow mid-processing, and no audit trail requirement for cancellation events.

**Recommended fix:** Add a requirement for application cancellation covering: who can cancel (roles), what happens to in-progress workflows, and the audit trail entry for cancellation.

---

### Positive

#### P1: Thorough and consistent audit trail requirements across all agents

Every agent in the system (document, credit, risk, compliance, fraud) has a dedicated audit trail recording requirement (REQ-2.5, REQ-2.8, REQ-2.12, REQ-2.16, REQ-2.19). Each follows a consistent pattern: event_type, agent_name, confidence_score, reasoning, and timestamps. This consistency will make implementation straightforward -- the Tech Lead can define a single audit event interface that all agents conform to. It also directly supports the compliance persona (David, P3) and the product plan's "compliance-first" goal.

---

#### P2: Acceptance criteria are genuinely machine-verifiable

Nearly all acceptance criteria follow a strict Given/When/Then format with concrete values (specific HTTP status codes, specific error messages, specific field names, specific threshold values). This means test engineers can write tests directly from the requirements without ambiguity. Examples: REQ-1.11 AC3 ("API returns 400 Bad Request with message 'Loan amount cannot exceed property value'"), REQ-1.9 AC2 ("API returns 403 Forbidden with message 'Insufficient permissions: LOW confidence reviews require senior_underwriter role'"). This is significantly better than vague acceptance criteria.

---

#### P3: Phase alignment is strong for the core workflow

Phase 1 requirements correctly focus on the orchestration skeleton (stub agents, checkpointing, audit trail, RBAC, CRUD, basic UI) without pulling in any AI-dependent functionality. Phase 2 requirements correctly introduce the real agents and their analysis logic. This clean separation means Phase 1 can be built and validated without any LLM API keys configured, which is excellent for the developer quickstart experience.

---

#### P4: Security requirements are embedded in functional requirements, not isolated

Rather than treating security as an afterthought NFR section, security concerns are woven directly into functional requirements. REQ-1.11 includes SSN encryption and PII log redaction. REQ-1.14 includes magic number validation and file size limits. REQ-1.10 includes production mode key detection. This "security-by-default" approach means implementers cannot accidentally skip security requirements by treating them as separate, optional concerns.

---

#### P5: Cyclic workflow (document resubmission) is fully specified

REQ-2.22 and REQ-2.23 together define the complete human-in-the-loop cycle including the document resubmission path. This is one of the most complex workflow patterns in the system and getting it right in requirements prevents significant rework during implementation. The acceptance criteria cover the state transitions, the selective reprocessing of new documents, and the independence of the new routing decision from the prior decision.

---

## Traceability Summary

| Product Plan Feature (P0) | Requirements Coverage | Gaps |
|---|---|---|
| Supervisor-worker orchestration | REQ-1.1, REQ-1.3, REQ-2.20, REQ-2.21 | Complete |
| Document processing with vision | REQ-2.1 through REQ-2.5 | Complete |
| Credit analysis | REQ-2.6 through REQ-2.8 | Mock service undefined (W4) |
| Risk assessment | REQ-2.9 through REQ-2.12 | Complete |
| Compliance checking with RAG | REQ-2.13 through REQ-2.16 | Complete |
| Persistent checkpointing | REQ-1.2, REQ-1.5 | Overlap (W2) |
| Immutable audit trail | REQ-1.6, REQ-1.7, REQ-1.8 | AC wording issue (W1) |
| Confidence-based routing | REQ-1.3 | Complete |
| RBAC (three roles) | REQ-1.9 | Complete |
| API key authentication | REQ-1.10 | Key provisioning unclear (S1) |
| Application CRUD | REQ-1.11, REQ-1.12, REQ-1.13 | Complete |
| Document upload/storage | REQ-1.14, REQ-1.15 | Complete |
| Application detail UI | REQ-1.16 | Complete |
| Review queue UI | REQ-1.17 | Complete |
| Agent conflict escalation | REQ-2.21 | Complete |
| Parallel agent execution | REQ-2.20 | Complete |
| Seed data | REQ-1.18 | Complete |
| Basic fraud detection | REQ-2.17, REQ-2.18, REQ-2.19 | Complete |
| PII protection | REQ-1.19, REQ-1.20 | Phase misalignment (C2) |
| Human-in-the-loop | REQ-1.4, REQ-2.22, REQ-2.23 | Complete |

| Product Plan Feature (P1) | Requirements Coverage | Gaps |
|---|---|---|
| Advanced fraud detection | REQ-4.1 through REQ-4.4 | Complete |
| Denial coaching | REQ-4.5, REQ-4.6 | Complete |
| Intake agent | REQ-3A.1, REQ-3A.2 | Complete |
| Mortgage calculator | REQ-3A.3 through REQ-3A.6 | DTI preview, comparison mode, standalone widget missing (C3) |
| Economic data integration | REQ-3A.7, REQ-3A.8 | Complete |
| Property data integration | REQ-3B.1, REQ-3B.2 | Complete |
| Public access with rate limiting | REQ-3B.3 through REQ-3B.6 | Authenticated rate limits missing (C1) |
| Streaming chat | REQ-3B.7 | Complete |
| Sentiment analysis | REQ-3B.8 | Complete |
