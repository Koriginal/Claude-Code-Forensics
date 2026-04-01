# Atomic Analysis: main.tsx

[ **中文版** ](../zh/main.tsx.md) | [ **English Version** ]

## 1. Role: The UI Grand Central
`main.tsx` is the root of the React/Ink tree. It is where the entire terminal UI is assembled and where the application's lifecycle is managed.

## 2. Component Hierarchy

The root component, usually `App`, wraps several critical providers:
*   **`AppStateProvider`**: Provides the reactive store to all sub-components.
*   **`QueryEngineContext`**: Injects the reasoning engine into the UI.
*   **`ViewportProvider`**: Tracks the terminal window size and reflows the UI when the user resizes their terminal.

## 3. Rendering The "Main Loop"
Unlike a standard web app that renders a page, `main.tsx` renders a **Stream of Logs**:
*   It subscribes to the `Transcript` through a `useLogMessages` Hook.
*   Iterates through the messages and renders specialized components for `ToolUse`, `AssistantText`, and `UserPrompt`.

## 4. Graceful Shutdown & Cleanup
This file also manages the **Termination Logic**:
*   Intercepts `Ctrl+C` (SIGINT) to ensure that pending tool calls (like file writes) are finished safely before exiting.
*   Performs terminal "Cleanup" (restoring the cursor and returning to the normal buffer).

## 5. Summary
`main.tsx` is the glue between the high-level React UI and the low-level TUI rendering engine. It is the conductor that ensures the entire system plays in harmony.
