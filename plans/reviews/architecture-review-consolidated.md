# Consolidated Review: Architecture

**Reviews consolidated:** architecture-review-code-reviewer.md, architecture-review-security-engineer.md, architecture-review-orchestrator.md
**Date:** 2026-02-13
**Verdicts:** Code Reviewer: REQUEST_CHANGES, Security Engineer: REQUEST_CHANGES, Orchestrator: APPROVE

## Summary

- Total findings across all reviews: 40
- De-duplicated findings: 30
- Reviewer disagreements: 2
- Breakdown: 7 Critical, 11 Warning, 8 Suggestion, 12 Positive (de-duplicated)

## Triage Required

### Critical (must fix before proceeding)

| # | Finding | Flagged By | Location | Suggested Resolution | Disposition |
|---|---------|-----------|----------|---------------------|-------------|
| C-1 | ER diagram references phantom `workflow_states` and `roles` entities with no DDL. Repeat finding from prior architecture review. | Code Reviewer | Section 4.1 | Replace ER overview with actual table relationships (no phantom entities). | **Fix** |
| C-2 | LangGraph `add_conditional_edges` with list of node names is unsupported API. Repeat finding from prior architecture review. | Code Reviewer, Orchestrator | Section 6.1 | Replace pseudocode with `Send()` API or separate `add_edge()` calls. Add note that pseudocode is conceptual if not using exact API. | **Fix** |
| C-3 | Application status enum diverges between architecture (`AGENTS_RUNNING`, `AGGREGATING_RESULTS`) and requirements (per-agent states like `CREDIT_ANALYSIS`, `RISK_ASSESSMENT`). Binding contract disagreement. | Code Reviewer | Section 4.2 vs. REQ-1.4A, REQ-1.16 | Update requirements to align with architecture's enum (`AGENTS_RUNNING` is more accurate for parallel execution). | **Fix** |
| C-4 | SSN encryption key management not specified. `borrower_ssn_encrypted` uses AES-256-GCM but no key storage, rotation, or access control defined. | Security Engineer | Section 4.2, Open Question 10 | Add "Encryption at Rest" subsection to Section 9: key in separate env var, production uses secrets manager. Dev key in `.env.example` with warning. | **Fix** |
| C-5 | PII in LangGraph checkpoint tables not addressed. Checkpoints persist full `LoanProcessingState` with PII. `app_readonly` has SELECT on all tables including checkpoints. | Security Engineer, Orchestrator | Section 4.4, ADR-0004, Section 4.3 | For MVP: document checkpoint tables as PII-containing, restrict `app_readonly` from SELECT on checkpoint tables. Note Phase 6 hardening. | **Fix** |
| C-6 | Prompt injection classifier is a single point of failure. Classifier prompt lists only basic patterns. 200ms latency target may incentivize weaker model. | Security Engineer | Section 9.2 | Augment classifier with sophisticated attack patterns, add Layer 0 regex pre-filter, specify classifier model explicitly, log all classifier decisions. | **Improvement** |
| C-7 | No rate limiting for authenticated users on LLM-invoking endpoints. 100 req/min per user allows unbounded LLM cost ($360-1800/hr via compromised key). | Security Engineer | Section 9.4 | Add per-user LLM cost caps, separate rate limits for expensive operations (document upload, application submission). | **Fix** |

### Warning (should fix)

| # | Finding | Flagged By | Location | Suggested Resolution | Disposition |
|---|---------|-----------|----------|---------------------|-------------|
| W-1 | SSN redaction code uses `***-**-****` but spec table says `***-**-1234` (preserve last 4). Phone has same issue. | Code Reviewer | Section 9.1 | Fix regex substitution to use lambda preserving last 4 digits. | **Fix** |
| W-2 | `datetime.utcnow()` deprecated in Python 3.12 (target runtime). Repeat finding. | Code Reviewer | Section 8.3 | Replace with `datetime.now(datetime.timezone.utc)`. | **Fix** |
| W-3 | Aggregate confidence weights undefined. REQ-2.20 says "weighted average" but no weights specified. Routing thresholds meaningless without formula. | Code Reviewer | Section 6.1 | Define weight table per agent and formula including failed-agent handling. | **Fix** |
| W-4 | RBAC hierarchy lets reviewer (compliance officer) create applications and approve loans. Conflates audit with operational function. | Code Reviewer, Security Engineer | Section 8.2 | Make reviewer non-hierarchical (read-all + admin, no operational permissions), or document as known simplification. | **Fix** |
| W-5 | ON DELETE CASCADE on documents/agent_results is dead code due to audit_events FK RESTRICT. Not documented as intentional. | Code Reviewer | Section 4.2 | Add DDL comment explaining applications cannot be deleted once audited. Remove DELETE from `app_user` on applications. | **Improvement** |
| W-6 | Sessions table lacks constraint for single/multi session semantics per API key. | Code Reviewer | Section 4.2 | Define intended behavior. If single-session, add partial unique index. If multi-session, document how `require_recent_auth` selects correct session. | **Improvement** |
| W-7 | Document resubmission cycle does not explicitly state agents see merged data. `document_results` append behavior unspecified. | Orchestrator | Section 5.4 | Add clarifying sentence: document processing appends to `state.document_results`, downstream agents see complete list across all workflow runs. | **Fix** |
| W-8 | TypeScript types manually mirrored from Pydantic schemas is a drift risk with ~30 endpoints. | Orchestrator | Section 2 | Recommend CI step generating TS types from OpenAPI spec, or manual verification step in PR checklist. | **Improvement** |
| W-9 | Redis failure degrades rate limiting to per-instance in-memory counters. Lost on restart, exploitable. | Security Engineer | Section 10, Section 9.4 | Apply stricter fallback limits when Redis unavailable. Return 503 for public tier. Log warnings for authenticated tier. | **Improvement** |
| W-10 | Session fixation: no session ID regeneration when transitioning from public to authenticated. | Security Engineer | Section 8.3 | Regenerate session ID on auth transition (new row, migrate state, invalidate old). | **Fix** |
| W-11 | Document upload validation vulnerable to polyglot files. No embedded file/JavaScript/zip bomb detection in PDFs. | Security Engineer | Section 9.3 | Add polyglot detection, PDF embedded content inspection, decompression limits. Note virus scanning as production requirement. | **Defer** |

