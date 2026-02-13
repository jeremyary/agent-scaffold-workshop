# PRD: Multi-Agent Mortgage Loan Processing System

## Executive Summary

This product is an AI-powered mortgage loan processing system built as a **developer quickstart** for the Red Hat AI Quickstart template. It serves as a reference implementation demonstrating how to build multi-agent AI systems for regulated industries -- specifically mortgage lending.

The system is **not** a production loan origination system. It is a teaching tool that shows patterns: supervisor-worker orchestration, human-in-the-loop workflows, compliance-first design with complete audit trails, and confidence-based escalation. It must be compelling enough to demonstrate real value while being transparent that mocked services stand in for components like credit bureau APIs.

**Maturity level: MVP.** Happy-path testing plus critical edge cases, basic error handling, authentication plus input validation, README plus API docs, and light code review. Not sloppy -- appropriately scoped.

---

## Problem Statement

Mortgage loan origination today is broken across multiple dimensions:

1. **Manual document review** consumes 3-5 hours per application. Loan officers manually extract data from pay stubs, tax returns, bank statements, and property appraisals -- tedious, error-prone, and unscalable.

2. **Inconsistent underwriting.** Different loan officers apply varying standards and miss risk factors, leading to approval inconsistencies and higher default rates across the portfolio.

3. **Regulatory complexity.** Compliance officers struggle to maintain complete audit trails across fragmented systems, risking fair lending violations and regulatory penalties under ECOA and the Fair Housing Act.

4. **Extended processing time.** Applications take 30-45 days due to manual handoffs, missing document requests, and repeated verification checks.

5. **Poor explainability.** When loans are denied, officers cannot easily articulate the decision rationale, leading to customer dissatisfaction and potential discrimination claims.

**How people cope today:** Loan officers use spreadsheets and checklists alongside multiple disconnected systems. Compliance teams rely on after-the-fact audits rather than real-time monitoring. Borrowers wait weeks with minimal visibility into their application status.

**Why this matters for developers:** There is no accessible reference implementation showing how to build multi-agent AI systems for regulated industries. Developers attempting these patterns start from scratch, making costly mistakes around audit trails, human-in-the-loop design, and compliance workflows. This quickstart gives them a working example to learn from and customize.

---

## Target Users

### Persona: Alex (AI Developer / Solutions Architect) -- P1

- **Role:** Senior developer or solutions architect building AI-powered workflows for enterprise or regulated industries
- **Goals:** Learn multi-agent orchestration patterns, supervisor-worker coordination, and production-quality code examples. Clone, deploy, and customize the quickstart for their own domain within 2 hours.
- **Pain Points:** No accessible reference implementations for multi-agent systems in regulated domains. Existing examples are toy-scale and skip hard problems like audit trails, confidence thresholds, and human escalation.
- **Context:** Evaluating AI architecture patterns at their desk. Wants to clone, run locally, read the code, and understand the patterns before adapting them. May demo to stakeholders.

### Persona: Sarah (Loan Officer) -- P2

- **Role:** Reviews loan applications and makes approval recommendations
- **Goals:** Process more applications with less manual data entry while maintaining decision quality. Review AI-processed applications in 30 minutes versus 3 hours previously.
- **Pain Points:** Drowning in paperwork. Spends most of her time extracting data rather than making decisions. Inconsistent access to risk factors across different documents.
- **Context:** Working through a queue of applications at her desk. Needs a clear summary of AI analysis, flagged risk areas, and the ability to approve, deny, or request additional documents. Must trust the AI output enough to make decisions based on it.

### Persona: David (Compliance Officer) -- P3

- **Role:** Ensures fair lending compliance and maintains audit trails for regulatory examinations
- **Goals:** Complete decision history, non-discrimination evidence, and fast audit response. Generate a complete audit trail for any application in under 5 minutes.
- **Pain Points:** Fragmented audit trails across multiple systems. Difficulty proving compliance when examiners request documentation. Manual correlation of decisions to regulatory requirements.
- **Context:** Preparing for a regulatory examination or responding to a complaint. Needs to pull the entire decision history for an application -- every agent decision, every human action, every state transition -- with regulatory citations linked to each compliance check.

### Persona: Priya (Platform Engineer) -- P4 (Secondary)

- **Role:** Deploys and operates AI systems on container orchestration platforms
- **Goals:** Reliable deployment, observability, and cost optimization
- **Pain Points:** AI systems are often difficult to deploy, observe, and operate. Missing health checks, no structured logs, opaque failure modes.
- **Context:** Deploying the quickstart to a container orchestration platform. Needs provided deployment configurations, observability integration, and monitoring dashboards.

### Persona: Marcus (Risk Management Lead) -- P5 (Secondary)

- **Role:** Defines underwriting policies and risk thresholds
- **Goals:** Configurable risk models, transparent decision logic, and performance monitoring
- **Pain Points:** Cannot easily adjust AI decision parameters. Lacks visibility into how AI agents weigh different risk factors.
- **Context:** Reviewing decision patterns, adjusting confidence thresholds, and evaluating whether the AI is making consistent decisions aligned with policy. Needs an admin interface for configuration.

### Persona: Maria (Borrower / Applicant) -- P6 (Secondary)

- **Role:** Prospective homebuyer or refinancer exploring mortgage options
- **Goals:** Understand if she qualifies, what documents to prepare, and what current rates look like. Get plain-language guidance about the mortgage process.
- **Pain Points:** Limited mortgage knowledge. Overwhelmed by terminology and documentation requirements. No easy way to get preliminary qualification estimates.
- **Context:** Browsing from home, researching mortgage options. Interacts through a public chat interface and mortgage calculator without needing to create an account. Does NOT directly create applications -- works with a loan officer.

---

## User Flows

### Flow 1: Developer Quick-Start (Alex -- P1)

