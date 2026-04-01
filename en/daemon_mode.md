# Lesson 08: Persistent Daemon & Background Mechanics

[ **中文版** ](../zh/daemon_mode.md) | [ **English Version** ]

## 1. The Challenge: Long-Lived Tasks & Cross-Process Handoffs
In an Agentic workflow, tasks like large-scale indexing or code auditing can exceed the duration of a single terminal session. The **Daemon** provides the infrastructure for persistent, background execution.

## 2. Daemon Implementation (`src/entrypoints/daemon.ts`)

### 2.1 The Bootstrap Sequence
When the CLI is started with `--daemon`:
1.  **Self-Forking**: Uses `child_process.spawn` to detach from the controlling terminal.
2.  **Socket Binding**: Typically listens on a Unix Domain Socket (UDS) for local inter-process communication (IPC).
3.  **Process Tracking**: Records its PID in `~/.claude/pids/` for easy management.

### 2.2 PTY Hosting & Relay
The daemon doesn't just run logic; it often hosts the active **PTY (Pseudo-Terminal)** session.
*   **Buffer Retention**: If the user's terminal disconnects, the daemon keeps reading the PTY output into a `CircularBuffer`.
*   **Session Resumption**: When the user reconnects, the daemon "replays" the buffer, ensuring no logs or thinking steps are lost during the gap.

## 3. Background Housekeeping (`BackgroundHousekeeping.ts`)

Beyond specific tasks, the daemon manages system health:
*   **Auto-Updates**: `autoUpdater.ts` checks for new binary versions.
*   **Log Rotation**: Cleans up `~/.claude/logs/` to prevent disk bloat.
*   **Resource Cleanup**: Kills orphaned child processes during a graceful shutdown.

## 4. Engineering Pointers
*   **`src/utils/background/`**: The core of the daemon's logic. Study `ActivityManager.ts` to see how it calculates "Idle Time" before deciding to hibernate.
*   **IPC Protocol**: The communication between the CLI and the Daemon follows a strict JSON-RPC style protocol over the UDS.

## 5. Summary
The daemon turns Claude Code from a transient tool into a persistent background service. In Lesson 09, we will dive into the "Genetic Code" of the system: the **Prompts and Constants**.
