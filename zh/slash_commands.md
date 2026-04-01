# Lesson 07: 斜杠命令与插件化体系 (Slash Commands) 大师级精讲
[ **中文版** ] | [ **English Version** ](../en/slash_commands.md)

## 1. 深度挑战：如何实现“不修改核心推理引擎”的功能扩展？
Slash Commands (如 `/help`, `/config`) 是 Claude Code 用于处理元级操作（Meta-operations）的核心机制。它们与 `Tools` 的区别在于：工具由 AI 调用，而命令由用户直接触发，且不进入 AI 的上下文循环。

## 2. 插件化架构分层 (`src/commands/`)

### 2.1 注册中心模式 (`src/commands/index.ts`)
系统并不手动 import 每一个命令，而是采用了一种“动态扫描与惰性加载”的策略。
*   **Command 接口**: 每个命令都必须遵循 `Command` 契约，定义其名称、描述及加载器。
*   **加载器 (load)**: 只有当用户输入特定的命令时，该命令的完整 JSX 及业务逻辑才会被动态导入（Dynamic Import），这极大地减少了 CLI 的冷启动内存占用。

### 2.2 命令执行体分类
1.  **Local-JSX 类型**: 如 `/status`。它返回一个 React 组件，直接在 TUI 中渲染复杂的交互界面。
2.  **Function 类型**: 如 `/clear`。直接执行一段异步逻辑并更新 AppState，无需渲染复杂 UI。

## 3. 典型命令源码剖析

### 3.1 `/help` 的实现 (`src/commands/help/`)
*   **动态性**: 帮助文档并不是硬编码的，它会实时读取当前已注册的所有 `Commands` 和 `Tools` 的描述信息，动态生成响应式的帮助列表。

### 3.2 `/config` (环境配置插件)
*   这是一个富交互组件。它集成了 `useAppState` 订阅，用户修改配置后，状态会立即穿透到 `QueryEngine` 及下一次采样。

## 4. 大师级代码点拨 (Code Pointers)
*   **`src/commands.js`**: 查看 `getSkillToolCommands`。理解系统如何将这些命令暴露给 `SkillTool` 从而让 AI 也能感知到命令的存在。
*   **`slashCommandParsing.ts`**: 了解底层如何利用正则快速从用户原始输入中剥离命令字。

## 5. 思考与练习
1.  为什么要将 `/compact` 设计为命令而不是工具？（提示：从上下文窗口管理的主动权角度考虑）。
2.  如何实现一个带有参数联想（Autocomplete）功能的斜杠命令？
