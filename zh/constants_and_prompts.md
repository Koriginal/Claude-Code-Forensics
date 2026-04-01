# Lesson 09: 系统提示词与全局引导配置 (Constants & Prompts) 大师级精讲
[ **中文版** ] | [ **English Version** ](../en/constants_and_prompts.md)

## 1. 深度挑战：如何定义智能体的“性格”与“规则边界”？
在 Claude Code 中，`src/constants/` 不仅仅是存放数字常量的地方，它实际上定义了系统的“软法典”。

## 2. 系统提示词构造学 (`src/constants/prompts.ts`)

这是文件全量精讲中最核心的部分：**AI 的第一推动力。**

### 2.1 模块化 Prompt 拼装流
系统提示词并不是一个巨型字符串，而是通过 `getSystemPrompt` 动态按层组装的“千层饼”：
1.  **Role Layer**: "You are Claude Code..."
2.  **Env Layer**: 注入 OS 版本、Shell 类型、当前 CWD。
3.  **Rule Layer**: 强制遵循 `KISS` 原则、禁止过度工程化（`getSimpleDoingTasksSection`）。
4.  **Tools Capability Layer**: 根据当前加载的工具自动生成的 XML 服务索引。

### 2.2 动态插桩策略
```typescript
// 位于 prompts.ts
const DYNAMIC_BOUNDARY = '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'
```
*   **缓存分界线**: 边界线之前的部分是静态的（跨会话可缓存），之后的部分（如当前的 Git Diff、文件列表）是动态的。
*   **工程目的**: 极大地利用了 Claude API 的 **Prompt Caching** 功能，将 80% 的系统开销 Token 成本降为 0.1。

## 3. API 阈值与限制器 (`apiLimits.ts`)

*   **Token 熔断**: 这里的常量控制着单次 `Sampling` 的物理上限（Max Output Tokens）。
*   **请求节流**: 配合 `src/services/api/claude.ts`，利用这里的指数退避参数进行 API 调用的优雅重试。

## 4. 源码深度点拨
*   **`systemPromptSections.ts`**: 查看它是如何利用 React 的 `Provider` 思想，让处于不同层级的组件都能向“总提示词”中注入信息的。
*   **`xml.ts`**: 学习系统如何将 JSON 数据安全、无损且高压缩比地转换为模型偏好的 XML 结构。

## 5. 思考与练习
1.  如果我们要让智能体具备“幽默感”，应该在 `prompts.ts` 的哪个 Function 中修改？
2.  为什么 `prompts.ts` 定义了硬编码的 `CYBER_RISK_INSTRUCTION`？