1. Alex discovers the quickstart repository
2. Clones the repository and reads the README
3. Runs the local setup command and waits for all services to start
4. Opens the UI and sees the application dashboard
5. Uses provided seed data to process a sample application through the full workflow
6. Inspects the audit trail to see every agent decision, confidence score, and reasoning
7. Reads inline code comments explaining the multi-agent patterns
8. Modifies a confidence threshold and observes how it changes routing behavior
9. Explores the observability dashboard to see workflow traces and LLM cost tracking
10. Begins adapting the codebase to their own domain

### Flow 2: Loan Application Processing (Sarah -- P2)

1. Sarah logs in with her loan officer credentials
2. Creates a new loan application by entering borrower and property details
3. Uploads supporting documents (W-2s, pay stubs, bank statements, property appraisal)
4. Submits the application for processing
5. The system automatically classifies documents, extracts data, and runs analysis
6. Sarah sees the application status update as each analysis stage completes
7. For high-confidence results: the system auto-approves and Sarah reviews the summary
8. For medium-confidence results: Sarah is presented with the AI analysis, flagged risk areas, and agent reasoning; she makes the final decision (approve, deny, or request more documents)
9. If requesting more documents: the workflow pauses and returns to step 3 when new documents arrive
10. Sarah records her decision rationale, which becomes part of the permanent audit trail

### Flow 3: Compliance Audit (David -- P3)

1. David logs in with his reviewer credentials
2. Navigates to the audit trail interface
3. Searches for a specific application by ID or applicant name
4. Views the complete decision timeline: every agent analysis, every confidence score, every human decision
5. For each compliance check, sees the specific regulatory citation referenced
6. Exports the full audit trail as a PDF including all source documents
7. Reviews the compliance summary showing fair lending verification results
8. Generates a report across multiple applications to identify decision patterns

### Flow 4: Borrower Inquiry (Maria -- P6)

1. Maria visits the public-facing portion of the system (no login required)
2. Interacts with the chat assistant to ask about mortgage eligibility
3. The assistant answers questions using regulatory knowledge, citing sources
4. Maria asks about current mortgage rates; the assistant provides live rate data
5. The assistant suggests Maria try the mortgage calculator
6. Maria enters her financial details into the calculator and sees monthly payment estimates, total interest, and affordability analysis
7. The calculator shows a comparison of different scenarios (e.g., 15-year vs. 30-year)
8. All outputs include legal disclaimers noting these are estimates, not commitments
9. The assistant adjusts its tone based on Maria's emotional state (e.g., more reassuring if she seems anxious about qualifying)

### Flow 5: Human Review of Escalated Application (Sarah -- P2, escalated case)

1. Sarah sees a notification that an application has been escalated for human review
2. Opens the application and sees the escalation reason (low confidence, agent conflict, or fraud flag)
3. Reviews each agent's analysis with confidence scores and detailed reasoning
4. For agent conflicts: sees a side-by-side comparison of the conflicting assessments
5. For fraud flags: sees the specific anomalies detected (income discrepancies, PDF metadata issues, property flip patterns)
6. Makes her decision: approve, deny, or request additional documents
7. Records her rationale, which is linked to the specific findings she reviewed
8. If denied: the denial coaching analysis is automatically generated with improvement recommendations for the borrower

### Flow 6: Threshold Configuration (Marcus -- P5)

1. Marcus logs in with his reviewer credentials
2. Navigates to the admin settings interface
3. Views current confidence thresholds for auto-approval, human review, and denial
4. Adjusts a threshold value
5. The system records the change with a timestamp, the previous value, who made the change, and why
6. The new threshold takes effect for all subsequent applications
7. Marcus can review decision patterns to validate that threshold changes produce expected outcomes

---

## Goals

1. **Demonstrate multi-agent patterns for regulated industries** -- Provide a working reference implementation that developers can clone, run, and learn from in under 2 hours
2. **Show confidence-based human-in-the-loop design** -- Prove the pattern where AI handles high-confidence cases automatically and escalates uncertain cases to humans with full context
3. **Implement compliance-first audit trails** -- Every decision by every agent and every human is recorded immutably with reasoning, confidence scores, and regulatory citations
4. **Reduce conceptual processing time** -- Demonstrate how the workflow can reduce mortgage application processing from 30-45 days to 7-10 days for standard (high-confidence) applications
5. **Provide a compelling teaching quickstart** -- Rich enough in features (8 agents, multiple external integrations, fraud detection, denial coaching) to be impressive and useful as a learning tool
6. **Enable public-facing AI interactions** -- Show how to safely expose AI capabilities (chat, calculator, rate data) to unauthenticated users with appropriate security controls

## Non-Goals

1. **Production regulatory certification** -- This demonstrates compliance patterns, it is not a certified system
2. **End-user authentication** -- No user registration, password management, or OAuth flows; uses API key authentication
3. **Real credit bureau integration** -- Mocked with realistic synthetic data; real APIs require expensive contracts and PCI compliance
4. **Payment processing** -- The application lifecycle ends at approval or denial
5. **Mobile application** -- Web only, designed for desktop and tablet
6. **Multi-tenancy** -- Single-tenant deployment
7. **Custom ML model training or fine-tuning** -- Uses off-the-shelf LLMs via API
8. **Real-time collaboration** -- UI polls for updates; no live collaborative editing between users
9. **Internationalization** -- English only, US mortgage regulations only
10. **High-availability deployment** -- Basic deployment configuration for demo and development environments

---

## Success Metrics

