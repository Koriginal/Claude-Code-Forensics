# Lesson 04: 工具协议框架与执行沙盒 (Tooling Framework) 大师级精讲
[ **中文版** ] | [ **English Version** ](../en/tool_system.md)

## 1. 设计哲学：AI 的“感觉器官”与“效应器”

在 Claude Code 中，工具不仅是一个函数，它是一套带有**元数据描述**、**参数校验**和**视觉呈现**的契约。

## 2. 工具契约（Tool Contract）深度解析

### 2.1 基于 Zod 的类型安全
传统的 JSON Schema 难以在开发期提供类型支持。本项目全面采用 [Zod](https://zod.dev/) 进行定义。

```typescript
// 位于 src/Tool.ts 的标准化结构
export interface Tool<T extends z.ZodObject<any>> {
  name: string;
  description: string; // 这部分会直接注入 System Prompt，文案质量决定了模型调用的准确率
  inputSchema: T;
  render?: (input: z.infer<T>) => React.ReactElement; // 进度渲染逻辑
  call: (input: z.infer<T>, context: ToolUseContext) => Promise<string | ToolError>;
}
```

## 3. 执行上下文：`ToolUseContext`
这是工具的“运行沙盒”。`QueryEngine` 在调用工具时会注入以下关键依赖：
*   **`cwd`**: 强制工具在当前锁定的目录运行，防止 `cd` 命令导致的路径溢写风险。
*   **`abortSignal`**: 支持用户在终端按下 `Esc` 时立即中断底层的异步操作（如 Bash 执行）。
*   **`concurrency`**: 控制并发量。

## 4. 权限防御深度 (Defence in Depth)

### 4.1 静态与动态双重拦截
1.  **静态阶段**: `src/utils/permissions/` 下的 `isDangerousCommand` 会扫描 Bash 工具的输入参数。
2.  **动态阶段**: 根据 `AppState.permissionMode` 决定行为：
    *   **Level 0 (YOLO)**: 无需确认。
    *   **Level 1 (Safe Only)**: 仅读取操作（Read-only）无需确认。
    *   **Level 2 (Interactive)**: 任何工具执行前，`QueryEngine` 会通过 `yield` 事件挂起循环，等待 UI 回写授权。

## 5. 源码深度点拨
*   **`src/tools/AgentTool/tool.ts`**: 这是最复杂的工具（智能体套娃）。它展示了如何在一个工具内初始化一个新的 `QueryEngine` 来处理特定子问题。
*   **`src/tools/LspTool/`**: 学习如何封装复杂的 JSON-RPC 协议转换为简单的工具接口。

## 6. 思考与练习
1.  如果模型传来的 Zod 校验失败（ValidationError），系统应该如何反馈给模型？（提示：见 `ToolError` 的构造）。
2.  为什么 `Tool` 的 `description` 字段被建议包含具体的示例（Examples）？
