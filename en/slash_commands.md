# Lesson 07: Slash Commands & Plugin Architecture

[ **中文版** ](../zh/slash_commands.md) | [ **English Version** ]

## 1. The Challenge: Meta-Operations Without AI Interference
Slash Commands (e.g., `/help`, `/config`, `/compact`) are the mechanism for users to perform administrative or "meta" tasks without injecting them into the AI's reasoning context.

## 2. Plugin Architecture (`src/commands/`)

### 2.1 The Registry Pattern (`src/commands/index.ts`)
The system doesn't import every command at startup. Instead, it uses **Dynamic Scanning and Lazy Loading**:
*   **The Command Interface**: Every command must follow the `Command` contract, defining its name, description, and an async `load()` function.
*   **On-Demand Loading**: The full JSX and business logic for a command are only imported when the user actually types the slash prefix. This keeps the CLI's memory footprint lean.

### 2.2 Execution Categories
1.  **Local-JSX Commands**: e.g., `/status`. These return a React component that renders a complex interactive UI within the TUI.
2.  **Pure Functional Commands**: e.g., `/clear`. These execute a simple logic block (like resetting the state store) without needing a complex UI view.

## 3. Case Studies

### 3.1 `/help` (Dynamic Documentation)
The help command isn't a static text file. It dynamically queries the `CommandRegistry` and `ToolRegistry` to generate a live, responsive list of all available actions.

### 3.2 `/config` (Live Configuration)
This is a rich-interaction component. It integrates directly with `useAppState`, allowing configuration changes to propagate instantly to the `QueryEngine` for the next sampling round.

## 4. Engineering Pointers
*   **`slashCommandParsing.ts`**: Understand how regex is used to strip command words from raw terminal input before they reach the reasoning engine.
*   **Skill Integration**: Some commands are also exposed as "Skill Tools," allowing the AI itself to suggest using a slash command to the user.

## 5. Summary
Slash commands provide a secondary, structured control plane for the CLI. In Lesson 08, we will explore the **Daemon Mode** that keeps these commands running in the background.
