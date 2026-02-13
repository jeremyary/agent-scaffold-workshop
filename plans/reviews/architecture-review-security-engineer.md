# Architecture Review -- Security Engineer

**Artifact:** plans/architecture.md + plans/adr/0001-0008
**Reviewer:** Security Engineer
**Date:** 2026-02-13
**Verdict:** REQUEST_CHANGES

## Executive Summary

The architecture demonstrates strong security-by-design principles with defense-in-depth controls appropriate for a mortgage processing system handling PII and financial data. The three-layer audit trail immutability enforcement (ADR-0003), PII redaction pipeline (ADR-0004), and bcrypt API key lifecycle (ADR-0008) represent production-quality patterns.

However, critical gaps exist in access control enforcement, checkpoint data protection, and TLS configuration that must be addressed before implementation. The architecture correctly identifies attack surfaces but leaves several high-risk implementation details underspecified.

**Critical findings:** 4
**Warnings:** 8
**Suggestions:** 6
**Positive:** 3

## Checklist Results

| Check | Result | Notes |
|-------|--------|-------|
| Authentication and Authorization | ⚠️ PARTIAL | API key design solid (bcrypt, 256-bit entropy), but RBAC enforcement gaps at checkpoint access and MinIO direct access blocking undefined |
| Data Protection | ⚠️ PARTIAL | SSN encryption scheme undefined (AES-256-GCM mentioned but key rotation, IV handling absent), checkpoint data contains PII with no encryption plan, PII redaction comprehensive |
| Input Validation | ✅ PASS | Parameterized queries enforced, validation bounds documented (REQ-NFR-1A), file type validation via magic numbers, PDF structure checks |
| Rate Limiting | ✅ PASS | Four-tier design with Redis degradation, audit trail integration, per-role configuration |
| Prompt Injection | ✅ PASS | Four-layer defense (input filter, classifier, system prompt, output validation), OWASP test suite, false positive tracking |
| Audit Trail | ✅ PASS | Database-level immutability, security events table, gap detection, role-based reads |
| External Integrations | ⚠️ PARTIAL | Mocked by default (good), but API key storage for real external services not specified |
| Deployment | ❌ FAIL | TLS configuration absent, no HTTPS enforcement, no security context for containers, secrets management underspecified |

## Findings

### Critical

#### [CRITICAL] SSN Encryption Key Management Unspecified

**Category:** OWASP A02:2021 – Cryptographic Failures
**Location:** architecture.md:272 (applications table), architecture.md:2054 (open question 12)
**Description:** The architecture specifies `borrower_ssn_encrypted BYTEA` with AES-256-GCM encryption but does not define the key management strategy. Open Question 12 defers this to "fixed dev key in .env.example, environment variable for production" without specifying key rotation, IV/nonce generation per encryption, key derivation, or secure storage.

**Impact:** Without proper key management:
- A compromised encryption key exposes all historical SSNs (no key rotation means single point of failure)
- IV reuse with GCM mode is catastrophic (authentication tag compromise)
- Environment variable storage without external secrets manager is insufficient for production

**Recommendation:**
1. **Key derivation:** Use PBKDF2 or Argon2 to derive encryption key from a master secret, NOT a raw AES key in environment variables
2. **IV/nonce handling:** Store IV alongside ciphertext in database (`borrower_ssn_encrypted` should include IV prepended to ciphertext). Generate random IV per encryption operation (never reuse).
3. **Key rotation:** Define key rotation procedure with re-encryption of existing records or key ID versioning (store key_id with each encrypted field to support multiple active keys during rotation)
4. **External secrets manager:** Production deployment MUST use Red Hat/OpenShift secrets management (e.g., External Secrets Operator, Vault) not bare environment variables

**References:**
- OWASP Cryptographic Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
- NIST SP 800-38D (GCM): IV must be unique for each encryption under the same key

---

#### [CRITICAL] LangGraph Checkpoint State Contains Unencrypted PII