| Metric | Current Baseline | Target | Measurement Method |
|--------|-----------------|--------|-------------------|
| Time from clone to running system | No quickstart exists | Under 30 minutes | Timed user testing with the local setup procedure |
| Document processing feels responsive | Manual: 3-5 hours per application | Single document processes within a brief wait (under ~10 seconds perceived) | Timed observation during demo application flow |
| Full application processing (happy path) | Manual: days to weeks | Completes within a few minutes without human intervention | End-to-end timing of automated workflow |
| Application detail loads quickly | N/A | Page renders within a typical web interaction pause | Lighthouse or manual timing |
| Concurrent workflows without degradation | N/A | At least 10 simultaneous application workflows | Load observation during parallel processing |
| Audit trail completeness | Fragmented across systems | 100% of agent decisions, human actions, and state transitions recorded | Audit export verification against workflow steps |
| Compliance audit preparation | Hours to days | Complete audit trail exportable in under 5 minutes | Timed export for a sample application |
| Code comprehensibility | No reference exists | Developers report understanding multi-agent patterns after reading code | Developer feedback during workshops |
| Agent decision consistency | Inconsistent human decisions | Same application inputs produce same agent outputs (deterministic given fixed LLM seed) | Repeated processing of identical test cases |

---

## Feature Scope

### Must Have (P0)

- [ ] **Supervisor-worker agent orchestration** -- A supervisor agent that initializes loan processing workflows, dispatches to specialized worker agents in the correct sequence, aggregates results, and makes routing decisions (auto-approve, escalate, deny) based on confidence thresholds
- [ ] **Document processing with vision** -- An agent that classifies uploaded loan documents (W-2, pay stub, tax return, bank statement, appraisal, photo ID) and extracts structured data using a vision-capable model, producing confidence-scored extraction results
- [ ] **Credit analysis** -- An agent that evaluates creditworthiness from credit report data (mocked), analyzing credit score ranges, payment history, derogatory marks, and trends, producing a plain-language summary and risk assessment
- [ ] **Risk assessment** -- An agent that calculates financial risk metrics including DTI ratio, LTV ratio, employment stability scoring, and cross-source income validation, producing an overall risk score with detailed factor breakdown
- [ ] **Compliance checking with retrieval-augmented generation** -- An agent that verifies regulatory compliance by querying a knowledge base of fair lending regulations, generating adverse action notices with specific citations, and verifying audit trail completeness
- [ ] **Persistent workflow checkpointing** -- Workflow state persists across service restarts with no data loss, enabling long-running loan processing to survive infrastructure interruptions
- [ ] **Immutable audit trail** -- Every agent decision, every human review action, and every workflow state transition recorded as an append-only event with timestamp, actor, confidence score, reasoning, and regulatory citations where applicable; immutability enforced at the database level with a separate INSERT-only database role for audit writes, triggers blocking UPDATE/DELETE on audit tables, and event sequence numbers to detect gaps
- [ ] **Confidence-based routing** -- Configurable thresholds that determine whether an application is auto-approved (high confidence), escalated to human review (medium confidence), or denied (low confidence), with all threshold changes logged with user-provided justification (required field)
- [ ] **Role-based access control with three roles** -- `loan_officer` (standard processing, medium-confidence reviews), `senior_underwriter` (all loan officer capabilities plus low-confidence escalations), `reviewer` (all capabilities plus audit export, compliance reports, threshold configuration, knowledge base management)
- [ ] **API key authentication** -- Real authentication from day one using `Authorization: Bearer <role>:<key>` format; system refuses to start in production mode (non-localhost, TLS enabled) when default keys are detected, supports `--allow-default-keys` flag for local development; session tracking for reviewer operations, API key rotation capability, re-authentication required for threshold configuration changes
- [ ] **Application CRUD operations** -- Create, read, update, and list loan applications with proper validation, pagination, and filtering
- [ ] **Document upload and storage** -- Upload, retrieve, and manage loan documents with object storage, supporting common document formats (PDF, images)
- [ ] **Application detail and status UI** -- A web interface showing application details, current processing status, and stage-by-stage progress as agents complete their analysis
- [ ] **Review queue UI** -- Interface for loan officers and senior underwriters to see applications awaiting human review, with filtering by escalation reason and assignment
- [ ] **Agent conflict escalation** -- When agents produce conflicting assessments (e.g., risk says approve but compliance flags an issue), the application is automatically escalated to human review regardless of individual confidence scores
- [ ] **Parallel agent execution** -- After document processing, credit, risk, compliance, and fraud agents execute concurrently to minimize processing time
- [ ] **Seed data and sample documents** -- Diverse test cases including clean approvals, edge cases, denial scenarios, and fraud indicators, so developers can exercise all code paths
- [ ] **PII protection in logs and LLM calls** -- Structured logging with PII redaction pipeline; PII (SSN, financial data, personal information) redacted from application logs, error messages, and observability traces; PII filtering applied before sending data to the observability platform. Document content sent to LLM APIs for extraction is a disclosed, necessary data flow (see Security Considerations > Data Protection)
- [ ] **Human-in-the-loop interrupt and resume** -- Human reviewers can approve, deny, or request additional documents; requesting documents creates a cyclic workflow that returns to document processing when new documents are uploaded; interrupt/resume state transitions designed into the orchestration from Phase 1
- [ ] **Basic fraud detection** -- Income cross-validation across documents (e.g., W-2 income vs. pay stub income vs. tax return income), document type consistency checks (e.g., employer name matches across documents, dates are consistent)

### Should Have (P1)

