# Claude-Code-Forensics: 工程全景蓝图与源码深度审计

[ **中文版** ] | [ **English Version** ](../en/README.md)

## 项目背景

**Claude-Code-Forensics** 专注于 Claude Code 源码级的工程解构。通过拆解其 500+ 个核心源文件，揭露构建工业级“智能体操作系统”（Agentic OS）的底层原理，涵盖从异步推理循环、响应式终端渲染到沙盒化工具编排的完整链路。

## 全景架构 (System Overview)

系统的核心逻辑基于“状态驱动渲染”与“异步迭代推理”。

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

## 技术栈深度分析

| 技术项 | 选型 | 核心动机 |
| :--- | :--- | :--- |
| **Runtime** | **Bun** | 极速冷启动（<30ms），原生支持 TypeScript，高效的 Buffer 流处理性能。 |
| **Rendering**| **Ink (React)**| 声明式终端布局，极大降低了复杂交互与层叠 UI 的实现难度。 |
| **Logic** | **Async Generator**| 完美适配 Agent 的多轮推理循环，支持实时 yield 中间状态至终端。 |
| **Validation**| **Zod** | 为非结构化推理参数提供严密的静态类型推断与动态校验。 |
| **State** | **Atomized Store**| 绕过 React Context 重绘瓶颈，实现亚秒级的部分状态订阅同步。 |

---

## 📚 离线解析文档 (The Syllabus)

本项目共包含 21 篇精研解析，分为三个层级：

### 层级一：教学精讲系列 (10 Lessons)
*   **[第一课：系统架构与设计范式](architecture_overview.md)**: 分层架构（Interaction, Logic, Environment）深度审计。
*   **[第二课：引导流程与 Feature Gating](bootstrap_and_entry.md)**: 拆解从 CLI 解析到应用挂载的启动时序。
*   **[第三课：推理核心与上下文治理](query_engine_and_loop.md)**: `queryLoop` 状态机与 Token 动态压缩算法。
*   **[第四课：工具契约与沙盒执行](tool_system.md)**: 探讨 Zod 契约在参数对齐中的安全实践。
*   **[第五课：响应式终端 UX 架构](state_management.md)**: 解决高频重绘下的性能优化（80+ Hooks 矩阵）。
*   **[第六课：远程控制与协作协议](bridge_and_remote.md)**: 基于 RPC 的分布式交互协议设计。
*   **[第七课：斜杠命令与插件化体系](slash_commands.md)**: 动态注册与 JSX 渲染契约。
*   **[第八课：常驻守护进程与后台机制](daemon_mode.md)**: UDS 套接字与 PTY 托管技术。
*   **[第九课：系统提示词与全局引导](constants_and_prompts.md)**: 模块化 Prompt 构造与上下文缓存策略。
*   **[第十课：终端富文本渲染引擎](claudemd_engine.md)**: Markdown 到 ANSI 的层级化渲染逻辑。

### 层级二：源码原子解构 (7 Atomic Files)
*   **[QueryEngine.ts](QueryEngine.ts.md)**: 会话状态容器的职责划分。
*   **[query.ts](query.ts.md)**: 推理循环的具体实现。
*   **[Tool.ts](Tool.ts.md)**: “行动力”的类型定义与渲染契约。
*   **[AppState.ts](AppState.ts.md)**: 单向数据流与 Store 状态建模。
*   **[cli.tsx](cli.tsx.md)**: CLI 解析入口。
*   **[main.tsx](main.tsx.md)**: React 根节点。
*   **[Tools & Services](tools_and_services.md)**: 基础设施集成解析。

### 层级三：基础设施参考 (3 Utils & Directories)
*   **[服务目录 (Services)](services_directory.md)**: Bash、FileSystem 等服务的详细接口说明。
*   **[UI 组件库 (UI Components)](ui_components.md)**: 自定义 Ink 组件实现指南。
*   **[工具函数库 (Utils)](utils_library.md)**: 300+ 原子工具函数的分类参考。

---

> [!NOTE]
> 阅读时请务必配合编辑器进行源码对比。每一个路径引用均直指 `src/` 中的核心逻辑。