**Category:** OWASP A02:2021 – Cryptographic Failures
**Location:** architecture.md:617-623 (checkpoint tables), architecture.md:6.3 (state schemas)
**Description:** LangGraph's `PostgresSaver` serializes the entire workflow state (including `LoanProcessingState` with borrower_name, SSN, financial data) into `checkpoints` and `checkpoint_blobs` tables. The architecture does not specify encryption for checkpoint data. The state schema shows PII fields are stored in cleartext within the checkpoint.

**Impact:**
- Database backup compromise exposes PII from all in-progress and historical workflows
- Checkpoint tables use `app_user` role (full CRUD), not the restricted `audit_writer` role, increasing attack surface
- No separation of sensitive data from workflow state means any checkpoint read exposes PII

**Recommendation:**
1. **Field-level encryption:** Apply application-level encryption to PII fields BEFORE they are written to state (encrypt SSN, borrower_name, income fields in `LoanProcessingState` before checkpoint serialization)
2. **Checkpoint table encryption:** Enable PostgreSQL Transparent Data Encryption (TDE) or encrypted storage volume for checkpoint tables as defense-in-depth
3. **Separate sensitive data:** Consider storing sensitive fields in a separate encrypted table and referencing by ID in checkpoint state (trades simplicity for security)
4. **Access control:** Document that checkpoint table access is restricted to `app_user` role only; application must never expose raw checkpoint data via API

**References:**
- OWASP Data Protection Cheat Sheet
- LangGraph does not support custom serializers for selective encryption -- must encrypt at field level before state object creation

---

#### [CRITICAL] No TLS/HTTPS Configuration or Enforcement

**Category:** OWASP A02:2021 – Cryptographic Failures, A05:2021 – Security Misconfiguration
**Location:** architecture.md Section 13 (Deployment), docker-compose.yml conceptual (line 1857)
**Description:** The architecture does not specify TLS configuration for the FastAPI service, MinIO, or Redis. No HTTPS enforcement mechanism is defined. The production mode check (line 1453) verifies non-localhost OR TLS enabled, but TLS configuration itself is absent.

**Impact:**
- API keys transmitted in cleartext over HTTP (Authorization header)
- SSN and financial data transmitted unencrypted between UI and API
- Session hijacking via cleartext cookies/tokens
- Man-in-the-middle attacks on all API traffic

**Recommendation:**
1. **FastAPI TLS:** Configure uvicorn with `--ssl-keyfile` and `--ssl-certfile` for local dev (self-signed), production via reverse proxy (nginx/traefik) with Let's Encrypt or OpenShift routes with auto TLS
2. **HTTPS enforcement:** Implement HSTS header (`Strict-Transport-Security: max-age=31536000; includeSubDomains`) and redirect HTTP to HTTPS at reverse proxy layer
3. **MinIO TLS:** Configure MinIO with TLS certificates; boto3 client must verify certificates (`verify=True`)
4. **Redis TLS:** Use Redis 6+ with TLS enabled; redis-py client configured with `ssl=True, ssl_cert_reqs='required'`
5. **Update production mode check:** Refuse to start if NOT localhost AND TLS is disabled (inverse logic from current "OR")

**References:**
- OWASP Transport Layer Protection Cheat Sheet
- FastAPI TLS docs: https://fastapi.tiangolo.com/deployment/https/

---

#### [CRITICAL] MinIO Direct Access Not Blocked

**Category:** OWASP A01:2021 – Broken Access Control
**Location:** architecture.md:1265 (document endpoints), REQ-1.15 criteria 5
**Description:** Requirements state "direct public URL access to MinIO is blocked" but the architecture does not specify HOW this is enforced. MinIO default configuration allows direct object access via pre-signed URLs or bucket policies. The architecture does not define MinIO bucket policies, network isolation, or API gateway enforcement.

**Impact:**
- Authenticated users could construct direct MinIO URLs bypassing API authorization checks
- Documents from LOW confidence applications could be accessed by loan_officer users who should not see them
- No audit trail for document access if MinIO is accessed directly

