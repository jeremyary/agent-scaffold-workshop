# Requirements Review -- Orchestrator

**Artifact:** plans/requirements.md
**Reviewer:** Orchestrator (main session)
**Date:** 2026-02-13
**Verdict:** APPROVE

## Focus Areas

This review evaluates cross-cutting coherence, scope discipline, coverage gaps against the product plan, assumption gaps, and downstream feasibility for the Architect.

## Checklist Results

| Check | Result | Notes |
|-------|--------|-------|
| Features described as capabilities, not technology | PASS | Requirements reference capabilities ("calculate DTI ratio", "classify documents") without mandating specific libraries or tools. Technology appears only where it's already a binding constraint from the product plan (LangGraph, PostgreSQL, MinIO, LangFuse). |
| MoSCoW prioritization reflected | PASS | Phases align with product plan P0/P1/P2 prioritization. Phase 1-2 are P0, Phases 3a-4 are P1, Phase 5 is P2, Phase 6 is post-MVP. |
| NFRs are user-facing | PASS | NFRs framed as outcomes: "setup time under 30 minutes", "graceful degradation when optional services fail". No implementation-specific performance targets. |
| Acceptance criteria are testable | PASS | Nearly all criteria use Given/When/Then with specific conditions and observable outcomes. |
| No TBDs in binding requirements | PASS | Open questions are cleanly isolated in a dedicated section. No TBDs embedded in acceptance criteria. |

## Findings

### Warning

**W1: REQ-1.20 (PII redaction for observability traces) is in Phase 1 but depends on LangFuse integration, which is Phase 5.**

REQ-1.20 acceptance criteria explicitly reference "observability traces sent to LangFuse." The product plan phases PII redaction as: logs in Phase 1, LLM calls and observability in Phase 2. LangFuse dashboard integration is a Phase 5/P2 feature. This creates a dependency mismatch -- REQ-1.20 cannot be fully tested in Phase 1 because LangFuse isn't integrated until later.

**Recommendation:** Move REQ-1.20 to Phase 2, consistent with the product plan's phasing ("PII protection for LLM calls and observability" is Phase 2). In Phase 1, the PIIRedactionService is built and tested against logs (REQ-1.19). In Phase 2, the same service is applied to LangFuse trace payloads. This matches the product plan's incremental PII protection approach.

**W2: Authenticated user rate limiting has no dedicated requirement.**

The product plan explicitly specifies "rate limiting for authenticated users with per-user and per-role limits to prevent abuse from compromised accounts" as part of the P1 "Public access tier with rate limiting" feature. REQ-3B.3 through REQ-3B.6 cover public tier rate limiting thoroughly. REQ-3B.5 AC5 mentions in passing that "authenticated users are NOT subject to the global limit (only per-user and per-role limits apply)." However, there is no requirement specifying what per-user and per-role limits are, what HTTP response code is returned when they are exceeded, how they are configured, or what abuse patterns they defend against. An implementer would have no guidance for authenticated rate limiting beyond a single sentence in a public-tier requirement.

**Recommendation:** Add a requirement (REQ-3B.7 or similar, renumbering existing REQ-3B.7 onward) specifying authenticated user rate limiting: per-user limits (requests per minute), per-role limits (aggregate across all users of a role), response behavior when exceeded (429 Too Many Requests), and that these limits are separate from public tier limits.

**W3: No requirement for the standalone calculator UI widget.**

The product plan describes the mortgage calculator as "available as both a standalone UI widget and a tool the intake agent can invoke." REQ-3A.2 covers the intake agent invoking the calculator. REQ-3A.3 through REQ-3A.6 cover the calculation logic (API endpoints). But no requirement specifies the standalone UI widget -- what it looks like, where it lives in the UI, what inputs it accepts, or what outputs it displays. A Frontend Developer building the UI would have no guidance for the calculator widget.

