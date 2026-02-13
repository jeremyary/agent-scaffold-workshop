# Consolidated Review: Requirements

**Reviews consolidated:** requirements-review-architect.md, requirements-review-security-engineer.md, requirements-review-orchestrator.md
**Date:** 2026-02-13
**Verdicts:** Architect: REQUEST_CHANGES, Security Engineer: REQUEST_CHANGES, Orchestrator: APPROVE

## Summary

- Total findings across all reviews: 38
- De-duplicated findings: 26
- Reviewer disagreements: 2
- Breakdown: 6 Critical, 11 Warning, 9 Suggestion, 12 Positive (de-duplicated)

## Triage Required

### Critical (must fix before proceeding)

| # | Finding | Flagged By | Location | Suggested Resolution | Disposition |
|---|---------|-----------|----------|---------------------|-------------|
| C-1 | Authenticated user rate limiting missing. Product plan requires per-user/per-role limits for authenticated users; no requirement defines these limits. | Architect, Orchestrator | REQ-3B.3-3B.6 | Add new requirement defining per-user and per-role rate limits, 429 response, and configuration. | **Fix** |
| C-2 | REQ-1.20 (observability PII redaction) in Phase 1 but depends on LangFuse (Phase 2/5). Phase 1 has stub agents with no LLM calls -- nothing to redact. Product plan places this in Phase 2. | Architect, Orchestrator | REQ-1.20 | Move REQ-1.20 to Phase 2. Phase 1 PII scope limited to logs (REQ-1.19). | **Fix** |
| C-3 | Mortgage calculator missing DTI preview, standalone UI widget, and standalone comparison mode. Product plan explicitly lists all three as P1 features. | Architect, Orchestrator | REQ-3A.3-3A.6 | Add requirements for DTI preview, standalone widget at /calculator, and comparison mode in widget. | **Fix** |
| C-4 | Audit trail immutability underspecified. REQ-1.7 AC3 claims triggers block "even admin users" (infeasible for superusers). Missing: trigger attempt logging, automated gap detection, read permissions. | Architect, Security Engineer | REQ-1.7 | Reword AC3 to scope to application roles. Add ACs for trigger attempt logging, automated hourly gap detection with alerting, and role-based read permissions. | **Fix** |
| C-5 | PII field enumeration missing. Requirements say "redact PII" but don't enumerate which fields are PII or specify redaction patterns per field type. | Security Engineer | REQ-1.19, REQ-1.20 | Add requirement listing all PII fields (SSN, names, DOB, addresses, bank accounts, etc.) with redaction pattern for each. | **Fix** |
| C-6 | Input validation lacks specific bounds. REQ-NFR-1 says "validate against types, formats, and ranges" but defines no ranges. No max loan amount, no interest rate range, no SSA-invalid SSN rejection, no parameterized query requirement. | Security Engineer | REQ-NFR-1 | Add REQ-NFR-1A with validation bounds table and explicit parameterized query mandate. | **Fix** |

### Warning (should fix)

| # | Finding | Flagged By | Location | Suggested Resolution | Disposition |
|---|---------|-----------|----------|---------------------|-------------|
| W-1 | No extraction schema for tax returns or appraisals. REQ-2.1 classifies these types, REQ-2.10 needs appraised value for LTV, REQ-2.17 needs tax return income. No extraction requirements exist. | Orchestrator | REQ-2.1-2.4 | Add extraction requirements for appraisals (appraised_value, address, date) and tax returns (income, tax_year, filing_status). | **Fix** |
| W-2 | REQ-1.2 and REQ-1.5 overlap significantly. Both cover checkpointing and resume-after-restart with duplicated ACs. | Architect | REQ-1.2, REQ-1.5 | Delineate: REQ-1.2 = operational behavior (resume, no data loss); REQ-1.5 = mechanism (what/how stored, error handling). Remove duplicated ACs. | **Improvement** |
| W-3 | Hard latency targets in requirements contradict product plan NFR philosophy. REQ-3B.9 AC5 (<200ms), REQ-3B.11 AC5 (<50ms), REQ-3B.1 AC3 (<100ms) are design decisions, not user-facing needs. | Architect | REQ-3B.9, REQ-3B.11, REQ-3B.1 | Replace with user-facing phrasing ("negligible perceived latency"). Let TD define latency budgets. | **Fix** |
| W-4 | No requirement for mocked credit bureau service. Product plan lists it as a mocked service with specific expectations. Implementers must invent the contract. | Architect | Phase 2 | Add requirement defining mock response schema, deterministic mode, and realistic variation. | **Improvement** |
| W-5 | Phase 6 has 1 of 5 product plan features covered. Only REQ-6.1 (performance); missing accessibility, security hardening, real API integration, local model exploration. | Architect | Phase 6 | Add stub requirements (1-2 ACs each) for remaining four features. | **Defer** |
| W-6 | REQ-2.23 AC3 ambiguous on document reprocessing. "Only new documents processed" but downstream agents re-run -- unclear if they see combined data or only new extractions. | Architect | REQ-2.23 | Clarify: doc processing agent handles new docs only; extracted data merged with prior extractions; downstream agents see complete merged set. | **Fix** |
| W-7 | API key rotation underspecified. No key generation method, no hashing requirement, no rotation audit event, no re-authentication for rotation. | Security Engineer | REQ-1.10 | Add ACs for bcrypt key hashing, 256-bit entropy generation, rotation audit events, and re-auth requirement. | **Improvement** |
| W-8 | Prompt injection defenses lack testing requirements. No specific test cases, no false positive rate target, no classifier model selection. | Security Engineer | REQ-3B.9-3B.11 | Add REQ-3B.12 for prompt injection test suite with OWASP LLM Top 10 cases and <2% false positive target. | **Improvement** |
| W-9 | Adverse action notice lacks ECOA compliance verification. No delivery method, no timing requirement (30-day ECOA deadline), no content checklist. | Security Engineer | REQ-2.14 | Add ACs for delivery method, 24-hour queue, and ECOA required elements. | **Improvement** |
| W-10 | Document upload lacks virus scanning requirement. Product plan notes it as production requirement. Not specified even as deferred item. | Security Engineer | REQ-1.14 | Add deferred requirement for virus scanning (ClamAV). Note Phase 6 deferral. | **Defer** |
| W-11 | Rate limiting lacks IP-based limits. Attackers can bypass session limits by creating many sessions from one IP. | Security Engineer | REQ-3B.3-3B.6 | Add IP-based rate limit requirement (e.g., 100 req/hour per IP). | **Defer** |