- [ ] **Advanced fraud detection** -- An agent that identifies suspicious patterns including property flip pattern detection, identity inconsistencies, and PDF metadata examination (creation dates, producer fields) for forgery indicators, with configurable sensitivity
- [ ] **Denial coaching** -- An agent that runs when an application is denied or has low confidence, providing actionable improvement recommendations: DTI improvement strategies, down payment and LTV scenarios, credit score guidance, and what-if calculations using the mortgage calculator
- [ ] **Intake agent with conversational AI** -- A standalone chat agent that answers mortgage questions using retrieval-augmented generation with source citations, provides property data, economic data, and mortgage calculations; serves both public (unauthenticated) and authenticated users
- [ ] **Mortgage calculator** -- A hybrid computation and natural-language component providing monthly payment calculation (PITI: principal, interest, taxes, insurance), total interest over loan life, DTI preview, affordability estimate, amortization schedule, comparison mode (side-by-side scenarios), and auto-populated current rates from external data feeds; available as both a standalone UI widget and a tool the intake agent can invoke
- [ ] **External economic data integration** -- Live mortgage rates and economic indicators (10-year Treasury yield, home price indices) from a public data API, with caching and graceful fallback to last-known values
- [ ] **External property data integration** -- Property data and automated valuation model lookups (mocked by default, with interface for connecting a real API), providing comparable sales and estimated values
- [ ] **Public access tier with rate limiting** -- Unauthenticated access to the intake agent, mortgage calculator, current rates, and limited property lookups, with per-session limits, per-endpoint limits (expensive operations get lower limits), global aggregate limits across all sessions, cost caps, and prompt injection defenses; rate limiting for authenticated users with per-user and per-role limits to prevent abuse from compromised accounts
- [ ] **Streaming chat responses** -- Chat responses from the intake agent appear incrementally as they are generated, providing a responsive conversational experience
- [ ] **Sentiment analysis for intake agent** -- The intake agent detects borrower emotional state and adjusts its tone accordingly (e.g., more reassuring when the user seems anxious)

### Could Have (P2)

- [ ] **Cross-session chat context** -- Authenticated users can reference prior conversations with the intake agent across different sessions
- [ ] **LLM observability dashboard** -- Integration with an observability platform showing workflow traces, LLM call details, token usage, cost tracking, and latency metrics
- [ ] **Audit trail PDF export** -- Export a complete application audit trail as a formatted PDF document including all source documents, agent analyses, human decisions, and regulatory citations
- [ ] **Admin settings interface** -- UI for reviewers to adjust confidence thresholds (with audit trail of changes), manage the compliance knowledge base, and view system configuration
- [ ] **Comprehensive documentation** -- Architecture diagrams, quickstart guide, troubleshooting section, inline code comments explaining multi-agent patterns, and interactive API documentation
- [ ] **Container deployment configuration** -- Deployment configurations for container orchestration platforms, enabling production-like deployment beyond local development
- [ ] **CI pipeline** -- Continuous integration pipeline running linting, type checking, tests, dependency vulnerability scanning, static analysis security testing (SAST), and OWASP LLM Top 10 validation for prompt injection defenses on every pull request
- [ ] **Metrics and health monitoring** -- Structured logging with correlation IDs, health check endpoints for all services, and basic metrics for workflow processing

### Won't Have (this version)

- Production regulatory certification
- Real credit bureau API integration
- Payment processing or loan servicing
- Mobile applications
- Multi-tenancy or tenant isolation
- Custom ML model training or fine-tuning
- Real-time collaborative editing
- Internationalization or multi-language support
- High-availability or multi-region deployment
- End-user registration or OAuth/OIDC authentication
- Automated load testing or performance benchmarking suite
- Notification system (email, SMS) beyond logging

---

## Non-Functional Requirements

### Performance

| Requirement | User-Facing Expectation |
|-------------|------------------------|
| Document processing responsiveness | A single document processes quickly enough that the user does not navigate away -- feels responsive, not instant |
| Full application processing (happy path) | An application submitted with all documents completes automated processing within a few minutes, fast enough to feel like a single work session rather than a batch job |
| Application detail page load | Pages load within a typical web interaction pause -- no perceptible delay for data-heavy views |
| Chat response latency | Responses begin appearing quickly enough to feel conversational, not like waiting for a batch process |
| Concurrent processing | Multiple loan applications can process simultaneously without noticeable degradation to any individual workflow |
| Calculator responsiveness | Mortgage calculations produce results immediately upon input, with no perceptible delay |

### Security

- API key authentication required for all protected endpoints from day one -- not mocked, not deferred
- System refuses to start in production mode (non-localhost, TLS enabled) when default keys are detected; supports `--allow-default-keys` flag for local development
- Secrets never stored in source code; managed via environment variables or secrets management
- PII (SSN, financial data) redacted from application logs, error messages, and observability traces. Document content sent to LLM APIs for extraction is a disclosed data flow; production deployments should evaluate local model alternatives.
- All HTTP traffic over TLS in non-local deployments
- Input validation on all API endpoints -- reject malformed input before it reaches business logic
- Dependency vulnerability scanning in CI pipeline
- Public-tier endpoints protected by per-session, per-endpoint, and global aggregate rate limiting and cost caps to prevent abuse; authenticated users subject to per-user and per-role limits
- Prompt injection defenses for all LLM-facing inputs: input sanitization via secondary LLM classifier to detect injection attempts, system prompt hardening with instruction hierarchy, output validation checking for system prompt leakage and off-topic responses, topic guardrails enforcing mortgage-domain-only scope, validation against OWASP LLM Top 10 test cases
- Uploaded documents validated via file type validation using magic number/MIME detection (not just file extension), maximum file size of 25 MB per document, malformed PDF rejection before processing; virus scanning noted as a production requirement
- Separate access controls for the three roles, enforced at the API layer; session tracking for reviewer operations, re-authentication required for threshold configuration changes

### Auditability

- Every agent decision recorded with timestamp, confidence score, and reasoning narrative
- Every human review recorded with user identity, timestamp, decision, and written rationale
- Every workflow state transition logged with previous state, new state, trigger, and actor
- Audit trail is immutable once written -- append-only, no updates or deletes
- Audit trail exportable with all source documents for regulatory examination
- Regulatory citations in compliance checks traceable to specific document versions in the knowledge base
- Threshold configuration changes logged with old value, new value, who changed it, when, and user-provided justification (required field)

### Reliability

- Workflow resumes from its last checkpoint after a service restart with no data loss
- Database schema changes are idempotent and support rollback
- System degrades gracefully when optional services (caching, observability) are unavailable -- core workflow continues
- Health check endpoints fail if critical dependencies (database, object storage) are unreachable
- Transient failures when calling external LLM APIs are retried with backoff before marking a step as failed
- External data API failures (economic data, property data) fall back to cached or default values without blocking the workflow