**Recommendation:** Add a requirement in Phase 3a specifying the standalone calculator UI: input fields (loan amount, interest rate, loan term, annual income, monthly debts, down payment, property taxes, insurance), output display (monthly payment breakdown, amortization chart, affordability assessment), and where it appears in the UI (e.g., accessible from the main navigation without authentication).

**W4: No extraction schema for tax returns or appraisals.**

The product plan lists "tax return" as a document type, and REQ-2.1 AC1 includes TAX_RETURN in the classification list. REQ-2.10 (LTV ratio) depends on appraised property value, and REQ-2.1 includes APPRAISAL. However, the extraction requirements only cover W-2 (REQ-2.2), pay stub (REQ-2.3), and bank statement (REQ-2.4). There are no requirements specifying what fields to extract from tax returns or appraisals. The risk agent needs appraised value for LTV, and income cross-validation (REQ-2.17) needs tax return income data, but neither source has an extraction requirement.

**Recommendation:** Add REQ-2.X for appraisal extraction (fields: appraised_value, property_address, appraisal_date, appraiser_name) and REQ-2.Y for tax return extraction (fields: reported_income, tax_year, filing_status, employer_name). These are needed by downstream agents (risk agent for LTV, fraud agent for income cross-validation).

### Suggestion

**S1: REQ-3B.6 AC5 hardcodes $0.50 cost cap despite Open Question 7 flagging it as undecided.**

REQ-3B.6 AC5 says: "the chat response includes: 'You have reached the session cost limit of $0.50.'" Open Question 7 asks whether $0.50 is appropriate. The requirement should specify the default as configurable.

**Recommendation:** Change the acceptance criterion to reference a configurable default: "the session cost limit (default $0.50, configurable via environment variable)" and note the default is pending Open Question 7.

**S2: DTI preview is not explicitly covered as a standalone calculator function.**

The product plan lists "DTI preview" as a calculator feature. REQ-3A.6 (affordability estimate) is the closest but focuses on max loan amount given a target DTI, not "show me my DTI given my debts and income." A borrower using the public calculator might want to know their DTI without going through the affordability calculation.

**Recommendation:** Either add an acceptance criterion to REQ-3A.6 covering DTI display ("Given a user enters annual_income and monthly_debts, when the calculation runs, then the calculator displays the user's DTI ratio with risk classification"), or document that DTI preview is implicitly covered by the affordability estimate.

**S3: Open Question 2 (confidence threshold defaults) has values embedded in requirements.**

Open Question 2 asks what the initial defaults should be for auto-approve (0.85?) and escalation (0.50?). However, REQ-1.3 AC1-AC3 already use 0.85 and 0.50 as specific values. The requirements and the open question should be consistent -- either the values are decided (and the open question should be closed) or the requirements should say "(default TBD, provisionally 0.85)".

**Recommendation:** Close Open Question 2 by confirming the defaults used throughout the requirements, or add a note to the open question that requirements use provisional values.

### Positive

**P1: Consistent persona references throughout all requirements.** Every requirement maps to a specific persona with their ID (P1-P6). This grounds each requirement in a real user need and helps downstream agents understand who benefits.

**P2: Machine-verifiable Given/When/Then acceptance criteria.** Nearly all criteria are specific enough to drive automated tests. Conditions are concrete (specific HTTP status codes, specific field names, specific threshold values) rather than subjective.

**P3: Clean separation of concerns across phases.** Phase boundaries are well-drawn. Phase 1 builds the orchestration skeleton with stubs, Phase 2 fills in real AI agents, Phase 3a/3b adds the public tier, Phase 4 adds advanced features. Each phase builds incrementally on the previous one without requiring rework.

**P4: Cross-cutting NFR section captures system-wide requirements.** Rather than scattering non-functional requirements across phases, the document collects them in a dedicated section with their own IDs (REQ-NFR-1 through REQ-NFR-5). This ensures they aren't overlooked during implementation.

**P5: Open questions are genuinely open.** The 7 open questions represent real decisions that haven't been made, not disguised requirements. Each has appropriate scope and doesn't block implementation -- they affect defaults and configuration, not architecture.
