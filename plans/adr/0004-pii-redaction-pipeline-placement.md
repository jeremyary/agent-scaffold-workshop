# ADR-0004: PII Redaction Pipeline Placement

## Status
Accepted

## Context
The product plan requires PII (SSN, financial data, personal information) to be redacted from logs, error messages, and observability traces. This was promoted to P0 during product plan review because the original P2 classification contradicted unconditional NFRs stating PII must "never" appear in logs.

The key design question is: at what layers should PII redaction be applied, and when should each layer be introduced?

There is a deliberate exception: document content sent to LLM APIs for data extraction (the vision model) contains PII by necessity -- the model needs the original document to extract data. This is a disclosed data flow, not a redaction failure.

## Options Considered

### Option 1: Single redaction layer at log output only
- **Pros:** Simple; one implementation; catches most PII exposure
- **Cons:** Does not cover LangFuse traces (PII would appear in observability platform); does not address PII in error objects before they become log entries

### Option 2: Redaction at data ingestion (redact PII before it enters the system)
- **Pros:** PII never exists in memory in cleartext
- **Cons:** Breaks functionality -- agents need real SSNs for validation, real income figures for calculations; would require constant encryption/decryption; impractical for a system that processes financial documents

### Option 3: Three-layer redaction (logs, observability traces, error context)
- **Pros:** Comprehensive coverage; each layer addresses a different exposure surface; layers can be introduced incrementally across phases
- **Cons:** Three implementations to maintain; potential for inconsistency between layers if patterns diverge

## Decision
**Option 3: Three-layer redaction, introduced incrementally.**

- **Layer 1 (Phase 1): Log output.** A Python `logging.Filter` applied globally to all loggers. Uses regex pattern matching to detect and replace PII patterns before log entries are emitted. This includes third-party library logs.

- **Layer 2 (Phase 2): LLM observability traces.** A custom LangFuse callback handler that wraps the standard handler and applies the same PII redaction patterns to prompts and responses before they are sent to LangFuse. Introduced in Phase 2 because that is when LLM calls begin.

- **Layer 3 (Phase 1): Error context.** Error messages logged by the application (not error responses to authenticated users) are redacted. The API may return PII to authenticated, authorized users (e.g., showing the applicant's name in a detail view), but the log entry for that API response is redacted.

All three layers share a common `PIIRedactionService` that defines the patterns and replacements. This service is the single source of truth for what constitutes PII and how it is replaced, ensuring consistency.

## Consequences

### Positive
- PII never appears in log files or observability platforms from Phase 1 onward
- The common PIIRedactionService ensures pattern consistency across all three layers
- Incremental introduction aligns redaction with when each exposure surface becomes active
- Demonstrates a production-quality approach to PII handling (teaching value)

### Negative
- Three integration points (logging filter, LangFuse callback, error handler) increase surface area for bugs
- Regex-based PII detection may produce false positives (e.g., a 9-digit number that is not an SSN) or false negatives (unusual PII formats)
- Must be tested carefully to ensure redaction does not corrupt log messages needed for debugging

### Neutral
- The deliberate exception for LLM document extraction calls is documented and disclosed, not a gap in the pipeline
- Authenticated API responses to authorized users are NOT redacted (users have permission to see the data they requested)
