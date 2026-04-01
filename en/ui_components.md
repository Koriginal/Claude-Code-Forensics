# UI Component Architecture: Building a Rich TUI

[ **中文版** ](../zh/ui_components.md) | [ **English Version** ]

## 1. Philosophy: Declarative Terminal UI
Claude Code uses **Ink** to build its interface, treating the terminal standard output as a rendering target similar to the Web DOM.

## 2. Key UI Components (`src/components/`)

### 2.1 `PromptInput`
The "Command Center" of the CLI.
*   **Auto-Complete**: Integrates with the `BashService` to provide path and command suggestions.
*   **Syntax Highlighting**: Real-time coloring of user-typed slash commands.

### 2.2 `MessageLog` & `TranscriptGenerator`
Responsible for rendering the conversation history.
*   **Chunk Rendering**: Optimized for streaming; it can render partial AI thoughts as they arrive.
*   **Themed Output**: Supports different ANSI color profiles based on the user's terminal theme.

### 2.3 `ToolInspector`
A specialized view for reviewing and approving tool calls.
*   **Diff View**: Uses `cli-diff` to show proposed file changes in a side-by-side or unified format.
*   **Permission Gate**: A high-priority component that captures keyboard focus when an approval is required.

## 3. Interaction Patterns

*   **Focus Management**: Since terminals have no mouse, `main.tsx` manages a complex focus state machine to ensure the user's cursor is always where it belongs.
*   **Responsive Layout**: Uses Flexbox-like properties (via Ink) to reflow text and components when the terminal window is resized.

## 4. Engineering Pointers
*   **`useViewport`**: A custom Hook that provides the current terminal width and height to all child components.
*   **Memoization**: Extensive use of `React.memo` to prevent expensive re-renders of long conversation transcripts.

## 5. Summary
The UI component library of Claude Code is what gives it its professional, "premium" feel. By leveraging React's component model, the TUI achieves a complexity that would be nearly impossible to manage with raw escape codes.
