# Lesson 02: Bootstrapping & Feature Gating

[ **中文版** ](../zh/bootstrap_and_entry.md) | [ **English Version** ]

## 1. From Command to UI: The Startup Sequence
Claude Code's initialization is a multi-stage process designed to handle environment checks, configuration loading, and UI mounting in a non-blocking way.

## 2. The Entrypoint Chain

### 2.1 `cli.tsx`: The Command Parser
The journey begins at `src/entrypoints/cli.tsx`.
*   **Fast Paths**: It first checks for simple flags like `--version` or `--help` to exit early.
*   **Daemon Mode**: If `--daemon` is present, it bypasses the TUI and initializes the background service.
*   **Handoff**: For normal interactive sessions, it passes control to the main application logic.

### 2.2 `main.tsx`: The Engine Room
This is where the React/Ink tree is actually mounted.
*   **Global Singletons**: Initializes core services like `AppStateStore` and `MCPClient`.
*   **Context Injection**: Wraps the entire app in `ThemeProvider` and `PermissionProvider`.

## 3. Feature Gating (The "Pro" Logic)
Claude Code uses a sophisticated Feature Flag system to control hidden or experimental features.

### 3.1 Static vs. Dynamic Gating
*   **Environment-based**: Flags like `is_internal` or `is_beta` are often determined by the build environment.
*   **Module Pruning**: By using static constants for flags, Bun/Vite can perform "Tree Shaking," ensuring that experimental code never makes it into the production bundle for regular users.

## 4. Recovery & Persistence
During bootstrap, the system also checks for:
*   **Stale Sessions**: Reading from `~/.claude/history/` to offer session recovery.
*   **Update Checks**: A background check for newer versions of the CLI.

## 5. Summary
The bootstrap phase ensures that the environment is "Agent-ready." In Lesson 03, we will dive into the most vital part of the system: the Reasoning Kernel that handles actual user queries.