### Developer Experience

- Full local development setup completable in under 30 minutes with a single setup command
- README includes architecture overview, quickstart instructions, and troubleshooting for common issues
- API documented via interactive documentation UI
- Code includes inline comments explaining multi-agent patterns, escalation logic, and audit trail design
- Development seed data includes diverse test cases covering approval, denial, escalation, fraud detection, and edge cases

### Observability

- All application logs are structured with a consistent schema
- Every log entry and API response includes a correlation ID for distributed tracing across agent calls
- LLM observability accessible with workflow traces, call details, and cost tracking
- Critical errors logged at appropriate severity levels with actionable context

### Maintainability

- Code follows project style guides
- Test coverage at or above 70% for backend services
- All agents implemented as modular units with consistent interfaces -- adding a new agent should follow an established pattern
- All configuration externalized -- no hardcoded URLs, API keys, thresholds, or environment-specific values in source code

---

## Mocked vs. Real Services

### Mocked Services (with interface for swapping to real)

| Service | What the Mock Provides | Why Mocked |
|---------|----------------------|------------|
| Credit Bureau API | Realistic credit report data with randomized scores, payment history patterns, and derogatory marks | Real APIs require expensive contracts and PCI compliance infrastructure |
| Email / Notification System | Logs notification events to database with full payload (recipient, subject, body) | Avoids SMTP configuration complexity for a quickstart |
| Property Data API (default mode) | Static fixture data with property details, automated valuation model estimates, and comparable sales | Pay-per-lookup pricing; mock provides realistic response structure |
| Employment Verification | Treats uploaded pay stubs and employment documents as authoritative | Real verification requires third-party service integrations |

### Real Services

| Service | Purpose |
|---------|---------|
| LLM APIs (reasoning + vision models) | Document analysis, credit reasoning, compliance checking, risk assessment, fraud detection, intake conversations |
| Relational database with vector extension | All application data, audit events, workflow state, and compliance knowledge base embeddings |
| In-memory data store | Caching for repeated queries, session data, external API response caching, rate limiting counters |
| Object storage | Document uploads (PDFs, images) with S3-compatible interface |
| Federal Reserve Economic Data API | Live mortgage rates (10-year Treasury, home price indices) -- free tier |
| LLM observability platform | Workflow tracing, LLM call details, token usage, cost tracking |

---

## Security Considerations

### Public Access Tier

The system exposes AI capabilities to unauthenticated users. This creates a distinct threat surface:

- **Cost abuse** -- Unauthenticated users generating expensive LLM calls. Mitigated by per-session, per-endpoint, and global aggregate rate limiting and per-session cost caps.
- **Prompt injection** -- Malicious inputs attempting to manipulate LLM behavior. Mitigated by input sanitization via secondary LLM classifier to detect injection attempts, system prompt hardening with instruction hierarchy, output validation checking for system prompt leakage and off-topic responses, topic guardrails enforcing mortgage-domain-only scope, and validation against OWASP LLM Top 10 test cases.
- **Data exfiltration** -- Attempts to extract training data or system prompts through the chat interface. Mitigated by output filtering and monitoring for anomalous response patterns.
- **Denial of service** -- High-volume requests exhausting resources. Mitigated by rate limiting at the API gateway level and session TTL enforcement (4 hours for public sessions).

### Authenticated Tier

- **Credential management** -- API keys must be rotatable; system refuses to start in production mode when defaults are detected (supports `--allow-default-keys` for local development); API key rotation capability with invalidation of prior keys.
- **Role enforcement** -- All permission checks enforced at the API layer, not just the UI. A loan officer cannot access reviewer-only endpoints regardless of how the request is constructed.
- **Session management** -- Authenticated sessions with 90-day TTL. Sessions invalidated on role change or key rotation. Session tracking for reviewer operations; re-authentication required for threshold configuration changes.
- **Audit integrity** -- Audit trail is append-only. No API endpoint exists to modify or delete audit events. Database-level protections: separate INSERT-only database role for audit writes, triggers blocking UPDATE/DELETE on audit tables, event sequence numbers to detect gaps.

### Data Protection

- **PII handling** -- SSN, financial data, and personal information must never appear in application logs, error messages, or observability traces. PII redaction pipeline applied to all log output and observability data before it leaves the application boundary.
- **Document security** -- Uploaded documents stored in object storage with access controlled by the application layer. No direct public URL access to stored documents.
- **LLM data exposure** -- Document content (which may include PII) is sent to external vision models for data extraction as a necessary system function. This is a known, disclosed data flow. PII is redacted from logs, error messages, and observability traces, but document extraction requires the original content. Production deployments should evaluate local model alternatives for document processing to reduce PII exposure to third-party APIs.

### Authentication Approach

API key authentication with format `Authorization: Bearer <role>:<key>`. This is an MVP-appropriate authentication scheme. The product brief notes that production systems would use OpenID Connect with JWT tokens -- that evolution is explicitly out of scope for this version.

---

## Risks & Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| LLM output quality varies across providers and versions | High | High | Design agent prompts to be model-agnostic where possible; include evaluation test cases that validate output quality; log all LLM calls for debugging |
| LLM API costs exceed expectations during development | Medium | Medium | Implement cost tracking via observability; use caching aggressively for repeated queries; mock LLM calls in test environments |
| Document vision model accuracy below 95% target | Medium | High | Build confidence scoring into extraction; low-confidence extractions escalate to human review; track accuracy metrics over time |
| Audit trail storage grows rapidly | Low | Medium | Design audit storage with retention awareness; use efficient serialization; monitor storage growth |
| Public chat interface abused for non-mortgage queries | High | Low | System prompt constrains topic; rate limiting caps cost exposure; monitor for abuse patterns |
| Regulatory knowledge base becomes outdated | Medium | Medium | Knowledge base designed for easy updates; version tracking on all documents; flag when citations reference outdated sources |
| Developer setup takes longer than 30 minutes | Medium | High | Prioritize developer experience in Phase 1; automated setup scripts; comprehensive troubleshooting documentation |
| Complex agent orchestration difficult to debug | High | Medium | LLM observability integration; structured logging with correlation IDs; workflow state inspection tools |
| Mocked services diverge from real API contracts | Low | Medium | Mock implementations share interface definitions with the real service adapters; contract tests validate mock fidelity |

