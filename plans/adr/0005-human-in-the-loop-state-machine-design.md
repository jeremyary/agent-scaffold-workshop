# ADR-0005: Human-in-the-Loop State Machine Design

## Status
Accepted

## Context
Human-in-the-loop (HITL) is a P0 feature and central to the system's value proposition. When AI confidence is insufficient, the workflow must pause, present full context to a human reviewer, and resume based on the human's decision. The reviewer can approve, deny, or request additional documents (creating a cyclic workflow back to document processing).

The key design questions are:
1. How is the workflow paused and resumed?
2. Where does the human decision enter the system?
3. How is the cyclic workflow (request documents -> re-process) managed?

LangGraph provides built-in interrupt/resume capabilities via its checkpointing mechanism. The question is whether to use LangGraph's native approach or implement a custom solution.

## Options Considered

### Option 1: Custom interrupt via polling
- **Pros:** No dependency on LangGraph interrupt mechanism; simple to understand
- **Cons:** Requires custom polling loop; workflow must be restarted from a checkpoint rather than resumed in-place; more code to maintain; loses LangGraph's built-in state management for interrupts

### Option 2: LangGraph native interrupt with checkpoint-based resume
- **Pros:** Uses LangGraph's built-in `interrupt()` function; state is automatically checkpointed at the interrupt point; resume is a simple `graph.ainvoke()` with the same thread_id; human decision is injected by updating the checkpoint state before resume; cyclic workflows handled naturally by LangGraph edge routing
- **Cons:** Couples HITL design to LangGraph's interrupt API; if LangGraph changes its interrupt mechanism, this code must change; interrupt mechanism is less transparent than explicit state management

### Option 3: Separate human review service with event-driven resume
- **Pros:** Decouples human review from the workflow engine; could support multiple review UIs; event-driven architecture
- **Cons:** Over-engineering for MVP; adds message broker dependency; more complex failure modes; teaching value is lower (hides the LangGraph pattern)

## Decision
**Option 2: LangGraph native interrupt with checkpoint-based resume.**

This is the most natural fit for the LangGraph-based architecture and provides the best teaching value for the quickstart.

**Interrupt mechanism:**
- The `human_review` node calls LangGraph's `interrupt()` function, which pauses the workflow and checkpoints the current state
- The `await_documents` node similarly calls `interrupt()` when the human requests additional documents
- The application status is updated to reflect the interrupt state (AWAITING_HUMAN_REVIEW or AWAITING_DOCUMENTS)

**Resume mechanism:**
- When a human submits a decision via the API, the system:
  1. Validates the decision (role permissions, rationale requirements)
  2. Writes an audit event for the human decision
  3. Updates the LangGraph state with the human decision via `graph.update_state()`
  4. Resumes the workflow with `graph.ainvoke(None, config={"configurable": {"thread_id": thread_id}})`
- LangGraph picks up from the interrupt point with the updated state and routes to the appropriate next node

**Cyclic workflow:**
- When the human selects REQUEST_MORE_DOCUMENTS, the graph routes to `await_documents`
- When new documents are uploaded, the system resumes the workflow
- The graph routes from `await_documents` back to `document_processing`
- Only newly uploaded documents are processed (tracked via `new_document_ids` in state)
- After document processing, all parallel agents re-run (new `workflow_run` number)
- The supervisor makes a fresh routing decision

**State transitions are designed into the graph from Phase 1**, even though full human review UI is completed later. In Phase 1, the HITL states exist in the state machine, and stub workers produce results that may trigger escalation. The API endpoints for submitting human decisions are available from Phase 1.

## Consequences

### Positive
- Uses LangGraph's native capabilities, demonstrating the intended pattern for HITL in LangGraph (high teaching value)
- Automatic checkpointing at interrupt points ensures no state is lost
- Resume is simple -- no custom polling or restart logic
- Cyclic workflow (request documents -> re-process) maps naturally to graph edges
- HITL state transitions are exercisable from Phase 1, even before real agents are implemented

### Negative
- Coupled to LangGraph's interrupt API (acceptable -- LangGraph is a hard constraint)
- The interrupt mechanism is somewhat opaque -- developers must understand LangGraph internals to debug HITL issues
- State update before resume requires understanding of LangGraph's checkpoint format

### Neutral
- The thread_id = application_id mapping provides a clean lookup between the application model and the LangGraph workflow
- Multiple document resubmission cycles are handled by incrementing workflow_run, which allows tracking agent results per cycle
