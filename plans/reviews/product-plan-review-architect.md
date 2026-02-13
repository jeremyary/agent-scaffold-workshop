# Product Plan Review -- Architect

**Artifact:** plans/product-plan.md
**Reviewer:** Architect
**Date:** 2026-02-13
**Verdict:** REQUEST_CHANGES

---

## Checklist Results

| Check | Result | Explanation |
|-------|--------|-------------|
| No technology names in feature descriptions | WARNING | Feature descriptions are mostly capability-focused, which is good. However, several P0 features embed technology patterns: "retrieval-augmented generation" appears in the compliance checking feature title and description (line 201), "vision" in the document processing feature title (line 198). The Stakeholder-Mandated Constraints section (lines 430-452) correctly isolates most technology mandates, but the feature descriptions should reference capabilities ("knowledge-base-backed compliance checking", "document classification and extraction from images and PDFs") rather than implementation techniques. The term "RAG" also appears in phasing descriptions (Phase 2, line 470; Phase 3, line 481). |
| MoSCoW prioritization used | PASS | Features are clearly classified as Must Have (P0), Should Have (P1), Could Have (P2), and Won't Have, with a supporting RICE table. Well done. |
| No epic or story breakout | PASS | Features are described at the capability level without decomposition into implementation tasks, dependency graphs, or agent assignments. Clean separation. |
| NFRs are user-facing | PASS | NFRs are framed as user-observable outcomes ("feels responsive, not instant", "no perceptible delay", "feels conversational"). This is a clear improvement over the product brief, which had implementation-level targets like "< 10 seconds (p90)" and "< 200ms (p95)". The plan correctly abstracts these. |
| User flows present | PASS | Six user flows are documented covering all primary personas and key secondary personas (Marcus for threshold config, Maria for borrower inquiry). Flows are detailed with numbered steps showing the persona's journey through the system. |
| Phasing describes capability milestones | PASS | Each phase opens with a "Capability milestone" paragraph describing what the system can do at that point, not which implementation tasks are included. Phase descriptions read as progressive system capabilities. |

---

## Findings

### Critical

**C1: Human-in-the-loop interrupt/resume is classified as P1 (Should Have) but is central to the core value proposition and completion criteria.**

The product plan lists "Human-in-the-loop interrupt and resume" as P1 (line 223), yet the plan's own completion criteria (item 4, line 531) require: "Human reviewers can approve, deny, or request more documents for escalated applications, and the cyclic workflow functions correctly." The executive summary (line 7) calls out "human-in-the-loop workflows" as a primary pattern being demonstrated. The problem statement (line 25) identifies poor explainability and manual handoffs as key problems.

This creates a contradiction: a P1 feature is required by the completion criteria, which means it is effectively P0. From an architecture perspective, the human-in-the-loop interrupt/resume mechanism is not an add-on -- it is foundational to the supervisor-worker orchestration pattern. The workflow checkpointing design (P0) will need to account for human interrupt points from day one; retrofitting this later is significantly more expensive than designing for it upfront.

**Recommendation:** Promote "Human-in-the-loop interrupt and resume" to P0. Move it from Phase 4 into Phase 1 or Phase 2 where the orchestration pattern and checkpointing are established. At minimum, the Phase 1 orchestration stub should include the interrupt/resume state transitions even if the full review UI comes later.

**C2: PII protection in logs and LLM calls is classified as P2 (Could Have) but is architecturally foundational and conflicts with security NFRs.**

PII protection (line 237) is listed as P2, yet the Security NFRs (line 275) state: "PII (SSN, financial data) protected at rest and never written to application logs." The Security Considerations section (lines 372-374) further requires: "Before sending document images or text to external LLM APIs, PII is redacted or masked." The NFRs are not phased -- they are stated as unconditional requirements.

From an architecture perspective, PII redaction must be designed into the logging and LLM integration layers from the start. If Phase 1 and Phase 2 build logging infrastructure and LLM integration without PII protection, every log statement and every LLM call must be retrofitted later. This is not a feature to add at the end -- it is a cross-cutting concern that permeates the system.

**Recommendation:** Promote PII protection to P0 or at minimum P1. The redaction layer for logs should be part of Phase 1 infrastructure. The redaction layer for LLM calls should be in place before Phase 2 sends real documents to LLM APIs. This aligns the feature priority with the security NFRs that are already stated as unconditional.

---

### Warning

**W1: Phase 3 bundles too many high-risk, high-complexity features together.**

Phase 3 (lines 479-488) introduces: the intake agent with conversational AI, the mortgage calculator, external economic data integration, external property data integration, the public access tier with rate limiting, streaming chat responses, AND sentiment analysis. This is seven features, several of which are architecturally significant (a new public-facing access tier, SSE streaming, external API integrations with caching and fallback, a standalone conversational agent with its own RAG pipeline).

From an architecture perspective, the public access tier alone introduces a new security boundary, a new rate limiting infrastructure, and prompt injection defenses. Adding streaming, sentiment analysis, and two external API integrations into the same phase creates compounding risk. If any one of these features encounters problems, the entire phase is delayed.

**Recommendation:** Consider splitting Phase 3. One approach: Phase 3a covers the intake agent, mortgage calculator, and economic data integration (core public capabilities). Phase 3b covers property data integration, streaming, sentiment analysis, and hardened public access with rate limiting. This gives the intake agent a working foundation before adding the more complex integrations and security hardening.

