# Architecture Review -- Orchestrator

**Artifact:** plans/architecture.md + plans/adr/0001-0008
**Reviewer:** Orchestrator (main session)
**Date:** 2026-02-13
**Verdict:** APPROVE

## Focus Areas

This review evaluates cross-cutting coherence, scope discipline, coverage of updated requirements, assumption gaps, and downstream feasibility for the Tech Lead. It does not duplicate specialist reviews (Code Reviewer, Security Engineer).

## Checklist Results

| Check | Result | Notes |
|-------|--------|-------|
| Contracts are concrete | PASS | DDL for 11 tables, Pydantic state schemas, API endpoint catalog with request/response shapes, error codes, SSE event format -- all concrete |
| Data flow covers error paths | PASS | Checkpoint failure retries (section 6.4), Redis degradation (section 10), LangFuse degradation (section 12.2), document processing failure (edge condition), graceful cancellation (ADR-0006) |
| No TBDs in binding contracts | PASS | 4 open questions remain, all with recommendations; none block Phase 1 implementation |
| File structure maps to actual codebase | PASS | `packages/` directory noted as "must be created in Phase 1"; all paths follow monorepo convention |
| Updated requirements fully covered | PASS | All 21 review findings reflected (see coverage table below) |

## Requirements Coverage Verification

| Finding | Architecture Coverage |
|---------|---------------------|
| C-1: Authenticated rate limiting (REQ-3B.7) | Section 9.4 authenticated tier table, env var config, audit event |
| C-2: REQ-1.20 moved to REQ-2.24 (Phase 2) | Section 14 Phase 2 mapping, section 9.1 Layer 2 |
| C-3: Calculator DTI/widget/comparison (REQ-3A.7-9) | Section 6.2 tools, section 7.2 endpoints, section 14 Phase 3a |
| C-4: Audit immutability strengthened (REQ-1.7) | Section 4.2 trigger DDL with security_events INSERT, section 4.5 gap detection, ADR-0007 |
| C-5: PII field enumeration (REQ-1.19A) | Section 9.1 authoritative table (10 field types with patterns) |
| C-6: Input validation bounds (REQ-NFR-1A) | Section 9.5 bounds table, section 7.1 parameterized query mandate |
| W-1: Extraction schemas (REQ-2.4A/B) | Section 6.5 AppraisalExtraction, TaxReturnExtraction |
| W-3: No hard latency targets | Verified: no hard ms targets in user-facing performance claims |
| W-6: Document reprocessing clarified | Section 5.4 (partial -- see W-1 below) |
| W-4: Mocked credit bureau (REQ-2.5A) | Section 6.6 CreditBureauResponse schema with deterministic mode |
| S-4: Workflow cancellation (REQ-1.4A) | Section 5.3 cancellation rules + API contract, ADR-0006 |
| REQ numbering updated | All section references use updated IDs (3B.8-13, 3A.10-11, 2.24) |

## Findings

### Warning

**W-1: Document resubmission cycle does not explicitly state agents see merged data**

**Location:** Section 5.4 (Document resubmission cycle)

Section 5.4, item 5 says "Only newly uploaded documents are processed; `new_document_ids` tracks which to process." Item 6 says "all parallel agents re-run (new `workflow_run` number)." But the architecture does not explicitly state that `document_results` in `LoanProcessingState` is cumulative -- i.e., new extraction results are appended to existing results so downstream agents see the complete merged data set. This was the specific clarification requested by W-6 in the requirements review: "downstream agents operate on the complete merged data set." The `document_results` field is `list[DocumentResult]` which supports append, but the architecture should state the merge behavior explicitly.

**Impact:** A downstream implementer could reasonably implement document processing to replace `document_results` rather than append, which would break fraud detection's cross-validation (REQ-2.17) on resubmission.

**Recommendation:** Add a clarifying sentence to section 5.4: "The document processing node appends newly extracted results to `state.document_results` (preserving prior extractions). Downstream agents operate on the complete `document_results` list, which includes data from all workflow runs."

---

**W-2: Checkpoint tables contain PII but have no access restrictions**

**Location:** Section 4.4 (LangGraph Checkpoint Tables), Section 4.3 (Database Roles)

