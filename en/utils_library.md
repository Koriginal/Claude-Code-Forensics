# Reference: Utils & Utility Library

[ **中文版** ](../zh/utils_library.md) | [ **English Version** ]

## 1. Overview
Claude Code contains a massive library of 300+ atomic utility functions located in `src/utils/`. These utilities handle everything from complex terminal tokenization to simple path normalization.

## 2. Essential Utility Categories

### 2.1 Terminal & ANSI (`src/utils/terminal/`)
*   **`ansiStripper`**: Removes color codes for token counting or model logs.
*   **`cliHighlight`**: High-performance syntax highlighting for 100+ languages within the terminal.

### 2.2 Token Management (`src/utils/tokenization/`)
*   **`estimateTokenCount`**: Uses a lightweight local algorithm to predict BPE token counts, allowing for real-time `tokenBudget` updates without an API call.

### 2.3 File System & Pathing (`src/utils/fs/`)
*   **`findRepoRoot`**: Recursively identifies the base of a Git or project repository.
*   **`globMatcher`**: High-performance pattern matching used by the rule system (`claudemd.ts`).

### 2.4 Prompt & XML (`src/utils/xml/`)
*   **`xmlEscape`**: Ensures that user data doesn't break the XML tags used in the system prompt.
*   **`xmlParser`**: A fast, stream-friendly parser for extracting tool calls from raw model output.

## 3. The `claudemd` Engine: The "Special Child"
Located in `src/utils/claudemd.ts`, this is a sophisticated utility that:
*   Parses the `CLAUDE.md` and `.claude/rules/*.md` files.
*   Implements the "Hierarchical Rule Bubble" algorithm to find the most relevant instructions for a given file context.
*   Translates Markdown into AI-consumable instructions.

## 4. Maintainability Strategy
Every utility is designed to be **Pure** and **Side-Effect Free** where possible. This makes them highly reusable across different parts of the application (e.g., the same path logic is used by the CLI and the Bridge service).

## 5. Summary
A deep understanding of these utilities is the first step for any developer looking to modify the fundamental behavior of Claude Code.