---

## Open Questions

1. **Compliance knowledge base content** -- What specific regulatory documents should be included in the initial knowledge base? At minimum: ECOA, Fair Housing Act, TRID, and relevant CFPB guidance. Need to confirm scope and sourcing.

2. **Confidence threshold defaults** -- What should the initial threshold values be for auto-approve, human review, and denial? These need to be tunable, but the defaults should produce reasonable behavior with the seed data.

3. **Seed data diversity** -- How many sample applications should be included, and what distribution of outcomes (approve, deny, escalate, fraud)? Needs to be diverse enough to exercise all code paths.

4. **Property data API scope** -- When the real property data API is connected, what geographic coverage is expected? Should the mock data cover specific metro areas or be geographically generic?

5. **Knowledge base management UI scope** -- How much of the knowledge base management should be exposed in the admin interface versus handled through direct file/database updates?

6. **Fraud detection sensitivity defaults** -- What should the default sensitivity configuration be? Too sensitive creates false positives that overwhelm the review queue; too lenient defeats the purpose.

7. **Session TTL for authenticated users** -- The brief specifies 90 days. Is this appropriate for a quickstart, or should it be shorter for demo purposes with the option to configure?

---

## Assumptions

1. Developers using this quickstart have intermediate-level experience with Python, container-based development, and REST APIs.
2. LLM API keys will be provided by the developer (not bundled with the quickstart). The system should fail gracefully with clear error messages if keys are missing or invalid.
3. The mocked credit bureau data is realistic enough to demonstrate the full workflow without requiring production-grade synthetic data generation.
4. A single database instance with vector extensions is sufficient for both application data and compliance knowledge base embeddings at quickstart scale.
5. The teaching value of including more agents (fraud detection, denial coaching) outweighs the additional complexity, per stakeholder preference for feature richness.
6. Public-tier rate limiting can be adequately demonstrated with session-based controls without requiring a dedicated rate limiting service.
7. The regulatory knowledge base can be seeded with publicly available regulatory texts (ECOA, Fair Housing Act, CFPB guidance) without licensing issues.
8. The system should function with a single LLM provider configured, with graceful degradation when the preferred provider for a given task is unavailable.

---

## Stakeholder-Mandated Constraints

The following technology and platform requirements were explicitly stated by the stakeholder. They are recorded here and passed to the Architect -- they are NOT product decisions.

| Constraint | Detail | Source |
|-----------|--------|--------|
| Container orchestration platform | OpenShift for deployment, Podman for containers, Helm for orchestration | Product brief section 5 |
| Existing template | Must build on the Red Hat AI Quickstart template (monorepo with React, FastAPI, PostgreSQL, Helm) | Product brief section 5 |
| Agent orchestration framework | LangGraph with persistent checkpointing (PostgresSaver) | Product brief section 5 |
| Hybrid LLM strategy | Best-fit model per task: Claude for reasoning, GPT-4 Vision for document analysis, optional LlamaStack for local/data-residency scenarios. Model version selection is an architecture decision. | Product brief section 5 |
| Database | PostgreSQL with pgvector for application data and RAG embeddings (single database, not a separate vector DB) | Product brief section 5 |
| Build system | Turborepo monorepo | Product brief section 5 |
| Frontend stack | React 19, Vite, TanStack Router, TanStack Query, Tailwind CSS, shadcn/ui | Product brief section 5 |
| Backend framework | FastAPI (async) | Product brief section 5 |
| ORM and migrations | SQLAlchemy 2.0 async, Alembic | Product brief section 5 |
| Caching | Redis | Product brief section 5 |
| Object storage | MinIO (S3-compatible) | Product brief section 5 |
| Testing frameworks | Vitest (UI), Pytest (API/DB) | Product brief section 5 |
| Package managers | pnpm (Node), uv (Python) | Product brief section 5 |
| LLM observability | LangFuse | Product brief section 5 |
| Economic data | FRED API (Federal Reserve Economic Data) | Product brief section 5 |
| Property data | BatchData API (mocked by default) | Product brief section 5 |
| Streaming for chat | SSE streaming for public chat interface | Product brief section 4 / section 11 Phase 3 |

---

## Phasing

### Phase 1: Foundation

**Capability milestone:** A developer can clone the repository, run a single setup command, and see a working application with a basic UI. Phase 1 creates the initial monorepo package structure (packages/ui, packages/api, packages/db). A stub agent processes a submitted application through the supervisor workflow, producing a mock result with an audit trail entry. The orchestration pattern (supervisor dispatches to workers, aggregates results, makes a routing decision) is proven end-to-end with a stub, and workflow state survives a service restart. The orchestration stub includes human interrupt state transitions (approve, deny, request-more-documents) as first-class workflow states. Authentication is enforced on protected endpoints. Structured logging includes a PII redaction pipeline from day one. Audit trail immutability is validated with database-level permissions (INSERT-only role, triggers blocking UPDATE/DELETE). Seed data populates the system with sample applications.

**Features included:** Supervisor-worker agent orchestration (with stub workers, including human interrupt state transitions), persistent workflow checkpointing, immutable audit trail (with database-level enforcement), confidence-based routing (logic only -- exercised with stub confidence values), role-based access control with three roles, API key authentication, application CRUD operations, document upload and storage, application detail and status UI, review queue UI (structure only -- populated in later phases), seed data and sample documents, PII protection log redaction layer

