# Atomic Analysis: cli.tsx

[ **中文版** ](../zh/cli.tsx.md) | [ **English Version** ]

## 1. Role: The Shell Entrypoint
This file is the binary entrypoint for the `claude` command. It handles the "First Mile" of user interaction, moving from the shell environment into the React/Ink application.

## 2. Key Responsibilities

*   **Argument Parsing**: Uses a lightweight parser to handle flags like `--version`, `--verbose`, or `--daemon`.
*   **Environment Preflight**: Checks for mandatory environment variables (like `ANTHROPIC_API_KEY`) and file system permissions.
*   **Platform Adaptor**: Detects the terminal type (e.g., iTerm, Windows Terminal, VSCode Terminal) to enable or disable specific ANSI feature support.

## 3. The "Fast Path" Logic
Before mounting the heavy TUI, `cli.tsx` handles "Atomic Commands":
*   If a user runs `claude --version`, the logic returns immediately, avoiding the initialization of the `QueryEngine` or the `AppStateStore` to save time.

## 4. Handoff to `main.tsx`
Once the environment is validated, `cli.tsx` calls the `init()` function, which prepares the terminal buffer and mounts the React root node.

## 5. Summary
`cli.tsx` is optimized for **Zero Latency** in simple tasks while providing a robust launchpad for the full Agentic experience.
