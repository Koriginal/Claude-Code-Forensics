# Lesson 02: 引导流程与环境治理 (Bootstrapping & Env) 大师级精讲
[ **中文版** ] | [ **English Version** ](../en/bootstrap_and_entry.md)

## 1. 深度挑战：工程化的 CLI 启动
在大型 CLI 项目中，启动流程不仅是加载代码，还涉及到环境自检、版本控制、配置合并及性能打点。

## 2. 引导阶段详解

### 2.1 预处理阶段: `cli.tsx` (Entrypoint)
这是整个应用的入口。其核心策略是 **"Early Exit & Lazy Bridge"**。

#### **代码段：Fast Path 机制**
```typescript
// 位于 src/entrypoints/cli.tsx
export async function main() {
  const argv = parseArgs(process.argv.slice(2));

  // 极致性能：在加载任何 React/Ink 模块前处理 version/help
  if (argv.version) {
    process.stdout.write(VERSION + '\n');
    return;
  }

  // 环境自检：确保 Bun 运行时兼容性
  checkRuntime(); 
  
  // 关键：动态分发。此时才开始加载沉重的 TUI 核心
  const { runMain } = await import('../main');
  await runMain(argv);
}
```

### 2.2 环境治理阶段: `bootstrap/` (Initialization)
在 UI 呈现前，系统需要建立一个稳定的运行底座：
*   **信号捕获**: 全局监听 `SIGINT` (Ctrl+C)。注意：系统并不会立即自杀，而是将信号推送到 `AppState.shouldExit`，由 React 树在下一次绘图周期中执行优雅清理。
*   **配置溯源**: 递归寻找 `.claude.json`，并按 `Home > Project > Flag` 的优先级进行深度合并（Deep Merge）。

## 3. 动态分发模式 (Feature Flagging)

Claude Code 使用了 **Compile-time Feature Gating**。
*   **原理**: 利用 Bun 的 define/macro 功能。
*   **应用**: 在 `cli.tsx` 中，你可以看到 `feature('remote')` 这样的判断。这确保了在不同的发行版中，敏感代码（如内部调试工具）被彻底从二进制中剔除。

## 4. 源码点拨
*   阅读 `src/entrypoints/cli.tsx`。重点看它是如何通过 `Checkpoint` 类记录时间的。这对于优化海量模块加载时的启动延迟至关重要。
*   研究 `src/utils/platform.ts`。了解系统如何抽象 Windows 与 POSIX 的路径差异。

## 5. 思考与练习
1.  为什么 `checkRuntime` 放在 `import('../main')` 之前？如果放在之后会有什么后果？
2.  如何实现一个 `--dry-run` 模式？在启动流程的哪个阶段切入最合适？
