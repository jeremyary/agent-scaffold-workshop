# ADR-0002: Dual LLM Provider Strategy

## Status
Accepted

## Context
The stakeholder mandates a hybrid LLM strategy: Claude for reasoning tasks, GPT-4 Vision for document analysis. The system needs to function even when a developer has only one provider's API key configured. The system also needs an embedding model for RAG, and a lightweight classifier for prompt injection detection.

Key constraints:
- Developers may only have one API key (Anthropic OR OpenAI, not both)
- Document extraction quality may differ between vision models
- RAG requires a consistent embedding model (cannot mix models for the same knowledge base)
- Cost varies significantly between providers and model sizes

## Options Considered

### Option 1: Hard provider requirements per task
- **Pros:** Optimal quality -- each task uses the best model for it
- **Cons:** System does not function with a single API key; developers must procure both keys before running the quickstart; reduces accessibility

### Option 2: Primary provider per task with automatic fallback
- **Pros:** Optimal quality when both keys available; functional with single key; graceful degradation; developers can get started with one key and add the second later
- **Cons:** Fallback may have different quality characteristics; need to document quality differences; LLM service layer more complex

### Option 3: Single provider only (stakeholder chooses one)
- **Pros:** Simplest; no fallback logic; one API key required
- **Cons:** Cannot demonstrate hybrid LLM strategy, which is a key teaching pattern; loses vision model advantage for document extraction

## Decision
**Option 2: Primary provider per task with automatic fallback.**

Each task has a primary provider and a fallback. At startup, the system checks which API keys are configured and selects providers accordingly. If only one provider is available, all tasks use that provider (with logged warnings about potential quality differences for document extraction).

The LLM service layer exposes a factory function that returns the appropriate model for a given task:

```python
def get_model(task: str) -> BaseChatModel:
    """Return the best available model for the given task."""
    primary = TASK_PRIMARY_PROVIDER[task]
    fallback = TASK_FALLBACK_PROVIDER[task]

    if is_provider_available(primary):
        return create_model(primary, TASK_MODEL[task])
    elif is_provider_available(fallback):
        logger.warning(f"Using fallback provider for {task}")
        return create_model(fallback, TASK_FALLBACK_MODEL[task])
    else:
        raise ConfigurationError(f"No LLM provider available for {task}")
```

**Embedding model:** OpenAI `text-embedding-3-small` is the only supported embedding model for MVP. If the OpenAI key is not configured, RAG functionality is disabled with a clear error message. This is documented as a hard requirement.

**Exception:** If neither API key is configured, the system refuses to start with a clear error message listing which keys are missing and which features they enable.

## Consequences

### Positive
- Developers can start with a single API key (lower barrier to entry)
- System demonstrates the hybrid LLM pattern when both keys are available
- Quality degrades gracefully rather than failing completely

### Negative
- LLM service layer is more complex (provider selection logic, availability checks)
- Document extraction with Claude vision may produce different accuracy than GPT-4V -- this must be documented
- RAG has a hard dependency on OpenAI for embeddings (MVP limitation)

### Neutral
- Cost tracking in LangFuse correctly attributes costs to the actual provider used, regardless of which was primary
- Test fixtures can mock LLM responses regardless of provider
