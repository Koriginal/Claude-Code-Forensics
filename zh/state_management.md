# Lesson 05: 响应式终端与状态管理深度解析 (Mastering State)
[ **中文版** ] | [ **English Version** ](../en/state_management.md)

## 1. 深度挑战：终端交互的高频重绘与性能平衡
在 TUI 应用中，流式输出（如 AI 逐字吐词）会导致状态以毫秒级频率更新。如果使用原生的 React Context，整棵渲染树的重绘将迅速占满 CPU，导致终端输入延迟。

## 2. 核心架构：外部状态总线 (External Store)

Claude Code 弃用了 React 内部状态，转而实现了一个独立的 `AppStateStore` (`src/state/AppStateStore.ts`)。

### 2.1 模式：`useSyncExternalStore`
这是 React 18 引入的底层 API，专门用于订阅外部数据源。在本系统中的应用逻辑如下：

```typescript
// 1. 定义非 React 的外部 Store
const store = {
  state: initialData,
  listeners: new Set(),
  subscribe(fn) { this.listeners.add(fn); return () => this.listeners.delete(fn); },
  setState(next) { this.state = next; this.listeners.forEach(l => l()); }
};

// 2. 在组件中精细化订阅 (Atomic Selection)
function StatusLine() {
  // 只有当 state.status 变化时，本组件才会重绘
  const status = useSyncExternalStore(store.subscribe, () => store.getState().status);
  return <Text>{status}</Text>;
}
```

## 3. 全局 Context 的层级设计 (`src/context/`)

为了解决特定领域的副作用隔离，系统建立了多层 Context 堆栈：
*   **MailboxContext**: 基于订阅发布模式的跨组件通信，用于处理非状态类的离散消息。
*   **OverlayContext**: 终端“浮层”栈管理。它记录了当前打开的所有 Modal 或 Tooltip，以确保全局快捷键（如 Esc）能按正确的顺序（Z-index）关闭。

## 4. 自定义 Hook 矩阵 (`src/hooks/`)
系统中 80+ 个 Hook 是真正的逻辑沉淀：
*   **`useTypeahead.tsx`**: 实现了一个微型的状态机，用于处理 Slash Menu 的过滤、选中与路径联想。
*   **`useReplBridge.tsx`**: 负责将远程传入的异步流同步回本地 AppState，展示了复杂的“状态镜像”同步逻辑。

## 5. 源码深度点拨
*   **`src/state/AppState.tsx`**: 查看 `AppStateProvider`。注意它如何处理 `mutable` 引用以进一步压榨渲染性能。
*   **`src/hooks/useTerminalSize.ts`**: 了解底层如何监听终端控制字符（Escape Sequences）来动态计算 React 布局容器的维度。

## 6. 思考与练习
1.  为什么 `setState` 被设计为接受一个 updater 函数而不是直接接受对象？
2.  如何实现一个能够“撤销”上一次 AppState 修改的功能？应该在哪个层级切入？