**Key risks:**
- Developer setup taking longer than 30 minutes -- prioritize automation and clear error messages
- Orchestration pattern proving more complex than expected with persistent checkpointing -- prototype the checkpoint-resume cycle early
- Creating the monorepo package structure from the template requires careful scaffolding to avoid rework

### Phase 2: Core AI Agents

**Capability milestone:** The system processes real loan documents through actual AI agents. Document processing uses a vision model to classify and extract data from uploaded PDFs and images. Credit analysis evaluates mocked credit bureau data. Risk assessment calculates DTI, LTV, and employment stability. Compliance checking verifies fair lending requirements against a knowledge base. Basic fraud detection cross-validates income across documents and checks document type consistency. All agents run concurrently after document processing, and their results feed into the supervisor's routing decision. Human reviewers can approve, deny, or request additional documents for escalated applications, creating a cyclic workflow back to document processing. PII redaction is applied to LLM observability traces and error messages. The full automated workflow produces meaningful, explainable results for a standard loan application.

**Features included:** Document processing with vision, credit analysis, risk assessment, compliance checking with retrieval-augmented generation, parallel agent execution, agent conflict escalation, basic fraud detection, human-in-the-loop interrupt and resume, PII protection for LLM calls and observability

**Key risks:**
- Vision model accuracy for document extraction -- confidence scoring and human escalation mitigate poor extraction quality
- RAG retrieval quality for compliance checking -- requires careful knowledge base preparation and embedding strategy
- LLM API costs during development and testing -- caching and mock modes needed for non-integration tests
- Cyclic workflow (request more documents then re-process) adds complexity to state management

### Phase 3a: Core Public Access

**Capability milestone:** The system has a public-facing tier with core functionality. Unauthenticated users can chat with an AI assistant about mortgages, use a mortgage calculator with live rate data from economic data feeds, and receive source-cited answers from the compliance knowledge base. The intake agent answers questions using retrieval-augmented generation and invokes the mortgage calculator as a tool.

**Features included:** Intake agent with conversational AI, mortgage calculator, external economic data integration

**Key risks:**
- Chat quality for edge-case questions -- need clear system prompt boundaries and fallback responses
- External API reliability (economic data) -- graceful fallback to cached values required

### Phase 3b: Public Access Hardening

**Capability milestone:** The public tier is hardened and feature-complete. Property data lookups are available. The chat experience uses streaming responses and adjusts tone based on detected user sentiment. Rate limiting (per-session, per-endpoint, global), prompt injection defenses, and cost caps protect the public tier from abuse.

**Features included:** External property data integration, streaming chat responses, sentiment analysis for intake agent, public access tier with rate limiting (hardened with prompt injection defenses)

**Key risks:**
- Public exposure creates a new attack surface -- rate limiting and prompt injection defenses must be tested thoroughly
- External API reliability (property data) -- graceful fallback to cached values required
- Prompt injection defense testing requires dedicated adversarial testing effort

### Phase 4: Advanced Fraud Detection and Denial Coaching

**Capability milestone:** The fraud detection agent is extended with advanced pattern recognition including PDF metadata forensics, property flip detection, and identity inconsistency analysis with configurable sensitivity. When an application is denied, the denial coaching agent provides actionable improvement recommendations. The review queue is fully functional with filtering and assignment.

**Features included:** Advanced fraud detection, denial coaching

**Key risks:**
- Fraud detection false positive rate -- configurable sensitivity needed to avoid overwhelming the review queue
- Denial coaching recommendations must be genuinely helpful -- requires careful prompt engineering and validation

### Phase 5: Observability, Polish, and Documentation

**Capability milestone:** The system is fully observable, well-documented, and deployment-ready. LLM observability shows workflow traces and cost tracking. Audit trails are exportable as PDF. The admin interface allows threshold configuration with full change tracking. Cross-session chat context lets authenticated users reference prior conversations. CI runs linting, tests, and security scanning on every PR. Container deployment configurations are provided. Documentation covers architecture, quickstart, troubleshooting, and API reference.

**Features included:** Cross-session chat context, LLM observability dashboard, audit trail PDF export, admin settings interface, comprehensive documentation, container deployment configuration, CI pipeline, metrics and health monitoring

**Key risks:**
- Documentation scope is large -- prioritize quickstart guide and architecture overview first
- PDF export for audit trails involves complex formatting with mixed content types
- Cross-session context adds complexity to the chat experience -- may need to scope down if time-constrained

### Phase 6: Extensions (Post-MVP)

**Capability milestone:** Performance optimization, accessibility improvements, post-MVP security hardening, optional real API integrations (property data with live API keys), and local model support for data-residency scenarios. This phase is explicitly post-MVP and will be scoped based on learnings from Phases 1-5.

**Features included:** Performance optimization, accessibility audit, additional security hardening, real property data API integration, local model support exploration

**Key risks:**
- Scope will depend heavily on what Phases 1-5 reveal about where the system needs improvement
- Local model support may require significant architecture changes depending on model serving infrastructure

---

## Completion Criteria

The system is considered complete (MVP) when:

1. A developer can clone the repository, run the setup command, and have all services running locally within 30 minutes
2. A loan application with uploaded documents can be processed through the core agents (document, credit, risk, compliance, supervisor) with correct routing. When fraud detection and denial coaching are enabled, the full 7-agent workflow (document, credit, risk, compliance, fraud, supervisor, denial coaching) produces correct results.
3. The public chat interface answers mortgage questions with source citations, provides live rate data, and runs mortgage calculations
4. Human reviewers can approve, deny, or request more documents for escalated applications, and the cyclic workflow functions correctly
5. Every agent decision and human action is recorded in the immutable audit trail with confidence scores and reasoning
6. All three roles (loan_officer, senior_underwriter, reviewer) have correctly enforced permissions at the API level
7. The fraud detection agent flags applications with suspicious patterns (income discrepancies, PDF metadata anomalies)
8. Public access is protected by rate limiting and prompt injection defenses
9. LLM observability shows workflow traces and cost tracking for all agent calls
10. Backend test coverage is at or above 70%
11. README, API documentation, and architecture overview are complete and accurate
12. All seed data test cases produce expected outcomes (approval, denial, escalation, fraud flag)

