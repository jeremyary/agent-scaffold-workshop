# Requirements Review -- Security Engineer

**Artifact:** plans/requirements.md
**Reviewer:** Security Engineer
**Date:** 2026-02-13
**Verdict:** REQUEST_CHANGES

## Findings

### Critical

#### C1: PII redaction implementation details missing

**Location:** REQ-1.19 (lines 299-311), REQ-1.20 (lines 312-323)

The requirements specify that PII must be redacted from logs and observability traces, but do not specify WHICH fields constitute PII beyond examples (SSN, full_name, property_address, financial_data). In a mortgage application context, PII includes: Social Security Numbers, full names, dates of birth, property addresses, employer names and addresses, bank account numbers, credit card numbers, phone numbers, email addresses, driver's license numbers (from photo IDs), income amounts, and credit scores.

**Impact:** Without an exhaustive PII field list, implementers will miss redaction targets. The product plan states "PII (SSN, financial data, personal information) must never appear in application logs, error messages, or observability traces." Incomplete redaction creates legal liability for data exposure.

**Recommendation:** Add a new requirement (REQ-1.19.5 or REQ-NFR-6) that enumerates all PII fields in the data model and specifies the redaction pattern for each (e.g., SSN -> "***-**-1234", full names -> "***", addresses -> "*** [city, state]"). Reference this exhaustive list in REQ-1.19, REQ-1.20, and any other redaction-related acceptance criteria.

**References:** OWASP A02:2021 Cryptographic Failures

---

#### C2: Input validation lacks specific bounds and patterns (REQ-NFR-1)

**Location:** REQ-NFR-1 (lines 1244-1255)

The requirement specifies "all input fields are validated against expected types, formats, and ranges" but does not define those ranges. Critical validation rules missing:

- **loan_amount**: Must be positive, but what is the maximum?
- **interest_rate**: Must be positive, reasonable range (e.g., 0.01% - 25%)?
- **property_value**: Must be positive, reasonable maximum?
- **down_payment_amount**: Must be non-negative, cannot exceed property_value
- **SSN format**: REQ-1.11.2 validates format XXX-XX-XXXX, but does not reject obviously invalid SSNs (e.g., 000-00-0000, 666-xx-xxxx, 9xx-xx-xxxx are invalid per SSA rules)
- **String fields**: Maximum length of 1000 characters mentioned, but no minimum length for required text fields
- **SQL injection defense**: No requirement explicitly states that parameterized queries are mandatory

**Impact:** Insufficient input validation is OWASP Top 10 #03 (Injection). Missing numeric bounds allows denial-of-service via absurdly large values. Missing SSN validation allows submission of known-invalid SSNs.

**Recommendation:** Add a new requirement (REQ-NFR-1A) with a table specifying field names, data types, min/max values, regex patterns, and cross-field constraints. Explicitly require parameterized queries for all database operations.

**References:** OWASP A03:2021 Injection

---

#### C3: Audit trail immutability enforcement incomplete (REQ-1.7)

**Location:** REQ-1.7 (lines 114-125)

The requirement specifies INSERT-only role and triggers blocking UPDATE/DELETE, but does not specify:

1. **Trigger logging**: Should attempts be logged before raising an exception? Logging is critical for detecting malicious behavior.
2. **Sequence gap detection automation**: REQ-1.7.4 mentions gap detection but does not specify whether automated (scheduled job) or manual. For regulatory compliance, automated gap detection with alerting is necessary.
3. **Read permissions**: Should all authenticated users read the full audit trail, or only the `reviewer` role?

**Impact:** Incomplete immutability enforcement weakens audit integrity. If UPDATE/DELETE attempts are not logged, attackers can probe without detection. If gaps are not automatically detected, missing events may go unnoticed until regulatory examination.

**Recommendation:** Add acceptance criteria for trigger attempt logging (log to security_events table before raising exception), role-based read permissions on audit_events, and automated hourly gap detection with alerting.

**References:** OWASP A09:2021 Security Logging and Monitoring Failures

---

### Warning

#### W1: API key rotation mechanism underspecified (REQ-1.10)

**Location:** REQ-1.10 (lines 160-173)

REQ-1.10.7 states key rotation invalidates the old key and terminates sessions, but does not specify: key generation method (cryptographically secure random generation, minimum entropy), key storage (hashed before storage or plaintext), rotation audit trail, or rotation UI re-authentication requirement.

**Impact:** If API keys are stored in plaintext, database compromise exposes all keys. If key generation is weak, attackers can brute-force keys. If rotation is not audited, malicious key changes go undetected.

**Recommendation:** Add acceptance criteria requiring bcrypt hashing of stored keys, 256-bit entropy key generation, audit events for rotation, and re-authentication before rotation.

**References:** OWASP A07:2021 Identification and Authentication Failures

---

#### W2: Prompt injection defenses lack testing requirements (REQ-3B.9-3B.11)