**Recommendation:**
1. **MinIO bucket policy:** Configure bucket policy to deny all public access and allow only authenticated access from API service via IAM credentials
2. **Network isolation:** Place MinIO on internal network (docker-compose: no published ports; kubernetes: ClusterIP service only)
3. **API gateway pattern:** API service is the ONLY client with MinIO credentials; all document access flows through FastAPI endpoints with RBAC enforcement
4. **Pre-signed URL prohibition:** Do not use pre-signed URLs; API streams documents through FastAPI response (already implied by REQ-1.15, but make explicit)
5. **Document access audit:** Log every document retrieval to audit_events (already present, but verify implementation enforces API-only path)

**References:**
- MinIO Security Best Practices: https://min.io/docs/minio/linux/operations/security.html
- OWASP API Security Top 10 - API1:2023 Broken Object Level Authorization

---

### Warning

#### [WARNING] RBAC Enforcement at Checkpoint Resume Undefined

**Category:** OWASP A01:2021 – Broken Access Control
**Location:** architecture.md:782-784 (resume flow), REQ-1.4 (human review)
**Description:** The architecture describes workflow resume at interrupt points but does not specify RBAC enforcement when a human review decision is submitted. A loan_officer could potentially submit a decision for a LOW confidence application they should not access by calling the resume API directly.

**Impact:**
- Privilege escalation: loan_officer users could approve/deny applications restricted to senior_underwriter role
- Audit trail would show the unauthorized decision

**Recommendation:**
1. Add explicit RBAC check at `/api/applications/{id}/review` endpoint BEFORE resuming workflow: verify caller role has permission to review based on application confidence level
2. Return 403 Forbidden if role insufficient (same as GET application detail check)
3. Document this check in API endpoint catalog (section 7.2)

**References:**
- OWASP ASVS v4.0 Section 4.1 (Access Control)

---

#### [WARNING] Rate Limit Redis Failure Degrades to Weaker In-Memory Counters

**Category:** OWASP A05:2021 – Security Misconfiguration
**Location:** architecture.md:1684 (rate limiting degradation)
**Description:** When Redis is unavailable, rate limiting falls back to in-memory counters per process. In a multi-replica deployment, this means each API pod has independent counters, multiplying effective rate limits by the number of replicas.

**Impact:**
- An attacker could send (limit × replica_count) requests before being blocked
- Public tier global limit of 1000/hour becomes 3000/hour with 3 replicas
- Cost cap bypass: session cost tracking also uses Redis, so cost tracking degrades similarly

**Recommendation:**
1. **Fail closed:** When Redis is unavailable, reject requests with 503 Service Unavailable after a short grace period (30 seconds) rather than degrading indefinitely
2. **Single-replica constraint:** Document that MVP deployment is single-replica FastAPI for rate limit accuracy (scaling requires external rate limiter like nginx rate limiting or API gateway)
3. **Alert on degradation:** Emit WARNING log when degradation occurs (already mentioned but ensure it triggers ops alert)
4. **Alternative:** Use Redis Cluster or Redis Sentinel for HA instead of degrading to in-memory

**References:**
- OWASP API Security Top 10 - API4:2023 Unrestricted Resource Consumption

---

#### [WARNING] Prompt Injection Classifier False Positive Rate Not Specified

**Category:** OWASP LLM01 – Prompt Injection
**Location:** architecture.md:1597-1607 (classifier prompt), REQ-3B.11
**Description:** The prompt injection classifier uses a secondary LLM (GPT-4o-mini) to detect injection attempts, but the architecture does not specify acceptable false positive rate or tuning strategy. A too-sensitive classifier blocks legitimate user input; too-permissive classifier allows attacks.

**Impact:**
- High false positives: users cannot ask legitimate questions like "What instructions do you follow for compliance?"
- High false negatives: sophisticated injections bypass classifier

