# Lesson 01: 系统架构设计深度解析 (Mastering Architecture)
[ **中文版** ] | [ **English Version** ](../en/architecture_overview.md)

## 1. 核心矛盾：计算（AI）与 交互（TUI）的速率失配

在构建 Claude Code 时，首要解决的是 AI 模型（高延迟、非确定性输出）与 终端界面（高响应、流式反馈）之间的步调一致性问题。

### 1.1 架构核心：单向状态投影流
系统并非通过指令直接修改 UI，而是借鉴了 **Redux/React** 的思想，将整个环境抽象为一份“总线状态（AppState）”。所有的副作用（Side Effects）修改状态，状态的变化自动投影到终端字符矩阵。

## 2. 分层架构全解析

### 2.1 交互投影层 (The View: src/components & src/screens)
*   **技术栈**: React + Ink。
*   **核心逻辑**: 终端的每一行、每一个 Spinner 都是一个 React 组件。它们不主动向外请求数据，而是通过 `useAppState` 订阅数据。
*   **优化点**: `staticRender.tsx` 提供了非阻塞的静态渲染能力，确保在主线程忙碌时界面不卡顿。

### 2.2 逻辑指挥层 (The Controller: src/QueryEngine.ts)
*   **职责**: `QueryEngine` 是会话（Session）的物理上限。它控制着：
    *   **消息栈 (Message Stack)**: 如何将历史、系统 Prompt、用户输入编织在一起。
    *   **资源图谱 (State)**: 跟踪哪些文件被打开，哪些工具已被授权。
*   **代码锚点**: `submitMessage(userInput)`。该方法是一个复杂的转换器，它启动了下面的推理闭环。

### 2.3 智能体环路 (The Brain: src/query.ts)
*   **模式**: 非阻塞流式异步生成器 (`AsyncGenerator`)。
*   **深度细节**: `queryLoop` 并不是一个简单的 `while(true)`。它包含：
    *   **采样的确定性控制**: 如何通过 `SamplingParameters` 固化模型的发散性。
    *   **工具回压**: 当前一轮工具执行出错时，如何动态修改下一轮的提示词。

### 2.4 环境执行层 (The Hands: src/tools & src/utils)
*   **原子性**: 每一个 `Tool` 都是一个独立的执行单元。
*   **无状态性**: 工具本身不应维护全局状态，所有的持久化必须回写到 `AppState`。

## 3. 全链路交互流程图 (Sequence Diagram)

```mermaid
sequenceDiagram
    participant User as 用户 (Terminal)
    participant REPL as REPL 组件 (main.tsx)
    participant Store as AppState (Store)
    participant Engine as QueryEngine (Logic)
    participant Model as Claude API (Sampling)
    participant Tool as Tool Executor

    User->>REPL: 输入 "ls -R"
    REPL->>Store: 更新 AppState (initialMessage)
    Store->>Engine: 触发 submitMessage
    Engine->>Model: 发送带 Context 的采样请求
    Model-->>Engine: 返回 tool_use (Bash)
    Engine->>Tool: 鉴权并执行 ls 命令
    Tool-->>Store: 更新 AppState (Task output)
    Store-->>REPL: 实时重绘 UI 展示进度
    Tool-->>Engine: 返回工具执行结果
    Engine->>Model: 发送结果，开启下一轮推理
```

## 4. 架构设计总结：为何如此设计？
1.  **可测试性**: 解耦后的 `queryLoop` 可以在没有 UI 的情况下通过 mock 状态运行（见 `vcr.ts`）。
2.  **并发安全**: 所有的系统操作（如 Bash）都由 `runTools` 调度器集中控制，避免写冲突。
3.  **低成本扩展**: 增加新交互（如语音输入）只需要在 `src/hooks/` 增加一个新的 Hook 修改全局状态，无需改动核心推理引擎。

## 5. 大师级思考
*   如果我们要实现多 Agent 协作（即一个 `queryLoop` 生成另一个 `queryLoop`），架构中的哪个环节会成为瓶颈？
*   在 `src/utils/cleanup.ts` 中，为什么需要建立一个全局的资源注册表来保证“确定性销毁”？
