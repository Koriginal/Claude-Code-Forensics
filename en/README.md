# Claude-Code-Forensics: Engineering Blueprint & Source Deep Dive

[ **中文版** ](../zh/README.md) | [ **English Version** ]

## Overview

**Claude-Code-Forensics** is a comprehensive engineering audit of the Claude Code codebase. By dissecting its 500+ source files, this manual reveals the architectural blueprint of an industrial-grade "Agentic OS," covering the full spectrum of asynchronous reasoning loops, reactive terminal rendering, and sandboxed tool orchestration.

## System Architecture

The core logic is built upon "State-Driven Rendering" and "Async Iterative Reasoning."

```mermaid
graph TD
    subgraph "User Interaction (src/components)"
        A[Terminal REPL] --> B[Input Buffer]
        B --> C[Slash Command Parser]
    end

    subgraph "State Conduit (src/state & src/hooks)"
        C --> D[AppStateStore]
        D --> E[useSyncExternalStore]
        E --> A
    end

    subgraph "Intelligent Kernel (src/QueryEngine & src/query.ts)"
        D --> F[QueryEngine]
        F --> G[Query Loop Generator]
        G --> H[Sampling Phase]
        H -- tool_use --> I[Tool Executor]
        I -- tool_result --> G
    end

    subgraph "Infrastructure (src/services & src/utils)"
        I --> J[Bash Service]
        I --> K[File System Hub]
        I --> L[LSP/Git Bridge]
        H --> M[Anthropic API]
        G --> N[Context Compactor]
    end

    subgraph "Global Connectivity (src/bridge)"
        D <--> O[Always-on Bridge]
        O <--> P[Remote WebSocket]
    end
```

## Technical Stack Analysis

| Component | Selection | Engineering Rationale |
| :--- | :--- | :--- |
| **Runtime** | **Bun** | Ultra-fast startup (<30ms), native TypeScript support, high-performance buffer stream handling. |
| **Rendering**| **Ink (React)**| Declarative terminal layout, significantly simplifying complex animations and layered UI overlays. |
| **Logic** | **Async Generator**| Perfectly fits multi-round agentic loops, supporting real-time yielding of intermediate states to the TUI. |
| **Validation**| **Zod** | Provides strict static type inference and dynamic validation for unstructured model-generated parameters. |
| **State** | **Atomized Store**| Bypasses React Context bottlenecks to achieve sub-second partial state synchronization. |

---

## 📚 Syllabus & Documentation Index

This project includes 21 in-depth analysis documents across three tiers:

### Tier 1: Master-Class Lessons (10 Lessons)
*   **[Lesson 01: System Architecture & Design Paradigms](architecture_overview.md)**: Audit of the layered architecture (Interaction, Logic, Environment).
*   **[Lesson 02: Bootstrapping & Feature Gating](bootstrap_and_entry.md)**: Startup techniques from `cli.tsx` to `main.tsx`.
*   **[Lesson 03: Reasoning Kernel & Context Governance](query_engine_and_loop.md)**: `queryLoop` state machine and context compaction algorithms.
*   **[Lesson 04: Tool Contracts & Sandboxed Execution](tool_system.md)**: Security practices using Zod contracts for parameter alignment.
*   **[Lesson 05: Reactive Terminal UX](state_management.md)**: Performance optimizations for high-frequency TUI repaints.
*   **[Lesson 06: Remote Control & Collaboration Protocols](bridge_and_remote.md)**: Web-based distributed AI interaction protocols.
*   **[Lesson 07: Slash Commands & Plugin Architecture](slash_commands.md)**: Dynamic registration and JSX rendering contracts.
*   **[Lesson 08: Persistent Daemon & Background Mechanics](daemon_mode.md)**: UDS sockets and PTY hosting technology.
*   **[Lesson 09: System Prompts & Global Constraints](constants_and_prompts.md)**: Modular prompt construction and caching strategies.
*   **[Lesson 10: Terminal Rich Text Engine](claudemd_engine.md)**: Extreme conversion logic from Markdown to ANSI.

### Tier 2: Granular Source Audits (7 Atomic Files)
*   **[QueryEngine.ts](QueryEngine.ts.md)**: Responsibilities of the session state container.
*   **[query.ts](query.ts.md)**: Implementation details of the reasoning loop.
*   **[Tool.ts](Tool.ts.md)**: Type definitions and rendering contracts for tool actions.
*   **[AppState.ts](AppState.ts.md)**: Unidirectional data flow and state store modeling.
*   **[cli.tsx](cli.tsx.md)**: CLI parsing and entry point analysis.
*   **[main.tsx](main.tsx.md)**: React root node and provider injection.
*   **[Tools & Services](tools_and_services.md)**: Infrastructure integration patterns.

### Tier 3: Infrastructure Reference (3 Utils & Directories)
*   **[Services Directory](services_directory.md)**: Detailed interface descriptions for Bash, FileSystem, etc.
*   **[UI Components](ui_components.md)**: Guide to implementing custom Ink components.
*   **[Utils Library](utils_library.md)**: Categorized reference for 300+ atomic utility functions.

---

> [!NOTE]
> We recommend tracing the source code alongside reading. Every path reference points directly to the core logic in `src/`.