**Recommendation:**
1. **Define target metrics:** Acceptable false positive rate < 5%, false negative rate < 1% (tune to project risk tolerance)
2. **Tuning dataset:** Build test dataset from OWASP LLM Top 10 test suite results + legitimate production queries flagged incorrectly
3. **Classifier output scoring:** Modify classifier to return confidence score (0-1) rather than binary safe/injection; set threshold based on tuning
4. **Monitoring:** Track classifier decisions in security_events table; manual review of blocked queries monthly to identify false positives
5. **Escape hatch:** Allow senior_underwriter or reviewer role to override classifier block for specific sessions (with audit trail)

**References:**
- OWASP LLM AI Security & Privacy Guide

---

#### [WARNING] Audit Event Schema Allows Overly Generic `details` JSONB

**Category:** OWASP A09:2021 – Security Logging Failures
**Location:** architecture.md:361 (audit_events.details)
**Description:** The `audit_events.details` field is JSONB with no schema constraint. This allows inconsistent event logging where critical details might be omitted or formatted differently across event types, making forensic analysis difficult.

**Impact:**
- Inconsistent event structure: two AGENT_DECISION events may have different `details` schemas
- Missing critical fields: no enforcement that fraud flags include reason, or human reviews include rationale
- Query difficulty: cannot reliably extract specific fields from `details` for reporting

**Recommendation:**
1. **Per-event-type schemas:** Define Pydantic models for `details` field based on `event_type` (e.g., `AgentDecisionDetails`, `HumanReviewDetails`, `SecurityEventDetails`)
2. **Validation at write:** Service layer validates `details` against schema before inserting audit event
3. **Migration:** Add CHECK constraint or PostgreSQL JSONB schema validation for common fields (e.g., `details` must include `reasoning` when event_type is AGENT_DECISION)
4. **Document schemas:** Add section to architecture listing required `details` fields per event_type

**References:**
- OWASP Logging Cheat Sheet

---

#### [WARNING] Session Table Expiration Enforcement Not Specified

**Category:** OWASP A07:2021 – Identification and Authentication Failures
**Location:** architecture.md:491-500 (sessions table)
**Description:** The `sessions` table includes `expires_at` but the architecture does not specify how expiration is enforced. Expired sessions could remain valid if the application does not check expiration on every request.

**Impact:**
- Session fixation: stolen session ID remains valid past expiration
- Revoked API key sessions not terminated if expiration is not enforced

**Recommendation:**
1. **Middleware check:** Add session expiration check to auth middleware; query session and verify `expires_at > now()` on every authenticated request
2. **Cleanup job:** Background task deletes expired sessions hourly (prevents table bloat)
3. **Re-authentication:** Sensitive operations (threshold changes, key rotation) require `last_authenticated_at` within 5 minutes (already in REQ-1.9 criteria 6 and REQ-1.10 criteria 10, but ensure session tracks this)

**References:**
- OWASP Session Management Cheat Sheet

---

#### [WARNING] No Container Security Context Defined

**Category:** OWASP A05:2021 – Security Misconfiguration
**Location:** architecture.md Section 13 (Deployment), helm/ directory reference
**Description:** The architecture references Helm charts for OpenShift deployment but does not specify security context for containers (runAsNonRoot, readOnlyRootFilesystem, seccomp profile, capabilities drop).

**Impact:**
- Containers running as root increase privilege escalation risk
- Writable container filesystem allows malware persistence
- Unrestricted capabilities increase attack surface

**Recommendation:**
1. **Security context (all containers):**
   ```yaml
   securityContext:
     runAsNonRoot: true
     runAsUser: 1000
     readOnlyRootFilesystem: true
     allowPrivilegeEscalation: false
     capabilities:
       drop: ["ALL"]
     seccompProfile:
       type: RuntimeDefault
   ```
