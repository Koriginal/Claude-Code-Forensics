# Atomic Analysis: query.ts (The Reasoning Loop)

[ **中文版** ](../zh/query.ts.md) | [ **English Version** ]

## 1. Role: The "Reactive Heartbeat"
While `QueryEngine` manages the data, `query.ts` implements the actual execution logic. It is the home of the `queryLoop`, an `AsyncGenerator` that drives the agent's multi-turn behavior.

## 2. The `queryLoop` Lifecycle

The logic is implemented as a while-loop that yields events to the caller:
1.  **`start_turn`**: Sets up the token budget and initial context.
2.  **Sampling**: Calls the Anthropic Claude API. It handles the low-level HTTP streaming and parses partial JSON/XML fragments.
3.  **Tool Dispatching**: Scans the response for tool calls. It orchestrates the execution of multiple tools in parallel (where safe) or sequentially.
4.  **Autocompact**: A critical governance step that prevents "Context Explosion" by summarizing history before reaching token limits.

## 3. Engineering Highlights

*   **Incremental Streaming**: The loop supports `yield` of partial text chunks, allowing the TUI to render response updates with 10-20ms latency.
*   **Retry State Machine**: Contains a sophisticated backoff strategy for handling 5xx errors, rate limits (429), and transient network interruptions.
*   **Event Typing**: Uses a strict discriminated union for `QueryEvent` (e.g., `thought`, `tool_use`, `progress`), ensuring that the UI can render each phase with pixel-perfect accuracy.

## 4. Logic Constraints
The implementation enforces **"Model-Guided Termination."** The loop only ends when the model explicitly returns an `end_turn` indicator or when a fatal error (like a permission denial) occurs.

## 5. Summary
`query.ts` is the most performance-critical file in the codebase. Every ms spent in this loop adds to the perceived latency of the Agent's "intelligence."
