# Claude-Code-Forensics: Engineering Blueprint & Source Deep Dive

<p align="center">
  <a href="#english">English</a> | <a href="#中文版">中文版</a>
</p>

---

<a name="english"></a>
## Overview

**Claude-Code-Forensics** is a comprehensive engineering audit of Claude Code. This project dissects the 500+ source files that constitute its "Agentic OS" architecture, revealing the mechanics of asynchronous reasoning loops, reactive terminal rendering, and industrial-grade tool orchestration.

### 📚 Syllabus & Documentation Index

#### Tier 1: Master-Class Lessons (10 Lessons)
*   **[01: System Architecture & Design Paradigms](en/architecture_overview.md)**: Layered architecture (Interaction, Logic, Environment).
*   **[02: Bootstrapping & Feature Gating](en/bootstrap_and_entry.md)**: From `cli.tsx` to `main.tsx`.
*   **[03: Reasoning Kernel & Context Governance](en/query_engine_and_loop.md)**: `queryLoop` and context compaction.
*   **[04: Tool Contracts & Sandboxed Execution](en/tool_system.md)**: Zod-based parameter alignment and security.
*   **[05: Reactive Terminal UX](en/state_management.md)**: Solving high-frequency re-render performance.
*   **[06: Bridge & Collaboration Protocols](en/bridge_and_remote.md)**: WebSocket-based distributed AI interaction.
*   **[07: Slash Commands & Plugin Architecture](en/slash_commands.md)**: Dynamic registration and JSX rendering.
*   **[08: Persistent Daemon & Background Mechanics](en/daemon_mode.md)**: UDS socket and PTY hosting.
*   **[09: System Prompts & Global Constraints](en/constants_and_prompts.md)**: Modular prompts and Prompt Caching.
*   **[10: Terminal Rich Text Engine](en/claudemd_engine.md)**: Markdown to ANSI conversion at the token level.

#### Tier 2: Granular Source Audits (7 Analysis Docs)
*   **[QueryEngine.ts](en/QueryEngine.ts.md)**, **[query.ts](en/query.ts.md)**, **[Tool.ts](en/Tool.ts.md)**, **[AppState.ts](en/AppState.ts.md)**, **[cli.tsx](en/cli.tsx.md)**, **[main.tsx](en/main.tsx.md)**, **[Tools & Services](en/tools_and_services.md)**...

#### Tier 3: Infrastructure Reference (3 References)
*   **[Services Directory](en/services_directory.md)**, **[UI Components](en/ui_components.md)**, **[Utils Library](en/utils_library.md)**.

---

<a name="中文版"></a>
## 项目概览

**Claude-Code-Forensics** 是针对 Claude Code 的源码级技术审计项目。本项目通过深度拆解其 500+ 个核心源码文件，揭秘了构建“智能体操作系统”（Agentic OS）的底层蓝图，涵盖了异步推理循环、响应式终端渲染及工业级工具编排的完整链路。

### 📚 文档导读索引

#### 层级一：教学精讲课 (10 篇)
*   **[第一课：系统架构与设计范式](zh/architecture_overview.md)**: 解析 Interaction, Logic, Environment 分层架构。
*   **[第二课：引导流程与 Feature Gating](zh/bootstrap_and_entry.md)**: 拆解从命令行解析到 UI 挂载的启动全链路。
*   **[第三课：推理核心与上下文治理](zh/query_engine_and_loop.md)**: `queryLoop` 状态机与 Token 动态压缩算法。
*   **[第四课：工具契约与沙盒执行](zh/tool_system.md)**: 探讨 Zod 契约在 AI 参数对齐中的应用。
*   **[第五课：响应式终端 UX 架构](zh/state_management.md)**: 解决高频重绘下的性能优化与状态订阅。
*   **[第六课：远程控制与协作协议](zh/bridge_and_remote.md)**: 基于 RPC 的分布式交互协议设计。
*   **[第七课：斜杠命令与插件化体系](zh/slash_commands.md)**: 动态注册与 JSX 渲染契约。
*   **[第八课：常驻守护进程与后台机制](zh/daemon_mode.md)**: UDS 套接字与 PTY 托管核心技术。
*   **[第九课：系统提示词与全局引导](zh/constants_and_prompts.md)**: 模块化 Prompt 构造与上下文缓存策略。
*   **[第十课：终端富文本渲染引擎](zh/claudemd_engine.md)**: Markdown 到 ANSI 的层级化渲染逻辑。

#### 层级二：源码原子解构 (7 篇)
*   **[QueryEngine.ts](zh/QueryEngine.ts.md)**, **[query.ts](zh/query.ts.md)**, **[Tool.ts](zh/Tool.ts.md)**, **[AppState.ts](zh/AppState.ts.md)**, **[cli.tsx](zh/cli.tsx.md)**, **[main.tsx](zh/main.tsx.md)**, **[基础设施集成](zh/tools_and_services.md)**...

#### 层级三：基础设施参考 (3 篇)
*   **[服务目录](zh/services_directory.md)**, **[UI 组件库](zh/ui_components.md)**, **[原子函数库](zh/utils_library.md)**。

---

> [!TIP]
> 每一个路径引用均直指 `src/` 中的核心逻辑。配合编辑器追溯源码效果更佳。