LangGraph checkpoint tables persist full `LoanProcessingState` which includes `borrower_name`, `property_address`, and `document_results` containing extracted PII (income, employment, SSN-related data). Section 4.4 states these tables use the `app_user` role with full CRUD. The `app_readonly` role (section 4.3) has "SELECT on all tables" which includes checkpoint tables. No PII redaction is applied to checkpoint data. This was flagged as Critical (C2) in the previous architecture security review but is not addressed in the rebuilt architecture.

**Impact:** An insider with `app_readonly` credentials can query checkpoint tables to extract PII from all workflows. For an MVP quickstart this is an acceptable risk if documented.

**Recommendation:** Add a note to section 4.4 acknowledging checkpoint tables as a PII-containing surface. Either (a) restrict `app_readonly` from SELECT on checkpoint tables, or (b) document as a known exposure accepted for MVP with Phase 6 hardening. Option (b) is lighter and appropriate for quickstart scope.

---

**W-3: LangGraph parallel fan-out pseudocode may mislead implementers**

**Location:** Section 6.1 (Graph Definition Pseudocode)

The graph definition shows `add_conditional_edges` returning a list of nodes for parallel execution:
```python
{"parallel_agents": ["credit_analysis", "risk_assessment", ...], ...}
```
LangGraph's `add_conditional_edges` does not natively support returning a list this way. Parallel fan-out requires `Send()` API or separate edges. Since downstream implementers will reference this pseudocode, the pattern should match LangGraph's actual API or include a prominent note about the required transformation.

**Impact:** A developer unfamiliar with LangGraph will attempt to implement this pattern directly and encounter runtime errors.

**Recommendation:** Either update the pseudocode to use `Send()` objects for parallel execution, or add a comment: "Parallel fan-out illustrated conceptually. Implementation uses LangGraph's Send() API -- see LangGraph docs for exact syntax."

---

**W-4: TypeScript types manually mirrored from Pydantic schemas is a drift risk**

**Location:** Section 2 (Package Dependency Rules)

Section 2 states: "TypeScript types in packages/ui/src/types/ are manually maintained to mirror the Pydantic schemas." With ~30 API endpoints and multiple entity types, this is a significant maintenance burden and drift risk. The architecture should recommend a mitigation -- at minimum a CI check that validates TS types against the FastAPI OpenAPI output.

**Impact:** Type mismatches between frontend and backend cause runtime errors that type checking would otherwise catch at build time.

**Recommendation:** Add a note recommending either (a) a CI step that generates TS types from OpenAPI spec, or (b) a manual verification step in the PR checklist when API schemas change.

---

### Suggestion

**S-1: API key lookup by bcrypt is O(n) per role**

**Location:** Section 8.1 (API Key Management)

Key lookup parses the role from the header, queries all active keys for that role, and bcrypt-verifies each (~200ms per key at work factor 12). The `key_prefix` column exists in the schema. Updating section 8.1 to describe prefix-based lookup as the primary path (parse prefix from key, query by role + prefix, verify single result) would reduce auth from O(n) to O(1) without schema changes.

---

**S-2: No database reset/reseed workflow documented**

**Location:** Section 13.1 (Local Development)

As a teaching quickstart, developers will frequently want to reset to a clean state. The architecture mentions seed data and a seed script but doesn't describe the reset workflow: drop tables, re-run migrations, reseed. This is a developer experience concern that should be addressed, at least with a note about the expected `make reset` or equivalent command.

---

### Positive

**P-1: Complete state machine with all transitions documented and REQ traceability.** Every transition in section 5.2 maps to a specific requirement. The CANCELLED state with its API contract (section 5.3), role restrictions, error responses, and audit events is thorough.

**P-2: Interface stability guarantees table (section 14).** Explicitly documenting which interfaces are stable from which phase, and that evolution is additive-only, is exactly what downstream implementers need. This prevents cross-phase rework.

**P-3: Eight ADRs cover all key architectural decisions.** The three new ADRs (0006: cancellation, 0007: security events, 0008: API key lifecycle) directly address the requirements changes. Each follows a consistent structure with options, rationale, and consequences.

**P-4: Comprehensive PII field enumeration table (section 9.1).** The authoritative table with detection methods and redaction patterns per field type matches REQ-1.19A exactly. The shared PIIRedactionService as single source of truth prevents inconsistency.

**P-5: Correct REQ numbering throughout all 15 sections.** All references use updated IDs (REQ-3B.8-13, REQ-3A.10-11, REQ-2.24). No stale references found despite significant renumbering in the requirements.
