# Lesson 06: 分布式 AI 协议与 Bridge 实现 (Remote & Connectivity) 大师级精讲
[ **中文版** ] | [ **English Version** ](../en/bridge_and_remote.md)

## 1. 深度挑战：不可信任链路上的可信控制
如何让远程 Web 端能够控制本地具备高权限（如 Bash/WriteFile）的 CLI 工具，同时不暴露主机的安全盲区？

## 2. Bridge 架构全生命周期分析 (`src/bridge/`)

### 2.1 链路层与消息封装
系统通过 WebSocket 建立长连接。其底层包格式在 `bridgeMessaging.ts` 中定义，采用了 **Envelope（信封）模式**：
*   **Payload**: 包含具体的操作（如 `REQUEST_TOOL_USE`）。
*   **Signature**: 对关键操作的指纹校验。

### 2.2 逻辑转发核心：`bridgeMain.ts`
该文件是远程请求的分发器。
```typescript
// 伪代码揭示分发逻辑
bridge.on('message', async (packet) => {
  if (packet.type === 'QUERY') {
    // 注入新的任务到本地 QueryEngine
    activeEngine.injectRemoteMessage(packet.content);
  } else if (packet.type === 'PERMISSION_DENIED') {
    // 响应云端的拒绝指令
  }
});
```

## 3. 安全防御模型：Inbound Approval

最关键的设计在于 `bridgePermissionCallbacks.ts`。它实现了远程权限的本地回放机制：
1.  **远程发起**: 云端请求执行 `rm -rf tmp`。
2.  **本地捕获**: Bridge 模块不执行，而是将请求推送到本地 `AppState.pendingPermissions`。
3.  **视觉确认**: 本地物理显示器弹出红色警告框，要求用户物理按下回车。
4.  **结果反馈**: 只有本地获准后，指令才真正下达到本地 Shell。

## 4. 远程状态同步 (State Shadowing)
为了让远程看看到流式输出，`useReplBridge.tsx` 钩子会实时监听 AppState 的 `messages` 变化，并将增量 Diff 通过 Bridge 发送到云端。

## 5. 源码深度点拨
*   **`src/remote/sdkMessageAdapter.ts`**: 学习如何将 Anthropic 标准 SDK 的消息格式平滑转换为 Bridge 需要的紧凑 JSON 格式。
*   **`src/bridge/createSession.ts`**: 了解系统如何通过 HMAC 生成安全的配对令牌，防止会话劫持。

## 6. 思考与练习
1.  如果网络延迟极高（>2000ms），Bridge 是如何保证本地与远程的“思考状态”一致性的？
2.  为什么不直接在远程执行工具，而要通过 Bridge 绕回到本地执行？
