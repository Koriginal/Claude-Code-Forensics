# query.ts 源码算法深度精讲
[ **中文版** ] | [ **English Version** ](../en/query.ts.md)

## 1. 大脑核心：`query()` 函数递归深度

`src/query.ts` 中的 `query` 函数是一个异步生成器，它实现了 **Autonomous Loop（自治循环）**。

### 1.1 `queryLoop` 采样核心细节

#### **时序逻辑与并发处理**
在 `queryLoop` 内部，系统展现出了极高的工程严谨性：

```typescript
// 伪代码揭示核心异步细节 (src/query.ts)
while (true) {
  // 1. Sampling & Streaming
  // 注意：此处不会等待消息全部生成，而是立即 yield 给 UI
  const responseStream = callModelWithRetry();
  
  for await (const chunk of responseStream) {
    // 实时状态同步到 AppState (通过 hooks 间的信箱系统)
    yield { type: 'chunk', data: chunk.text };
  }

  // 2. 终止条件判定
  const fullMessage = streamCollector.getFull();
  if (isFinalResponse(fullMessage)) break;

  // 3. 多工具并行执行调度器 (Tool Execution Orchestrator)
  // 如果模型请求了 ReadFile 和 Bash 两个操作
  const results = await Promise.all(
    toolRequests.map(req => {
      // 开启 ToolUse 动画效果 (src/components/Spinner.tsx 感知)
      dispatchToolEvent(req, 'start'); 
      return executeTool(req);
    })
  );

  // 4. 重回推理 loop，此时带有工具结果的“证据”
}
```

## 2. 关键算法：自动修复提示 (Self-Correction Prompting)

当工具执行出错（例如 Bash 报错 `Permission Denied`）时，`query.ts` 并不是简单地把报错甩给用户。
*   系统会构造一个特殊的隐藏消息：“Error: Action failed due to X. Please rethink and try another way.”
*   这迫使模型在下一轮采样中尝试替代方案，这是 Claude Code 显得“聪明”的关键原因。

## 3. 性能瓶颈分析

*   **生成器阻塞**: 虽然是异步生成器，但如果 `updateState` 逻辑过于复杂（涉及巨量消息的对象深拷贝），会阻塞单线程的事件循环，导致终端刷新率下降（FPS 降低）。
*   **对策**: 系统使用了 `FastCopy` 或按需更新模式（Selective Update）。

## 4. 大师级进阶实战
查找 `src/query.ts` 中的 `autocompact` 调用点，分析为什么在进入下一次循环前进行压缩是最佳时机（Hint: 防止 API 因历史过长拒绝请求）。
