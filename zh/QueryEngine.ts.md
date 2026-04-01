# QueryEngine.ts 原子深度解析 (Granular Deep Dive)
[ **中文版** ] | [ **English Version** ](../en/QueryEngine.ts.md)

## 1. 类的定位 (Context)
`QueryEngine` 是 Claude Code 会话状态的持有者（State Holder）。它并不直接实现算法，而是作为管理层，协调 `Transcript`、`ToolContext` 和 `ModelClient`。

## 2. 核心成员深度解析

### 2.1 `mutableMessages: Message[]`
*   **深度**: 这是智能体的“内存带”。所有的输入、输出、思考（Thinking）和工具结果都以严格的顺序存放在这里。
*   **关键点**: 该数组是受保护的（Managed）。任何组件都不能直接推送消息，必须通过 `engine.submitMessage` 或 `queryLoop` 的结果回写。

### 2.2 `readFileState: Map<string, FileContent>`
*   **深度**: 这是一个进程级别的缓存层。
*   **工程价值**: 当模型针对同一个大文件发起多次 `read_file` 命令（例如先读 1-100 行，再读 200-300 行）时，`QueryEngine` 会优先从内存读取文件的完整镜像，极大地提高了响应速度并降低了文件锁定风险。

## 3. `submitMessage` 执行时序精讲

当用户按下回车时，以下逻辑按秒级顺序执行：

1.  **CWD 加锁**: 锁定当前工作目录，防止执行过程中 CWD 变动导致路径错乱。
2.  **系统 Prompt 编织**:
    *   读取 `CLAUDE.md` 如果存在。
    *   加载 `src/utils/systemPrompt.ts` 预设。
    *   注入当前的权限模式状态（Mode）。
3.  **Transcript 持久化**: 立即异步写入 `.claude/history/`。这是为了保证即便进程瞬间 OOM 崩溃，之前的对话也不会丢失。
4.  **生成器初始化**: 创建并返回 `AsyncGenerator`。此时核心推理循环（Lesson 03）正式接手 CPU。

## 4. 特殊机制：工具鉴权过滤器 (`Permission Interceptor`)

在 `constructor` 中，引擎会挂入一个特殊的过滤函数：
```typescript
canUseTool: async (toolName) => {
   // 检查 AppState 中的权限模式
   // 如果是 Plan 模式，验证 toolName 是否在 AllowList 中
   // 如果是 Interactive 模式，挂起并等待 AppState.pendingPermission 变为 True
}
```

## 5. 开发者建议
深度调试时，通过控制台（Debug Log）观察 `QueryEngine` 的 `mutableMessages` 增长情况，是理解为何模型突然“变笨”或“胡言乱语”的关键。
