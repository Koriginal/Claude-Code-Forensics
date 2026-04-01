# Infrastructure: Detailed Services Directory

[ **中文版** ](../zh/services_directory.md) | [ **English Version** ]

## 1. Overview of Internal Services
Claude Code encapsulates OS-level and cloud-level functionalities into a unified "Service" layer. This ensures that the reasoning engine interacts with a stable API regardless of the underlying platform.

## 2. Core Service List (`src/services/`)

### 2.1 `BashService`
The primary interface for the `bash` tool.
*   **Stateful Shell**: Maintains a persistent PTY session across multi-round turns.
*   **Buffer Management**: Captures and cleans ANSI escape codes before feeding output to the model.

### 2.2 `FileSystemService`
A high-level wrapper around the `fs` module.
*   **Atomic Writes**: Prevents partial file corruption during agentic edits.
*   **Search Engine**: Implements optimized `ripgrep` and `fd` interfaces for rapid large-scale codebase scanning.

### 2.3 `LSPService`
Bridges to external Language Server Protocol instances.
*   **Symbol Navigation**: Provides "Go to Definition" and "Find References" capabilities to the Agent without needing a full IDE.

## 3. Communication Services

### 3.1 `MCPClient`
Handles connections to **Model Context Protocol** servers. It manages tool discovery and resource fetching from external data sources.

### 3.2 `TelemetryService`
Manages anonymized diagnostic data and error reporting (if enabled), helping developers monitor Agent performance and failure rates.

## 4. Engineering Pointers
*   **Dependency Injection**: Services are typically initialized as singletons and injected into the `QueryEngine` context.
*   **Error Normalization**: Services are responsible for converting low-level OS errors (e.g., `ENOENT`) into human-readable messages that the AI can understand and react to.

## 5. Summary
These services form the "Hardware" of the Agentic OS. By standardizing these interfaces, Claude Code achieves high reliability across different operating systems.