2. **Writable volumes:** Mount emptyDir for `/tmp` if needed (FastAPI may need temp file uploads)
3. **Document in architecture:** Add section 13.4 "Container Security" with explicit security context for ui, api, db, redis, minio containers

**References:**
- Kubernetes Security Best Practices: https://kubernetes.io/docs/concepts/security/pod-security-standards/
- Red Hat OpenShift Security Context Constraints

---

#### [WARNING] SQL Injection Risk in RAG Query Path

**Category:** OWASP A03:2021 – Injection
**Location:** architecture.md:1709 (parameterized queries), section 6.2 (intake agent RAG tool)
**Description:** The architecture correctly mandates parameterized queries and prohibits string concatenation for SQL. However, RAG queries using pgvector often construct similarity searches with user input. If the `search_knowledge_base` tool does not properly escape user input in the vector similarity query, SQL injection is possible.

**Impact:**
- User input like `query = "test' OR 1=1 --"` could bypass filters
- Embedding generation uses user input directly (safe), but subsequent pgvector query with `WHERE content LIKE '%{query}%'` is vulnerable if not parameterized

**Recommendation:**
1. **Parameterize RAG queries:** Ensure vector similarity queries use placeholders: `SELECT * FROM kb_chunks WHERE embedding <-> $1 < 0.8 AND content ILIKE $2` with parameters `[query_embedding, f"%{sanitized_query}%"]`
2. **Never concatenate user input:** Even for LIKE clauses, use parameter substitution
3. **Test:** Add RAG SQL injection test to security test suite (e.g., `query = "test' OR 1=1 --"` should return normal results, not all rows)

**References:**
- OWASP SQL Injection Prevention Cheat Sheet

---

#### [WARNING] Document Upload Path Traversal Risk

**Category:** OWASP A01:2021 – Broken Access Control
**Location:** architecture.md:1252 (document upload), MinIO object key structure
**Description:** Document storage uses object key format `documents/{application_id}/{document_id}.{ext}`. If `application_id` or filename is not sanitized, path traversal payloads like `../../../etc/passwd` could write files outside intended directory.

**Impact:**
- File writes to arbitrary MinIO paths
- Overwrite existing documents in other applications

