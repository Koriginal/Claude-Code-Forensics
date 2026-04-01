# Lesson 03: Reasoning Kernel & Context Governance

[ **中文版** ](../zh/query_engine_and_loop.md) | [ **English Version** ]

## 1. The Core Loop: The "Autonomous Heartbeat" of the Agent
The true magic of Claude Code lies in its `queryLoop`. Unlike a simple request/response, the Agent enters an autonomous state where it can think, act, and observe recursively.

## 2. Decision State Machine (`query.ts`)

### 2.1 The Cycle Phases
1.  **Preparation**: Gathering current environment markers (Git status, file tree, system time).
2.  **Sampling**: Sending the constructed context to the Claude API.
3.  **Observation**: Parsing the AI's response for `text` or `tool_use`.
4.  **Reaction**: Executing tools or requesting user input, then feeding the results back.

### 2.2 The Autocompact Service
In long-lived sessions, the **Context Window** becomes a bottleneck. Claude Code implements an "Elastic Context" strategy:
*   **Threshold Detection**: When tokens exceed a predefined budget (e.g., 80% of the window), the system pauses.
*   **Recursive Summarization**: It asks the model to "compact" the previous conversation history into a concise summary.
*   **Transcript Pruning**: Old messages are discarded, replaced by the summary, effectively resetting the token count while preserving essential intent.

## 3. The QueryEngine (`src/QueryEngine.ts`)

The `QueryEngine` acts as the **Context Architect**. It is responsible for:
*   **Message Orchestration**: Maintaining the message history in a structured format.
*   **System Prompt Injection**: Dynamically building the system instructions (Rules, Tools, OS info).
*   **Persistence**: Auto-saving the conversation state to prevent data loss.

## 4. Engineering Deep Dive: Error Recovery
The reasoning kernel includes a "Backoff & Retry" mechanism for API failures and a "User Intervention" trigger when the Agent gets stuck in a logic loop.

## 5. Summary
The `queryLoop` is what transforms a chatbot into a real Agent. In Lesson 04, we will examine the **Tool System**—the "hands" that allow the Agent to interact with the physical world.