**W2: Completion criteria reference 7 agents but the agent count changed between brief and plan.**

Completion criterion 2 (line 529) states: "processed end-to-end through all 7 agents (document, credit, risk, compliance, fraud, supervisor, denial coaching)." The product brief (section 4) describes 8 agents total (7 in the loan processing graph plus the intake agent). The plan's P0 features include only 5 of the loan processing agents (supervisor, document, credit, risk, compliance). Fraud detection and denial coaching are P1.

The completion criteria effectively require all P1 agents to be complete, which means the distinction between P0 and P1 is blurred at the system level. If fraud detection or denial coaching are cut from scope, the completion criteria would fail.

**Recommendation:** Either adjust the completion criteria to distinguish between "core workflow complete" (P0 agents) and "full workflow complete" (all agents), or accept that fraud detection and denial coaching are effectively required and promote them to P0.

**W3: The plan does not address the existing project scaffolding structure.**

The product brief (section 13, line 385) instructs: "Explore the scaffolding. Read the project's CLAUDE.md, .claude/rules/*.md, and examine the existing packages (packages/ui, packages/api, packages/db). Understand what the template already provides." However, the `packages/` directory does not exist in the current repository. The plan references building on the "Red Hat AI Quickstart template" but does not acknowledge whether the template scaffolding is already present or needs to be created.

This matters architecturally because the Architect needs to know whether to design around existing package boundaries or define them from scratch.

**Recommendation:** Clarify in the plan whether Phase 1 includes creating the initial monorepo package structure or whether it already exists. If it needs to be created, this is a non-trivial Phase 1 task that should be acknowledged.

**W4: The RICE scoring for some P2 items appears inconsistent with their actual importance.**

CI pipeline (line 582) scores 1.08, higher than several P1 features, yet is classified as P2. PII protection (line 583) scores 0.96, equal to document processing with vision and compliance checking with RAG -- both P0 features. The RICE footnote (line 586) explains stakeholder preference overrides for P1 promotions, but there is no corresponding explanation for P2 features that score higher than their classification suggests.

**Recommendation:** Add a note explaining why CI pipeline and PII protection remain P2 despite scoring comparably to P0/P1 features, or reconsider their classification.

---

### Suggestion

**S1: The Mocked vs. Real Services table should explicitly address which LLM providers are used in which modes.**

The plan lists "LLM APIs (reasoning + vision models)" as a real service (line 343) and the Stakeholder-Mandated Constraints mention Claude for reasoning and GPT-4 Vision for document analysis (line 439). However, the plan does not address what happens when developers do not have API keys for both providers. A developer with only an OpenAI key or only an Anthropic key should still be able to run the system with degraded capabilities.

**Recommendation:** Add a note about LLM provider fallback behavior. This is an architecture decision, but the product plan should acknowledge the developer experience implication: "The system should function with a single LLM provider configured, with graceful degradation when the preferred provider for a given task is unavailable."

**S2: Open Question 1 (LLM model selection per agent) should be resolved before architecture begins.**

Open Question 1 (line 400) asks which specific models should be used for reasoning versus vision tasks, then notes "this is an architecture decision." While the Architect will indeed make this decision, the product plan should provide the constraint: the stakeholder has already stated "Claude for reasoning, GPT-4 Vision for document analysis" (product brief section 5). This is not an open question -- it is a stated constraint that the Architect should receive as input, not discover independently.

**Recommendation:** Move this from Open Questions to the Stakeholder-Mandated Constraints section, noting the specific assignments from the brief while leaving model version selection to the Architect.

**S3: Consider adding a "Developer as operator" flow for Priya (P4).**

Six user flows are documented, but none cover the Platform Engineer (Priya) deploying and operating the system. Given that container deployment configuration is a P2 feature and observability is a Phase 5 capability, a flow showing how Priya deploys, monitors, and troubleshoots the system would help the Architect design operational interfaces.

**S4: The Assumptions section should explicitly state the expected application scale for the quickstart.**

Assumption 4 (line 423) mentions "quickstart scale" for the database but does not quantify this. For architecture sizing decisions (connection pools, worker counts, storage allocation), it would be helpful to state an expected scale: for example, "The quickstart is expected to handle up to 100 concurrent loan applications with up to 10 documents each."

---

### Positive

**P1: The Stakeholder-Mandated Constraints section is exemplary.**

Separating technology mandates into their own section (lines 430-452) with explicit sourcing ("Product brief section 5") is exactly right. This gives the Architect clear input on what is constrained versus what is a design decision. The table format with Constraint/Detail/Source columns makes each mandate traceable.

**P2: The NFR framing as user-facing outcomes is well-executed.**

The Performance NFR table (lines 261-268) successfully abstracts implementation targets into user-perceptible outcomes ("feels responsive, not instant", "feels conversational, not like waiting for a batch process"). This gives the Architect freedom to set specific targets during architecture design while keeping the product plan focused on user experience.

**P3: The phasing capability milestones are concrete and progressive.**

Each phase's capability milestone paragraph (e.g., Phase 1 lines 460-462: "A developer can clone the repository, run a single setup command, and see a working application with a basic UI") reads as a demonstrable system state. This makes it easy to verify whether a phase is actually complete.

**P4: Risk identification is thorough and actionable.**

The Risks and Mitigations table (lines 384-394) covers both technical risks (LLM output quality, vision model accuracy) and process risks (developer setup time, debugging complexity). Each risk has a concrete mitigation, not just a vague "monitor and address."
