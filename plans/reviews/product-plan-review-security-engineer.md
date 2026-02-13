# Product Plan Review -- Security Engineer

**Artifact:** plans/product-plan.md
**Reviewer:** Security Engineer
**Date:** 2026-02-13
**Verdict:** REQUEST_CHANGES

## Checklist Results

| Check | Result | Notes |
|-------|--------|-------|
| No technology names in feature descriptions | PASS | Features describe capabilities; technology mandates in Constraints section |
| MoSCoW prioritization used | PASS | Clear Must/Should/Could/Won't classification |
| No epic or story breakout | PASS | Features listed and prioritized, not decomposed |
| NFRs are user-facing | PASS | Framed as user outcomes |
| User flows present | PASS | Six flows covering key personas |
| Phasing describes capability milestones | PASS | Each phase describes what the system can do |

## Findings

### Critical

#### C1: LLM Data Exposure Risk Inadequately Addressed

**Location:** NFRs Security (line 283), Security Considerations Data Protection (lines 371-374), Feature Scope Must Have Document Processing (line 198)

The plan requires PII redaction before sending documents to external LLM APIs (line 283, 374), but the document processing agent's core function is to extract data from financial documents using a vision model. Redacting PII before sending to the vision model would defeat the purpose -- the vision model needs to read SSNs, account numbers, and income figures to extract them.

This creates a fundamental contradiction: the system must send PII to external LLMs to function, yet the NFRs state PII must be redacted before external transmission. The plan needs to explicitly address this tension with a concrete approach -- e.g., selective post-extraction redaction (only redact from logs and observability, not from the extraction call itself), local model deployment for document processing, or disclosed external processing with documented consent model.

#### C2: Prompt Injection Defenses Are Too Generic

**Location:** Security Considerations Public Access Tier (lines 359), NFRs Security (line 280)

The plan states "Mitigated by input sanitization, system prompt hardening, and output validation" but provides no specifics. For a public-facing LLM interface handling financial domain queries, prompt injection is the primary attack vector. The plan should specify:

- What input sanitization means (pattern detection? token filtering? secondary LLM classification?)
- What output validation entails (checking for system prompt leakage? financial advice guardrails?)
- How prompt injection defenses will be validated (OWASP LLM Top 10 test cases?)
- Whether the public chat has topic guardrails (mortgage-only scope enforcement)

Without specifics, implementers will either skip defenses or invent ad-hoc approaches.

#### C3: API Key Authentication Insufficient for High-Privilege Reviewer Operations

**Location:** Feature Scope Must Have (lines 205-206), Access Model Three Roles (lines 226-232)

The reviewer role can modify confidence thresholds (affecting all future loan decisions), export complete audit trails containing PII, and manage the compliance knowledge base. These are high-value targets. Long-lived API keys without expiration or additional verification create persistent access risk.

