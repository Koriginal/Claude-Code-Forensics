# Atomic Analysis: QueryEngine.ts

[ **中文版** ](../zh/QueryEngine.ts.md) | [ **English Version** ]

## 1. Class Role & Responsibility
The `QueryEngine` class is the central orchestrator of the conversation lifecycle. It bridges the gap between raw user input, model reasoning (sampling), and state persistence.

## 2. Key Member Analysis

*   **`transcript`**: A reactive message history store. It implements a linked-list-like structure for the conversation, allowing for efficient insertions and history pruning.
*   **`toolUseContext`**: A dependency-injected sandbox that provides tools with specialized access to the environment (Bash, File System) while maintaining strict permission boundaries.

## 3. Core Method: `submitMessage`

This is the primary entry point for starting a new reasoning round.
1.  **State Prep**: It captures the current UI state and appends the user's message to the transcript.
2.  **Generator Initialization**: It spawns a `queryLoop` (see `query.ts`) and wraps it in an event emitter to push updates back to the TUI.
3.  **Handoff**: It yields management of the execution flow to the asynchronous generator pattern.

## 4. Engineering Highlights
*   **XML Generation**: Contains optimized logic for converting complex JSON tool definitions into a compact XML format, which is the preferred structure for Anthropic base models.
*   **Permission Hooking**: Implements a middleware pattern that intercepts hazardous tool calls, triggering the `UserApproval` UI before proceeding.

## 5. Implementation Notes
Found in `src/QueryEngine.ts`. The class uses a "Controller" pattern, ensuring that the UI (React components) never directly manipulates the conversation history or tool execution logic.
