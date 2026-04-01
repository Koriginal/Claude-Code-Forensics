# Lesson 01: System Architecture & Design Paradigms

[ **中文版** ](../zh/architecture_overview.md) | [ **English Version** ]

## 1. The Core Challenge: Why a Bespoke Architecture?
Most CLI tools are stateless and request-response based. Claude Code, however, is a **long-lived Agentic system**. It must maintain state, handle multi-round reasoning, coordinate external tools, and keep the UI responsive—all within a single terminal session.

## 2. Layered Architecture Dissection

### 2.1 Interaction Layer (src/components & src/hooks)
*   **Ink-based TUI**: Uses React-like reconciliation to manage terminal output.
*   **Reactive Hooks**: Components like `PromptInput` and `LogMessages` subscribe to the `AppStateStore` for real-time updates.

### 2.2 Reasoning Kernel (The "Brain")
*   **QueryEngine**: Manages the conversation transcript, tool definitions, and permission contexts.
*   **Query Loop (`query.ts`)**: An asynchronous state machine that drives the Agent's lifecycle.

### 2.3 Environmental Adaptor (Services)
*   **Tool Executor**: Bridges the gap between AI intent and OS-level operations (Bash, File System, LSP).
*   **Bridge & MCP**: Extends the Agent's capabilities through remote protocols and standardized tool interfaces.

## 3. The "Async Stream" Paradigm
One of the most critical design decisions is the use of `AsyncGenerators` for the query loop.
*   **Why?** Traditional `Promise` patterns block the UI until the entire task is complete.
*   **The Benefit**: The Generator allows the system to `yield` intermediate events (e.g., "Thinking", "Calling Tool", "Streaming Partial Text") back to the TUI, ensuring the user is never left in the dark.

## 4. Design Patterns in Practice
*   **Atomized State**: Instead of a monolithic Redux-like store, it uses specialized stores to minimize re-renders.
*   **Capability-based Security**: Tool access is gated by a dedicated `PermissionContext`, following the principle of least privilege.

## 5. Summary
Understanding this architecture is the key to extending Claude Code. In the next lesson, we will see how this complex system bootstraps from a single CLI command.
