# main.tsx TUI 渲染引擎原子解析 (Granular Deep Dive)
[ **中文版** ] | [ **English Version** ](../en/main.tsx.md)

## 1. 渲染原理：React 到 ANSI 的映射
`src/main.tsx` 是 **Ink** 运行时的初始化点。它通过 `render()` 函数将虚拟 DOM 桥接到 `process.stdout`。

## 2. 根组件结构剖析

### 2.1 全局 Providers 堆栈
在 `main.tsx` 中，你可以看到一个极其深邃的 Provider 嵌套结构。这种“包裹模式”构成了应用的 **能力网格 (Capability Mesh)**：
*   `ErrorBoundaries`: 捕获 React 运行时崩溃，防止终端进程直接变白屏，并输出友好的错误转储。
*   `MailboxProvider`: 用于处理组件间的非同步消息分发。

### 2.2 信号处理机制 (OS Signal Handling)
`main.tsx` 负责捕获操作系统的信号：
```typescript
process.on('SIGWINCH', () => {
  // 终端窗口尺寸变动信号
  // 触发 useTerminalSize 刷新，导致整棵 React 树重新进行 flex 布局计算
});
```

## 3. 设计模式：单页面应用 (SPA in CLI)
系统在 TUI 中模拟了 SPA 的路由行为。通过监听 `AppState.currentScreen`，动态切换主视图组件：
*   `Onboarding`: 引导与签署隐私协议。
*   `REPL`: 对话交互主界面。

## 4. 终端同步锁 (Terminal Locking)
为了防止 React 渲染的字符与底层执行的 `bash` 命令输出（直连 stdout）发生混叠（Overlapping），`main.tsx` 中通过 TUI 渲染锁来协调输出权的归属。

## 5. 开发者建议
若要优化 UI 响应速度，应重点检查 `main.tsx` 中注入的 Provider 是否包含不必要的计算开销。因为这里是全局组件树的必经之路。
