# Lesson 04: Tool Contracts & Sandboxed Execution

[ **中文版** ](../zh/tool_system.md) | [ **English Version** ]

## 1. Defining "Agency": From Text to Action
Tools (like `ls`, `grep`, `edit`) are the sensory and motor organs of Claude Code. They are not loosely defined; they follow a strict technical contract.

## 2. The Tool Contract (`src/Tool.ts`)

Claude Code uses **Zod** as its primary verification layer.
*   **The Schema**: Every tool defines a `ZodObject` that describes its expected parameters (e.g., `path`, `content`).
*   **Dynamic Alignment**: This schema is converted to XML and sent to the AI. The AI "sees" the exact types and descriptions, ensuring it never hallucinates invalid parameters.
*   **Input Validation**: Before execution, the system runs `schema.parse(params)`, rejecting invalid requests before they even touch the OS.

## 3. Sandboxed Execution Context

Tools don't run in a vacuum. They are provided with a `ToolUseContext`:
*   **Dependency Injection**: Instead of reaching for global state, tools use the `bash`, `fs`, and `prompt` services passed into them.
*   **Scope Isolation**: Tools are limited to their specific domain. For example, the `grep` tool shouldn't have the power to spawn a web server.
*   **Progress Tracking**: Tools can report real-time progress (e.g., "Scanning 340 files...") back to the UI.

## 4. Permission Escalation & Governance

Not all tools are equal. Claude Code implements a **Risk-Based Authorization** model:
*   **Read-Only Tools**: Generally approved by default (e.g., `ls`).
*   **Write/Execute Tools**: Triggers a `UserApproval` prompt. The system intercepts the tool's execution and waits for a physical "Permit" keypress.
*   **Session-wide Delegation**: Users can grant temporary "auto-approval" for specific tool patterns to reduce friction.

## 5. Summary
By combining strict schemas with sandboxed execution, Claude Code creates a safe environment for an autonomous agent. In Lesson 05, we will explore how all these backend events are rendered beautifully in the terminal.