**Location:** REQ-3B.9 (lines 862-873), REQ-3B.10 (lines 874-885), REQ-3B.11 (lines 886-897)

The requirements specify multiple defense layers but do not specify: specific test cases that must pass, acceptable false positive rate, classifier model selection, or bypass update mechanism without code deployment.

**Impact:** Without defined test cases, prompt injection defenses may be incomplete. Without monitoring for bypasses, attackers can exploit gaps.

**Recommendation:** Add a new requirement (REQ-3B.12) for a prompt injection test suite enumerating specific OWASP LLM Top 10 test cases and requiring a false positive rate below 2%.

**References:** OWASP LLM01: Prompt Injection

---

#### W3: Adverse action notice generation lacks compliance verification (REQ-2.14)

**Location:** REQ-2.14 (lines 498-509)

The requirement specifies notice content but does not specify: delivery method, timing requirement (ECOA requires 30 days), content verification against ECOA required elements, or plain language verification.

**Impact:** Failure to deliver adverse action notices within 30 days violates ECOA. Notices lacking required content violate ECOA.

**Recommendation:** Add acceptance criteria for delivery method, 24-hour delivery queue, ECOA element checklist (specific reasons, credit report notification, additional information request rights, creditor info).

**References:** ECOA 15 U.S.C. 1691(d), OWASP A04:2021 Insecure Design

---

#### W4: Document upload validation lacks virus scanning (REQ-1.14)

**Location:** REQ-1.14 (lines 220-232)

File type validation and size limits are specified, but the product plan notes "virus scanning noted as a production requirement." No requirement exists for virus scanning, even as a deferred Phase 6 item.

**Impact:** Without virus scanning, malicious files could exploit PDF parser or image processing vulnerabilities.

**Recommendation:** Add a deferred requirement (REQ-1.14A) for virus scanning via ClamAV with 400 Bad Request on detection and security audit event logging. Note Phase 6 deferral with file type/size validation as partial mitigation.

**References:** OWASP A06:2021 Vulnerable and Outdated Components

---

#### W5: Rate limiting lacks IP-based limits (REQ-3B.3-3B.6)

**Location:** REQ-3B.3 (lines 778-789), REQ-3B.4 (lines 791-801), REQ-3B.5 (lines 803-813), REQ-3B.6 (lines 815-825)

Per-session, per-endpoint, and global aggregate rate limits are specified, but no IP-based rate limits. An attacker can bypass session-based limits by creating many sessions from the same IP.

**Impact:** Without IP-based limits, an attacker can create thousands of sessions and exhaust global limits, denying service to legitimate users.

**Recommendation:** Add REQ-3B.5A for IP-based rate limits (100 requests/hour per IP across all sessions), with 429 response and security event logging.

**References:** OWASP A04:2021 Insecure Design

---

### Suggestion

#### S1: Application creation should validate SSN uniqueness (REQ-1.11)

REQ-1.11 validates SSN format but does not check for duplicate SSNs. Add acceptance criteria for duplicate detection (409 Conflict) or explicit allowance of multiple applications per SSN with linking.

---

#### S2: Application retrieval should log access for audit (REQ-1.12)

In regulated industries, PII access should be logged. Add audit events for APPLICATION_ACCESSED with user identity and timestamp.

---

#### S3: Document retrieval should support range requests (REQ-1.15)

For large documents near the 25 MB limit, HTTP range requests improve resilience for interrupted downloads.

---

#### S4: Calculator inputs should validate against injection (REQ-3A.3)

Ensure all calculator inputs are coerced to numeric types and never passed to eval(), exec(), or shell commands.

---

#### S5: CI SAST should specify tools per language (REQ-5.15)

Specify Bandit for Python and Semgrep or ESLint security rules for JavaScript/TypeScript to ensure both stacks are covered.

---

### Positive

#### P1: Database-level audit trail immutability enforcement (REQ-1.7)

INSERT-only roles and triggers blocking UPDATE/DELETE go beyond application-level controls. This is a security best practice for regulated industries where audit trails are legal evidence.

#### P2: API key authentication required from day one (REQ-1.10)

Real authentication in Phase 1, with production mode refusing to start with default keys, is a secure-by-default pattern. The `--allow-default-keys` flag balances developer convenience with production security.

#### P3: PII redaction enforced in Phase 1, not deferred (REQ-1.19)

PII redaction as a Phase 1 requirement ensures all logging code is written with redaction awareness, reducing technical debt and compliance risk.

#### P4: Layered prompt injection defenses (REQ-3B.9-3B.11)

Three-layer defense (input sanitization, system prompt hardening, output validation) mirrors security best practices for traditional injection attacks and addresses OWASP LLM Top 10 #01.

#### P5: Correlation IDs for distributed tracing (REQ-NFR-3)

Mandatory correlation IDs across logs, audit events, and observability traces enable end-to-end traceability for security investigations and compliance audits.
