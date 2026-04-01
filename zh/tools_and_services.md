# 工具 (tools) 与服务 (services) 概要解读
[ **中文版** ] | [ **English Version** ](../en/tools_and_services.md)

## 1. 工具目录 (`src/tools/`)
这是 Claude 的能力武库。每个工具通常包含：
*   `prompt.ts`: 定义工具如何向模型自我介绍（Prompt 说明）。
*   `tool.ts`: 实现工具的具体执行逻辑。

### 核心工具分类：
*   **文件操作**: `ReadFile`, `WriteFile`, `EditFile`, `Glob`。
*   **系统交互**: `Bash` (执行命令), `Lsp` (语言服务器协议支持)。
*   **智能体协作**: `AgentTool` (派生出子智能体处理复杂子任务)。
*   **网络/搜索**: `WebSearch`, `Bagel` (浏览器支持)。

---

## 2. 服务目录 (`src/services/`)
提供系统运行所需的底层支撑功能。

### 关键服务：
*   **`api/`**: 负责与服务端核心通信。包含 `claude.ts` (核心采样接口) 和 `logging.ts` (计费与日志)。
*   **`mcp/`**: 处理 Model Context Protocol。允许通过 TCP 或 StdIO 动态扩展工具库。
*   **`policy/`**: 实施权限治理，确保 AI 操作的安全合规。
*   **`compact/`**: 管理上下文的生命周期。包含自动压缩（Autocompact）和 Reactive Compact 算法。

---

## 3. 总结
工具层提供了“手”，服务层提供了“血液”和“脊梁”，共同组成了 Claude Code 强大的工程能力。
