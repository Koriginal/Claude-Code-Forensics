# Tool.ts 协议定义原子解析 (Granular Deep Dive)
[ **中文版** ] | [ **English Version** ](../en/Tool.ts.md)

## 1. 设计初衷
`src/Tool.ts` 既是规范定义文件，也是工具运行时的基石。它不仅服务于代码，更服务于 AI 模型的提示词生成。

## 2. 接口核心架构

### 2.1 描述策略 (The descriptions)
*   **深度**: `description` 有时甚至比代码逻辑更重要。它是模型决定是否选用该工具的唯一依据。
*   **技巧**: 系统在生成 System Prompt 时，会遍历所有已注册的 `Tools`，并将这些 description 拼接为一个巨大的 XML 结构（`<tool_definitions>`）。

### 2.2 Zod 的静态与运行时双重保障
```typescript
export type ToolInput<T extends z.ZodObject<any>> = z.infer<T>;
```
这行代码通过 TypeScript 的 `infer` 关键字，确保了开发者在编写 `call` 函数内部逻辑时，入参 `input` 的类型能自动与 `inputSchema` 保持完美同步，消除了手写类型带来的不一致性。

## 3. UI 集成：渲染钩子 (`render`)
*   **模式**: 虽然 `Tool` 逻辑主要在后台执行，但通过 `render(input)`，可以在终端界面上实时展示类似“正在读取 /path/to/file 12-45行”的即时反馈。
*   **特性**: `render` 返回的是 React 节点，这意味着工具可以拥有自己的动画、颜色和布局。

## 4. 错误处理契约
工具应当返回 `string` 或 `ToolError`。
*   如果返回成功的 `string`，该字符串将被直接喂给模型。
*   如果返回 `ToolError`，系统会根据错误码决定是让模型“换个姿势重试”，还是直接报错给用户。

## 5. 最佳实践
在实现新工具时，务必将逻辑写在 `call` 的异步闭包内，并尽可能在函数首部执行 `canUseTool` 检查（即便引擎层已有全局校验，工具级校验能提供更细粒度的控制）。