---

## RICE Prioritization Summary

The following table summarizes the RICE scoring used to inform the MoSCoW classification above. Reach is scored as proportion of personas impacted. Impact uses the standard 0.25-3 scale. Confidence reflects certainty in the estimates. Effort is in relative person-months.

| Feature | Reach | Impact | Confidence | Effort | RICE Score | Priority |
|---------|-------|--------|------------|--------|------------|----------|
| Supervisor-worker orchestration | 1.0 | 3.0 | 100% | 2.0 | 1.50 | P0 |
| Document processing with vision | 0.8 | 3.0 | 80% | 2.0 | 0.96 | P0 |
| Credit analysis | 0.8 | 2.0 | 90% | 1.0 | 1.44 | P0 |
| Risk assessment | 0.8 | 2.0 | 90% | 1.0 | 1.44 | P0 |
| Compliance checking with RAG | 0.8 | 3.0 | 80% | 2.0 | 0.96 | P0 |
| Persistent checkpointing | 1.0 | 3.0 | 90% | 1.5 | 1.80 | P0 |
| Immutable audit trail | 0.8 | 3.0 | 100% | 1.5 | 1.60 | P0 |
| Confidence-based routing | 1.0 | 3.0 | 90% | 1.0 | 2.70 | P0 |
| RBAC (three roles) | 0.8 | 2.0 | 100% | 1.0 | 1.60 | P0 |
| API key authentication | 1.0 | 2.0 | 100% | 0.5 | 4.00 | P0 |
| Application CRUD | 1.0 | 2.0 | 100% | 1.0 | 2.00 | P0 |
| Document upload/storage | 0.8 | 2.0 | 100% | 1.0 | 1.60 | P0 |
| Application detail UI | 0.8 | 2.0 | 100% | 1.5 | 1.07 | P0 |
| Review queue UI | 0.6 | 2.0 | 90% | 1.0 | 1.08 | P0 |
| Agent conflict escalation | 0.6 | 3.0 | 80% | 0.5 | 2.88 | P0 |
| Parallel agent execution | 1.0 | 2.0 | 90% | 1.0 | 1.80 | P0 |
| Seed data | 1.0 | 2.0 | 100% | 0.5 | 4.00 | P0 |
| Basic fraud detection | 0.8 | 2.0 | 90% | 1.0 | 1.44 | P0 |
| Advanced fraud detection | 0.6 | 2.0 | 80% | 2.0 | 0.48 | P1 |
| Denial coaching | 0.6 | 2.0 | 70% | 1.5 | 0.56 | P1 |
| Intake agent (conversational) | 0.6 | 2.0 | 80% | 2.5 | 0.38 | P1 |
| Mortgage calculator | 0.6 | 2.0 | 90% | 1.5 | 0.72 | P1 |
| Economic data integration | 0.6 | 1.0 | 90% | 1.0 | 0.54 | P1 |
| Property data integration | 0.4 | 1.0 | 80% | 1.0 | 0.32 | P1 |
| Human-in-the-loop interrupt/resume | 0.8 | 3.0 | 80% | 2.0 | 0.96 | P0 |
| Public access with rate limiting | 0.6 | 2.0 | 80% | 1.5 | 0.64 | P1 |
| Streaming chat responses | 0.6 | 1.0 | 90% | 1.0 | 0.54 | P1 |
| Sentiment analysis | 0.4 | 0.5 | 60% | 1.0 | 0.12 | P1 |
| Cross-session chat context | 0.4 | 1.0 | 70% | 1.5 | 0.19 | P2 |
| LLM observability dashboard | 0.6 | 1.0 | 80% | 1.0 | 0.48 | P2 |
| Audit trail PDF export | 0.4 | 2.0 | 80% | 1.5 | 0.43 | P2 |
| Admin settings interface | 0.4 | 1.0 | 80% | 1.5 | 0.21 | P2 |
| Comprehensive documentation | 1.0 | 2.0 | 90% | 2.0 | 0.90 | P2 |
| Container deployment config | 0.4 | 1.0 | 90% | 1.0 | 0.36 | P2 |
| CI pipeline | 0.6 | 1.0 | 90% | 0.5 | 1.08 | P2 |
| PII protection in logs/LLM | 0.6 | 2.0 | 80% | 1.0 | 0.96 | P0 |
| Health monitoring/metrics | 0.6 | 1.0 | 90% | 1.0 | 0.54 | P2 |

Note: Some features classified as P1 despite lower RICE scores due to stakeholder preference for feature richness (fraud detection, denial coaching, sentiment analysis) and the teaching value of demonstrating specific patterns (streaming, public access). CI pipeline and PII protection were originally classified P2 as they were seen as polish items; PII protection has been promoted to P0 per review findings identifying the contradiction between unconditional NFRs ("never log PII") and Phase 5 delivery. Human-in-the-loop was promoted to P0 because completion criteria and the core value proposition depend on it.

---

## Next Steps

1. **Architect** -- Takes this product plan and the stakeholder-mandated constraints to design the system architecture: component structure, data flow, integration patterns, and technology decisions with trade-off analysis.

2. **Requirements Analyst** -- Takes this product plan and the architecture to create detailed user stories with Given/When/Then acceptance criteria for each feature, organized by the phases defined above.

3. **Project Manager** -- Takes all upstream artifacts (product plan, architecture, requirements) to create the work breakdown with sized tasks, dependencies, and parallelization opportunities for each phase.