### Reviewer Disagreements

| # | Issue | Location | Reviewer A | Reviewer B | Disposition |
|---|-------|----------|-----------|-----------|-------------|
| D-1 | Severity of LangGraph fan-out pseudocode issue | Section 6.1 | Code Reviewer: Critical (unsupported API, won't compile) | Orchestrator: Warning (may mislead implementers) | **Resolved as Critical (Fix)** -- Code Reviewer is correct; pseudocode that won't compile is Critical |
| D-2 | Severity of checkpoint PII exposure | Section 4.4 | Security Engineer: Critical (regulatory/data leakage risk) | Orchestrator: Warning (acceptable for MVP if documented) | **Resolved as Critical (Fix)** -- apply Security Engineer's lighter recommendation: document + restrict `app_readonly` |

### Suggestions (improve if approved)

| # | Finding | Flagged By | Location | Suggested Resolution | Disposition |
|---|---------|-----------|----------|---------------------|-------------|
| S-1 | API key lookup by bcrypt is O(n) per role. `key_prefix` column exists but not used as primary lookup path. | Orchestrator | Section 8.1 | Update to describe prefix-based lookup as primary path (parse prefix, query by role + prefix, verify single result). | **Improvement** |
| S-2 | No database reset/reseed workflow documented for teaching quickstart. | Orchestrator | Section 13.1 | Add note about expected `make reset` command (drop tables, re-run migrations, reseed). | **Improvement** |
| S-3 | Phone number redaction code masks all digits vs. spec's last-4 preservation. | Code Reviewer | Section 9.1 | Apply lambda substitution matching SSN fix (W-1). | **Improvement** |
| S-4 | `security_events` table lacks its own immutability protection. Attacker with `app_user` can delete tamper-attempt evidence. | Code Reviewer | Section 4.2, ADR-0007 | Make `security_events` append-only for `app_user` (INSERT + SELECT only). | **Improvement** |
| S-5 | Seed data should use fixed UUIDs for deterministic credit bureau mock outcomes. | Code Reviewer | Section 15 | Use hardcoded UUIDs, document UUID-to-score-to-outcome mapping. | **Improvement** |
| S-6 | Knowledge base document upload lacks content validation (file type, size, scanning). | Security Engineer | Section 7.2 | Apply same validation as document uploads. Add audit event. | **Improvement** |
| S-7 | Add threshold change re-authentication to audit events. Confirm `THRESHOLD_CHANGED` in CHECK constraint. | Security Engineer | Section 8.3, Section 4.2 | Add `details.required_reauth` boolean to threshold change audit payload. | **Defer** |
| S-8 | Specify TLS configuration for production deployments (OpenShift Route, HSTS, HTTP->HTTPS redirect). | Security Engineer | Section 12.2 | Add TLS subsection to production deployment. | **Defer** |

### Positive (no action needed)

- ADRs 0006-0008 are exemplary: thorough structure, direct requirement traceability, mature trade-off analysis -- Code Reviewer
- Cancellation design (Section 5.3) is comprehensive with full API contract mapping to REQ-1.4A -- Code Reviewer
- Security events table creates clean forensic trail with trigger-before-exception pattern -- Code Reviewer
- Input validation bounds table (Section 9.5) is concrete and comprehensive -- Code Reviewer
- Interface stability guarantees table (Section 14) enables confident phased development -- Code Reviewer, Orchestrator
- Document extraction schemas (Section 6.5) are directly implementable with per-field confidence -- Code Reviewer
- Complete state machine with all transitions documented and REQ traceability -- Orchestrator
- Correct REQ numbering throughout all 15 sections despite significant renumbering -- Orchestrator
- Comprehensive PII field enumeration table matching REQ-1.19A exactly -- Orchestrator
- Defense-in-depth audit trail immutability (INSERT-only role + triggers + gap detection) -- Security Engineer
- PII redaction from Phase 1 with shared PIIRedactionService -- Security Engineer
- Rate limiting with three levels of granularity (per-session, per-endpoint, global) -- Security Engineer
