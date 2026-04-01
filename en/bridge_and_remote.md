# Lesson 06: Remote Collaboration & Distributed AI Protocols

[ **中文版** ](../zh/bridge_and_remote.md) | [ **English Version** ]

## 1. The Challenge: Extending Agency Beyond the Local CLI
Modern development often happens across environments (Local, SSH, Web IDEs). Claude Code implements a **Bridge** system to ensure the Agent can securely follow the user anywhere.

## 2. Distributed Interaction Protocol (`src/bridge/`)

The Bridge is a secure WebSocket-based tunnel that allows a remote UI to interact with a local Claude Code instance.
*   **Bidirectional Sync**: It synchronizes terminal output (ANSI) and user input in real-time.
*   **Event-Driven Architecture**: Uses a typed message bus to handle TUI renders, file system changes, and tool approvals across the wire.

## 3. The Security Model: Inbound Approval

Connecting a local CLI to a remote web interface introduces a significant attack surface. Claude Code manages this through a "Local-First" trust model:
*   **JWT Handshake**: Every remote connection requires a token generated on the local machine.
*   **Physical Consent**: Even if a remote UI requests a dangerous tool (like `rm -rf`), the execution is held in a "Pending" state on the local terminal. The user must physically press a key on their local machine to authorize the action.
*   **Sandbox Persistence**: The remote session inherits the same `ToolUseContext` and permission gates as the local session.

## 4. MCP (Model Context Protocol) Integration

The Bridge isn't just for UI; it's also a gateway for **MCP Servers**.
*   **Tool Discovery**: Remote MCP servers can "advertise" their tools to the local QueryEngine.
*   **Standardized Interfaces**: By following the MCP standard, Claude Code can interact with a growing ecosystem of external tools (Google Drive, GitHub API, Slack) without needing bespoke integrations for each.

## 5. Summary
The Bridge system transforms Claude Code from a standalone tool into a connected Agent OS. In Lesson 07, we will look at how the CLI handles user-direct commands via the **Slash Command** system.