At minimum, the plan should require:
- Session tracking for reviewer operations (not just API key validation)
- Audit logging of all reviewer actions (already partially covered but should be explicit)
- API key rotation capability with forced rotation on compromise
- Consider requiring re-authentication for threshold changes (even if it's just re-entering the API key)

### Warning

#### W1: Rate Limiting Scope Is Incomplete

**Location:** Feature Scope Should Have (line 224), NFRs Security (line 279), Security Considerations (line 358)

The plan mentions "session-based rate limiting" and "cost caps" for public access but does not include per-endpoint rate limits (expensive operations like repeated chat queries should have lower limits than static data lookups), global aggregate limits (protect against distributed attacks across many sessions), or authenticated user rate limits (a compromised loan officer account could generate expensive LLM calls indefinitely).

**Recommendation:** Expand rate limiting to three levels: per-session, per-endpoint, and global aggregate. Add authenticated user rate limits as a separate concern.

#### W2: Audit Trail Immutability Not Enforced at Database Level

**Location:** Feature Scope Must Have (lines 203-204), Security Considerations (line 368), NFRs Auditability (lines 287-294)

The plan specifies "immutable once written (append-only)" and "database-level protections prevent accidental deletion" but does not describe what those protections are. Without explicit constraints (separate database role with INSERT-only permissions, triggers blocking UPDATE/DELETE), immutability is enforced only at the application layer, which is insufficient for audit integrity in a regulated domain.

**Recommendation:** Require separate database role for audit writes with INSERT-only permissions. Add to Phase 1 deliverables: audit trail immutability validated at the database layer.

#### W3: Default API Keys Not Blocked at Startup

**Location:** Feature Scope Must Have (line 206), NFRs Security (line 273)

The plan requires a "startup warning" for default keys but does not block execution. Developers will ignore warnings, especially during rapid prototyping. A teaching quickstart that allows deployment with known credentials sets a bad precedent.

**Recommendation:** Refuse to start in production mode (non-localhost, TLS enabled) when default keys are detected. Support a `--allow-default-keys` flag for local development.

#### W4: Fraud Detection Deferred to Phase 4 Despite Being a Security Control

**Location:** Feature Scope Should Have (line 217-218), Phasing Phase 4 (lines 491-493)

Fraud detection is classified as P1 and deferred to Phase 4. The system processes loan applications with financial documents starting in Phase 2. Phases 2 and 3 operate without fraud detection, creating a window where forged documents pass undetected. This is a security gap, not just a missing feature.

**Recommendation:** Promote basic fraud detection (income cross-validation, document type consistency) to Phase 2 alongside other analysis agents. Defer advanced fraud detection (PDF metadata forensics, property flip patterns) to Phase 4.

#### W5: PII-in-Logs Protection Mechanism Underspecified

**Location:** NFRs Security (lines 275, 283), Security Considerations Data Protection (lines 371-374)

The plan states PII must "never appear in application logs, error messages, or LLM observability traces" but does not specify how. Agent reasoning narratives in the audit trail may naturally reference financial data. Without a structured PII redaction pipeline applied before log emission and before sending to the observability platform, developers writing log statements will easily leak sensitive data.

**Recommendation:** Add explicit PII redaction pipeline requirement to Must Have or Should Have features. Include in Open Questions: "What specific PII patterns should be detected and redacted?"

### Suggestion

#### S1: Add Security Testing to Phase 5 CI Pipeline

The CI pipeline feature (line 236) mentions linting, type checking, and tests but not security testing. Add dependency vulnerability scanning, SAST, and OWASP LLM Top 10 test cases.

#### S2: Clarify Public Access Geographic Restrictions

The system is scoped to "English only, US mortgage regulations only" (Non-Goals line 249) but public access has no geographic restrictions mentioned. Consider US-only IP geolocation for public tier.

#### S3: Reduce Public Session TTL

24-hour public session TTL (line 362) is unnecessarily long for an unauthenticated chat interface. 2-4 hours limits session hijacking risk while remaining practical.

#### S4: Specify Document Upload Validation

"Validated for type and size" (line 281) needs specifics: magic number/MIME validation (not just extension), file size limits, malformed PDF rejection, and optional malware scanning.

#### S5: Require Justification for Threshold Changes

Flow 6 (line 147) mentions recording "why" a threshold changed, but the feature description (line 204) only says "all threshold changes logged." Make justification a required field, not just logged metadata.

### Positive

#### P1: Defense-in-Depth for Public Access

The public access tier combines session rate limiting, cost caps, prompt injection defenses, and session TTL. This multi-layered approach is appropriate for a public-facing LLM interface and sets a good example for developers.

#### P2: Real Authentication from Day One

API key authentication from Phase 1 -- not mocked, not deferred. The "security posture: upgrade, don't defer" principle is exemplary for a teaching quickstart.

#### P3: Immutable Audit Trail as Foundational Requirement

Audit trail immutability designed in from Phase 1 with comprehensive scope (agent decisions, human actions, state transitions, regulatory citations). This demonstrates excellent understanding of compliance requirements in regulated industries.

#### P4: Three-Tier RBAC with Meaningful Permission Boundaries

The progression from loan_officer to senior_underwriter to reviewer creates meaningful security boundaries. Separating threshold configuration to the reviewer role prevents loan officers from self-modifying their operating rules.

#### P5: Explicit Public/Authenticated Tier Separation

Clear distinction between public and protected access with appropriately different security controls. Not all parts of the system need the same level of control.

#### P6: Threat Modeling in the Product Plan

The Security Considerations section explicitly enumerates threats and mitigations for both access tiers and data protection. Security threats considered during planning, not bolted on during implementation.