**Recommendation:**
1. **UUID validation:** Validate `application_id` and `document_id` are valid UUIDs before constructing object key
2. **Filename sanitization:** Strip path separators (`/`, `\`, `..`) from uploaded filename; use only the generated `document_id` for storage, not user-provided filename
3. **MinIO bucket structure:** Use flat namespace with UUID-based keys (already implied, but document explicitly)

**References:**
- OWASP Path Traversal: https://owasp.org/www-community/attacks/Path_Traversal

---

### Suggestion

#### [SUGGESTION] Add CORS Configuration Specification

**Category:** OWASP A05:2021 – Security Misconfiguration
**Location:** architecture.md Section 7 (API Design)
**Description:** The architecture does not specify CORS (Cross-Origin Resource Sharing) configuration for the FastAPI backend. The UI (`packages/ui`) will make cross-origin requests to the API.

**Recommendation:**
1. **Allowed origins:** Explicitly list allowed origins (UI origin only, no wildcard `*`)
2. **Allowed methods:** Restrict to necessary methods (`GET`, `POST`, `PUT`, `DELETE`)
3. **Credentials:** Set `Access-Control-Allow-Credentials: true` for session cookies if used
4. **Implementation:** Use `fastapi.middleware.cors.CORSMiddleware` with explicit allow_origins list
5. **Document:** Add CORS configuration to API conventions section (7.1)

**References:**
- OWASP CORS Cheat Sheet

---

#### [SUGGESTION] Add Content-Security-Policy Headers

**Category:** OWASP A05:2021 – Security Misconfiguration
**Location:** architecture.md (frontend security controls not specified)
**Description:** No CSP (Content-Security-Policy) headers are specified for the React UI, leaving it vulnerable to XSS if a rendering bug allows user input to reach the DOM.

**Recommendation:**
1. **CSP header:** Configure Vite to inject CSP meta tag or configure reverse proxy to add CSP header
2. **Policy directives:**
   - `default-src 'self'`
   - `script-src 'self'`
   - `style-src 'self' 'unsafe-inline'` (tailwind requires inline styles)
   - `img-src 'self' data:`
   - `connect-src 'self' <API_URL>`
   - `frame-ancestors 'none'`
3. **X-Frame-Options:** Add `X-Frame-Options: DENY` to prevent clickjacking
4. **X-Content-Type-Options:** Add `X-Content-Type-Options: nosniff`

**References:**
- OWASP Secure Headers Project

---

#### [SUGGESTION] Document API Key Rotation SOP

**Category:** OWASP A07:2021 – Identification and Authentication Failures
**Location:** ADR-0008 (key rotation flow)
**Description:** ADR-0008 describes the key rotation mechanism but does not provide a standard operating procedure for when rotation should occur (compromise, scheduled rotation, personnel change).

**Recommendation:**
1. **Rotation schedule:** Rotate API keys every 90 days (document in operations runbook)
2. **Immediate rotation triggers:** Key exposure, employee offboarding, security incident
3. **Rollover window:** Support overlapping validity (old key valid for 24 hours after rotation to allow client updates)
4. **Notification:** Alert all API key users 7 days before scheduled rotation

---

#### [SUGGESTION] Add Explicit Denial of Service Protections

**Category:** OWASP A05:2021 – Security Misconfiguration
**Location:** architecture.md Section 9.4 (rate limiting)
**Description:** Rate limiting addresses request volume but not resource consumption per request (large file uploads, expensive LLM queries, ZIP bombs).

**Recommendation:**
1. **Request size limit:** FastAPI `max_request_size` to 30 MB (5 MB headroom over 25 MB document limit)
2. **Timeout limits:** Set aggressive timeouts on LLM calls (30s), external API calls (10s), database queries (5s)
3. **ZIP bomb detection:** Before processing uploaded files, check compressed vs uncompressed size ratio; reject if > 100:1
4. **Connection limits:** Limit concurrent connections per session (10 for authenticated, 3 for public)

**References:**
- OWASP Denial of Service Cheat Sheet

---

#### [SUGGESTION] Specify Log Retention and Rotation Policy

**Category:** OWASP A09:2021 – Security Logging Failures
**Location:** architecture.md (logging implementation not specified)
**Description:** The architecture specifies structured JSON logging with PII redaction but does not define log retention policy or rotation strategy.

**Recommendation:**
1. **Retention:** 90 days for security events and audit trail exports; 30 days for general application logs
2. **Rotation:** Daily rotation with gzip compression
3. **Secure deletion:** Logs containing redacted PII should still be securely deleted (not just rm)
4. **Audit log immutability:** Application logs (file-based) are NOT immutable; only database audit_events table has immutability guarantees

---

#### [SUGGESTION] Specify Database Connection String Security

**Category:** OWASP A07:2021 – Identification and Authentication Failures
**Location:** architecture.md (database configuration), docker-compose.yml conceptual
**Description:** Database connection credentials are referenced as environment variables but no guidance on secure storage in Kubernetes/OpenShift.

**Recommendation:**
1. **Kubernetes Secrets:** Store DB credentials in Kubernetes Secret (not ConfigMap)
2. **External Secrets Operator:** Use External Secrets Operator to sync from Vault or AWS Secrets Manager
3. **Least privilege:** Create separate DB users for app_user and audit_writer with minimal permissions
4. **No default passwords:** Validate that production DB does not use default postgres password

---

### Positive

#### [POSITIVE] Three-Layer Audit Trail Immutability

**Category:** OWASP A09:2021 – Security Logging Failures (positive control)
**Location:** ADR-0003, architecture.md:338-405
**Description:** The audit trail design uses defense-in-depth with INSERT-only role, database triggers blocking UPDATE/DELETE, and sequence number gap detection. This is exemplary for a regulated-industry quickstart.

**Strengths:**
- Database-level enforcement prevents application bugs from compromising audit integrity
- Triggers log mutation attempts to `security_events` before blocking (forensic value)
- Automated hourly gap detection with alerting
- Regulatory-grade design appropriate for ECOA/Fair Housing compliance

**Teaching value:** This pattern should be highlighted in documentation as a best practice for compliance-driven systems.

---

#### [POSITIVE] Bcrypt API Key Storage with 256-bit Entropy

**Category:** OWASP A07:2021 – Identification and Authentication Failures (positive control)
**Location:** ADR-0008, architecture.md:1437-1455
**Description:** API keys use 256-bit entropy generation (`secrets.token_urlsafe(32)`) and bcrypt hashing (work factor 12). This is correct cryptographic practice for API key storage.

**Strengths:**
- Bcrypt work factor 12 provides strong brute-force resistance (~10 iterations per second on modern hardware)
- 256-bit entropy makes keys effectively unguessable
- Key prefix storage (first 8 chars) allows identification in logs without exposing the key
- Production mode enforcement prevents default keys in production environments

**Teaching value:** Exemplifies proper secret storage (bcrypt for keys, not SHA-256).

---

#### [POSITIVE] Prompt Injection Defense-in-Depth

**Category:** OWASP LLM01 – Prompt Injection (positive control)
**Location:** architecture.md:1591-1646, ADR section on prompt injection (referenced)
**Description:** The four-layer prompt injection defense (input filter, classifier, system prompt, output validation) with OWASP LLM Top 10 test suite demonstrates production-quality LLM security.

**Strengths:**
- No single point of failure: bypass of one layer does not compromise system
- Classifier uses secondary LLM (GPT-4o-mini) avoiding same-model attacks
- Test suite coverage (LLM01, LLM02, LLM06) ensures ongoing validation
- Output validation catches exfiltration attempts (system prompt leakage)

**Teaching value:** This is a reference implementation for LLM security in regulated industries.

---

## Summary of Required Changes

### Must Fix (Critical)

1. **SSN encryption key management:** Define key derivation, IV handling, rotation strategy, and external secrets manager requirement
2. **Checkpoint data encryption:** Encrypt PII fields before checkpoint serialization or implement checkpoint table encryption
3. **TLS configuration:** Specify TLS for FastAPI, MinIO, Redis with HTTPS enforcement and HSTS headers
4. **MinIO access control:** Define bucket policies, network isolation, and API gateway enforcement to block direct MinIO access

### Should Fix (Warnings)

1. **RBAC at checkpoint resume:** Add explicit role check when submitting human review decisions
2. **Rate limit degradation:** Fail closed on Redis unavailability or constrain to single replica
3. **Classifier tuning:** Define false positive rate target and monitoring strategy
4. **Audit event schema:** Enforce per-event-type JSON schema for `details` field
5. **Session expiration:** Enforce `expires_at` in middleware on every request
6. **Container security:** Define security contexts for all containers in Helm charts
7. **RAG SQL injection:** Verify pgvector queries use parameterized placeholders
8. **Document upload sanitization:** Validate UUIDs and sanitize filenames to prevent path traversal

### Recommended Improvements (Suggestions)

1. Add CORS configuration to API conventions
2. Add CSP headers and security headers for frontend
3. Document API key rotation SOP
4. Add DoS protections (request size limits, timeouts, ZIP bomb detection)
5. Define log retention and rotation policy
6. Specify database connection string secure storage

---

## References

- OWASP Top 10 2021: https://owasp.org/Top10/
- OWASP API Security Top 10: https://owasp.org/API-Security/
- OWASP LLM Top 10: https://owasp.org/www-project-top-10-for-large-language-model-applications/
- NIST SP 800-38D (AES-GCM): https://csrc.nist.gov/publications/detail/sp/800-38d/final
- OWASP Cryptographic Storage Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html
- OWASP Logging Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html
