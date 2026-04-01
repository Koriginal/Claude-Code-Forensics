# Atomic Analysis: Tool.ts

[ **中文版** ](../zh/Tool.ts.md) | [ **English Version** ]

## 1. Role: The Action Contract
`Tool.ts` defines the interface and type system for every capability available to the Agent. It ensures that "Intelligence" (Text) can be safely converted into "Influence" (Operations).

## 2. Key Interface Analysis: `Tool<T>`

The `Tool` interface is a generic type where `T` is a Zod schema.
*   **`name` & `description`**: These strings are crucial; they are what the model uses to decide *which* tool to pick.
*   **`inputSchema`**: A Zod object used for pre-execution validation.
*   **`call`**: The core execution logic. It receives validated parameters and a `ToolUseContext`.
*   **`render`**: A unique feature of Claude Code. Tools can provide their own React/Ink components to render their results beautifully in the terminal (e.g., file diffs, progress bars).

## 3. The `buildTool` Factory
Instead of raw object creation, most tools use the `buildTool` helper.
*   **Boilerplate reduction**: It provides default implementation for permissions and error handling.
*   **Type Safety**: It infers the argument types from the Zod schema, providing full TypeScript intellisense for the `call` implementation.

## 4. Permission Integration
Tool definitions can include a `permissionRequirement` field. This interacts with the global `PermissionContext` to determine if a tool is "Always Allow," "Prompt," or "Restricted."

## 5. Summary
`Tool.ts` is the standard by which the Agent interacts with the world. By enforcing a strict contract here, Claude Code avoids the common "hallucination" problems where a model tries to call a tool with the wrong arguments.
