# Consolidated Review: Product Plan

**Reviews consolidated:** product-plan-review-architect.md, product-plan-review-security-engineer.md, product-plan-review-orchestrator.md
**Date:** 2026-02-13
**Verdicts:** Architect: REQUEST_CHANGES, Security Engineer: REQUEST_CHANGES, Orchestrator: APPROVE

## Summary

- Total findings across all reviews: 30
- De-duplicated findings: 20
- Reviewer disagreements: 1
- Breakdown: 4 Critical, 8 Warning, 8 Suggestion, 10 Positive (de-duplicated)

## Triage Required

### Critical (must fix before proceeding)

| # | Finding | Flagged By | Location | Suggested Resolution | Disposition |
|---|---------|-----------|----------|---------------------|-------------|
| C-1 | **PII protection classified P2 but stated as unconditional NFR.** Logging and LLM integration layers built without PII redaction in Phases 1-2 will require full retrofitting. NFRs say "never" log PII; feature says Phase 5. | Architect (C2), Security (W5), Orchestrator (W1) | Feature Scope P2; NFRs Security; Security Considerations Data Protection | Promote PII protection to P0 or P1. Log redaction layer in Phase 1. LLM call redaction before Phase 2. | **Fix** |
| C-2 | **LLM data exposure contradiction.** Plan requires PII redaction before sending to external LLMs, but the document processing agent must send financial documents (with PII) to a vision model to function. Fundamental contradiction unaddressed. | Security (C1) | NFRs Security line 283; Data Protection lines 371-374; Document Processing line 198 | Resolve the tension explicitly: selective redaction (logs/observability only, not extraction calls), local model for doc processing, or documented consent model. | **Fix** |
| C-3 | **Human-in-the-loop classified P1 but required by completion criteria and core value proposition.** Completion criterion 4 requires cyclic workflow. Executive summary lists HITL as primary pattern. Checkpointing must account for human interrupt points from day one. | Architect (C1) | Feature Scope P1 line 223; Completion Criteria item 4 line 531 | Promote to P0. Move interrupt/resume state transitions to Phase 1/2 (full review UI can come later). | **Fix** |
| C-4 | **Prompt injection defenses too generic.** Plan says "input sanitization, system prompt hardening, output validation" with no specifics. Primary attack vector for public-facing LLM in financial domain. Implementers will skip or improvise. | Security (C2) | Security Considerations Public Access line 359; NFRs Security line 280 | Specify: input sanitization approach, output validation scope, validation method (OWASP LLM Top 10), topic guardrails. | **Fix** |

### Warning (should fix)

| # | Finding | Flagged By | Location | Suggested Resolution | Disposition |
|---|---------|-----------|----------|---------------------|-------------|
| W-1 | **Phase 3 bundles 7 high-risk features** including a new security boundary (public tier), SSE streaming, external APIs, and a standalone conversational agent. Compounding risk. | Architect (W1) | Phasing Phase 3 lines 479-488 | Split into Phase 3a (intake agent, calculator, economic data) and 3b (property data, streaming, sentiment, hardened public access). | **Fix** |
| W-2 | **Completion criteria require P1 agents (fraud, denial coaching)**, blurring P0/P1 distinction. If P1 agents are cut, completion fails. | Architect (W2) | Completion Criteria item 2 line 529 | Either adjust completion criteria to have "core" vs "full" tiers, or promote fraud/denial coaching to P0. | **Fix** |
| W-3 | **Project scaffolding does not exist.** Plan references building on the template but `packages/` directory is absent. Phase 1 must create the monorepo structure -- this is unacknowledged. | Architect (W3), Orchestrator (S2) | Phasing Phase 1; project root | Acknowledge in plan that Phase 1 includes creating the initial monorepo package structure. | **Fix** |
| W-4 | **API key auth insufficient for reviewer role.** Reviewer can modify thresholds, export PII-containing audit trails, manage knowledge base. Long-lived keys without expiration or re-auth for sensitive operations. | Security (C3) | Feature Scope lines 205-206; Access Model lines 226-232 | Add session tracking for reviewer ops, key rotation capability, re-auth for threshold changes. | **Fix** |
| W-5 | **Rate limiting scope incomplete.** Only session-based limits mentioned. Missing per-endpoint limits, global aggregate limits, and authenticated user limits. | Security (W1) | Feature Scope P1 line 224; NFRs Security line 279 | Expand to three levels: per-session, per-endpoint, global. Add authenticated user limits. | **Fix** |
| W-6 | **Audit trail immutability not enforced at database level.** Plan says "database-level protections" but doesn't specify what they are. App-layer-only enforcement insufficient for regulated domain. | Security (W2) | Feature Scope P0 lines 203-204; Security Considerations line 368 | Require INSERT-only DB role for audit writes. Add to Phase 1 deliverables. | **Fix** |
| W-7 | **Default API keys allowed at startup.** Warning-only, not blocking. Developers will ignore. Bad precedent for a teaching quickstart. | Security (W3) | Feature Scope P0 line 206; NFRs Security line 273 | Block in production mode (non-localhost). Allow `--allow-default-keys` for local dev. | **Fix** |
| W-8 | **Fraud detection deferred to Phase 4 despite being a security control.** Phases 2-3 process real documents without fraud detection. | Security (W4) | Feature Scope P1 line 217; Phasing Phase 4 | Move basic fraud detection (income cross-validation, doc consistency) to Phase 2. Defer advanced (PDF metadata, property flips) to Phase 4. | **Fix** |

