# Lesson 03: 推理引擎与上下文压缩（AI Kernel & Compaction）大师级精讲
[ **中文版** ] | [ **English Version** ](../en/query_engine_and_loop.md)

## 1. 核心逻辑：智能体的“心跳”循环

推理引擎的本质是将不确定的模型输出转化为确定的确定性操作流。核心代码位于 `src/query.ts`。

### 1.1 `queryLoop` 的深度拆解
推理循环并非简单的线性执行，而是一个具备**自愈能力**的循环：

```typescript
// 核心逻辑高度抽象 (简化自 src/query.ts)
async function* queryLoop() {
  while (budgetRemaining > 0) {
    // A. 预备阶段：上下文瘦身
    if (tokens > threshold) await compactMessages();

    // B. 采样阶段：核心 Sampling
    // 此处涉及系统级重试 logic (src/services/api/claude.ts)
    const stream = await deps.callModel({
       messages: mutableMessages,
       system: buildSystemPrompt() 
    });

    // C. 收集并渲染：流式 Chunk 处理
    for await (const chunk of stream) {
       yield transformChunkToEvent(chunk); // 实时传回 TUI
    }

    // D. 行动阶段：工具分发与执行
    const toolCalls = getToolCalls(lastMessage);
    if (!toolCalls.length) break; // 推理结束，模型给出最终回答

    // 并行运行工具，受控于 src/utils/concurrency.ts
    const toolResults = await runToolsSequentiallyOrInParallel(toolCalls);
    
    // E. 回馈阶段：状态回写
    updateStateWithResults(toolResults);
  }
}
```

## 2. 核心技术：上下文回压与压缩 (Backpressure & Compaction)

这是本项目最具备工程价值的部分：**如何让 AI 在海量日志和文件内容中不丢失方向？**

### 2.1 `src/services/compact/` 实现细节

#### **策略一：Autocompact (主动总结)**
*   **触发时机**: 当前消息列表的总 Token 消耗接近模型的窗口限制（如 100k）。
*   **算法逻辑**:
    1.  扫描 `mutableMessages`，识别出较早的 `tool_use` - `tool_result` 对。
    2.  提取这些对的核心结论（例如：读取了某文件，内容是 X）。
    3.  通过一个独立的、高效的模型请求（Secondary Model Call）生成这些历史的摘要。
    4.  删除原始的长文本块，代之以摘要块。**注意**: 必须保留最近的 5-10 条完整对话以维持对话连贯性（Recency Bias）。

#### **策略二：Reactive Compact (响应式重试)**
*   **场景**: 当模型因为输出太快导致截断，或者因为 Tokens 突然暴涨导致 API 返回错误。
*   **实现**: 在 `api/claude.ts` 捕获异常后，立即向上层发信号，删除历史中最占用空间的单条消息（通常是 Bash 工具输出的巨量 Log），然后原地重试。

## 3. 大师级代码点拨 (Code Pointers)

*   **`src/utils/messages.ts`**: 查看 `collapseMessages` 函数。注意它如何处理 `assistant` 的 `thought` 字段（思维链），这是压缩中最敏感的部分。
*   **`QueryEngine.ts` 中的 `readFileState`**: 理解文件系统快照如何减少不必要的 `read` 操作。
*   **`tokenBudget.ts`**: 学习如何动态计算剩余预算（Balance），并决定是否允许模型继续“深思”。

## 4. 深度思考
1.  为什么 `Autocompact` 选择总结“中间消息”而不是最老的消息？
2.  在流式采样中，如果工具调用分布在多个 Chunks 中（Multipart Tool Use），系统是如何保证拼装的原子性的？（参见 `src/services/api/sdkMessageAdapter.ts`）
