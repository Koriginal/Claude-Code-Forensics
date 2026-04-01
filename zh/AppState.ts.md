# AppState.ts 状态总线原子深度解析 (Granular Deep Dive)
[ **中文版** ] | [ **English Version** ](../en/AppState.ts.md)

## 1. 类的角色
`src/state/AppStateStore.ts`（及其类型定义 `AppState.tsx`）是整个应用的数据命脉。它实现了典型的 **Flux 架构**。

## 2. 深度数据结构剖析

### 2.1 核心字段分层
*   **`config`**: 静态配置（主题、语言、模型偏好）。
*   **`tasks`**: 活跃的任务队列。每个任务包含一个 `AbortController`，用于实现终端级的级联取消。
*   **`permissions`**: 细粒度的布尔值矩阵，记录了当前会话中哪些文件/域名已被永久授权。

## 3. 更新策略：不可变性 (Immutability)
系统通过 `setState` 强制执行不可变更新。这意味着每次状态变化都会生成一个全新的引用。
*   **工程目的**: 兼容 React 的浅比较（Shallow Compare）算法，使 UI 性能最优。

## 4. 持久化同步过滤器
并非所有 AppState 的内容都会落盘。在 `store.subscribe` 的监听器中，系统实现了一个**白名单持久化逻辑**：
*   只对 `settings` 和 `customTools` 进行同步 IO 写入。
*   对于瞬时的 `messages` 或 `isSampling` 状态，仅保存在内存中。

## 5. 跨线程同步 (Mailbox 模式)
为了处理来自底层 PTY（伪终端）的高频流式数据，AppState 提供了一个缓冲区（Buffer）。它会累积一定数量的字符后，再一次性触发 `setState`，从而避免 UI 渲染线程被淹没。

## 6. 开发者点拨
调试状态问题时，在 `setState` 处注入 `console.trace()`，可以清晰地观察到是哪个 Hook（效应器）发起了非预期的状态变更。