### Reviewer Disagreements

| # | Issue | Location | Reviewer A | Reviewer B | Disposition |
|---|-------|----------|-----------|-----------|-------------|
| D-1 | Severity of authenticated rate limiting gap | REQ-3B.3-3B.6 | Architect: Critical (completeness gap for P1 feature with security implications) | Orchestrator: Warning (coverage gap, not blocking) | **Resolved as Critical (Fix)** |
| D-2 | Severity of audit trail immutability gaps | REQ-1.7 | Security Engineer: Critical (incomplete enforcement weakens regulatory compliance) | Architect: Warning (AC wording issue, infeasible claim about superusers) | **Resolved as Critical (Fix)** |

### Suggestions (improve if approved)

| # | Finding | Flagged By | Location | Suggested Resolution | Disposition |
|---|---------|-----------|----------|---------------------|-------------|
| S-1 | API key provisioning/initial setup not specified. Developer quickstart flow has a gap between "services running" and "authenticated API call." | Architect | REQ-1.10 | Add ACs for default keys seeded during setup for all 3 roles, documented in README. | **Improvement** |
| S-2 | REQ-1.12 AC2 references agents that don't exist in Phase 1. | Architect | REQ-1.12 | Add note: "In Phase 1, agent summaries are stub values." | **Improvement** |
| S-3 | Open questions duplicate product plan and some are already resolved by defaults in the requirements (thresholds 0.85/0.50, cost cap $0.50, fraud sensitivity MEDIUM). | Architect, Orchestrator | Open Questions | Close resolved questions; reserve section for genuinely unresolved items. | **Improvement** |
| S-4 | No requirement for workflow cancellation. CANCELLED is a terminal state but no user story covers how/who/when. | Architect | Phase 1 | Add cancellation requirement: roles, in-progress behavior, audit entry. | **Improvement** |
| S-5 | REQ-3B.6 AC5 hardcodes $0.50 cost cap despite Open Question 7. | Orchestrator | REQ-3B.6 | Make configurable: "session cost limit (default $0.50, configurable via env var)." | **Improvement** |
| S-6 | SSN uniqueness not validated on application creation. | Security Engineer | REQ-1.11 | Add AC for duplicate SSN handling (409 Conflict or explicit multi-app allowance). | **Improvement** |
| S-7 | Application retrieval not logged for audit. PII access should be tracked. | Security Engineer | REQ-1.12 | Add APPLICATION_ACCESSED audit event with user identity and timestamp. | **Improvement** |
| S-8 | Calculator inputs should validate against injection (no eval/exec). | Security Engineer | REQ-3A.3 | Add AC requiring numeric coercion and no eval/exec/shell. | **Improvement** |
| S-9 | CI SAST should specify tools per language (Bandit for Python, Semgrep for JS/TS). | Security Engineer | REQ-5.15 | Update AC to name tools per language. | **Improvement** |

### Positive (no action needed)

- Consistent audit trail requirements across all agents (REQ-2.5, 2.8, 2.12, 2.16, 2.19) -- Architect
- Machine-verifiable Given/When/Then acceptance criteria throughout -- Architect, Orchestrator
- Phase alignment: Phase 1 orchestration skeleton without AI dependency -- Architect, Orchestrator
- Security embedded in functional requirements, not isolated as afterthought -- Architect
- Cyclic workflow (document resubmission) fully specified in REQ-2.22/2.23 -- Architect
- Database-level audit trail immutability enforcement -- Security Engineer
- API key authentication required from day one with production mode safety -- Security Engineer, Orchestrator
- PII redaction enforced in Phase 1, not deferred -- Security Engineer
- Layered prompt injection defenses (3 layers) -- Security Engineer
- Correlation IDs for distributed tracing -- Security Engineer, Orchestrator
- Consistent persona references throughout all requirements -- Orchestrator
- Cross-cutting NFR section with dedicated IDs -- Orchestrator