### Reviewer Disagreements

| # | Issue | Location | Reviewer A | Reviewer B | Disposition |
|---|-------|----------|-----------|-----------|-------------|
| D-1 | PII protection severity | Feature Scope P2 line 237; NFRs Security | Architect: Critical (C2) | Orchestrator: Warning (W1) | **Resolved as Fix (C-1)** -- promoted to P0 per Architect's severity |

### Suggestions (improve if approved)

| # | Finding | Flagged By | Location | Suggested Resolution | Disposition |
|---|---------|-----------|----------|---------------------|-------------|
| S-1 | **RICE scores inconsistent for P2 items.** CI pipeline (1.08) and PII protection (0.96) score comparably to P0 features but classified P2 without explanation. | Architect (W4) | RICE table lines 582-583 | Add explanatory note or reclassify. | **Improvement** |
| S-2 | **LLM provider fallback not addressed.** Developer with only one provider key should still run the system with degraded capabilities. | Architect (S1) | Mocked vs Real Services; Constraints line 439 | Add note about single-provider fallback behavior. | **Improvement** |
| S-3 | **Open Question 1 is already answered.** Brief explicitly states Claude for reasoning, GPT-4V for doc analysis. Not an open question. | Architect (S2) | Open Questions item 1 line 400 | Move to Stakeholder-Mandated Constraints. | **Improvement** |
| S-4 | **Add security testing to CI pipeline.** CI feature mentions linting/tests but not dependency scanning, SAST, or OWASP LLM tests. | Security (S1) | Feature Scope P2 line 236 | Add security testing to CI pipeline feature description. | **Improvement** |
| S-5 | **Reduce public session TTL.** 24h is unnecessarily long for unauthenticated chat. 2-4h limits session hijacking risk. | Security (S3) | Security Considerations line 362 | Reduce to 2-4 hours. | **Improvement** |
| S-6 | **Specify document upload validation.** "Type and size" is vague. Needs magic number/MIME validation, size limits, malformed PDF rejection. | Security (S4) | NFRs Security line 281 | Add specific validation requirements. | **Improvement** |
| S-7 | **Require justification for threshold changes.** Flow 6 mentions "why" but feature description only says "logged." Make justification required. | Security (S5) | Feature Scope P0 line 204; User Flow 6 line 147 | Make justification a required field in the feature description. | **Improvement** |
| S-8 | **Citation accuracy.** Constraints table cites "Product brief section 11" for SSE streaming; should be section 4. | Orchestrator (S1) | Stakeholder-Mandated Constraints line 452 | Fix citation. | **Improvement** |

### Positive (no action needed)

- **Stakeholder-Mandated Constraints section with source citations** -- Architect, Orchestrator
- **NFRs framed as user-facing outcomes** -- Architect, Orchestrator
- **Phasing capability milestones are concrete and demonstrable** -- Architect, Orchestrator
- **Risk identification is thorough and actionable** -- Architect
- **RICE scoring with transparent stakeholder overrides** -- Orchestrator
- **Well-articulated open questions** -- Orchestrator
- **Six user flows covering full persona spectrum** -- Orchestrator
- **Defense-in-depth for public access tier** -- Security
- **Real authentication from day one** -- Security
- **Three-tier RBAC with meaningful permission boundaries** -- Security
