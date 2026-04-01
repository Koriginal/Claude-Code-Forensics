# Lesson 08: 常驻守护进程与后台机制 (Daemon & Background) 大师级精讲
[ **中文版** ] | [ **English Version** ](../en/daemon_mode.md)

## 1. 深度挑战：长时任务与跨进程交互
在 Agent 级应用中，部分任务（如代码索引、大型仓库扫描）可能超过用户的单次会话时长。`Daemon` 模式提供了让应用以后台服务的形式持续运行的能力。

## 2. 守护进程实现细节 (`src/entrypoints/mcp.ts` & `src/utils/background/`)

### 2.1 初始化时序
当 CLI 以 `--daemon` 启动时：
1.  **进程自托付 (Self-Forking)**: 利用 `child_process.spawn` 脱离控制终端。
2.  **Socket 绑定**: 通常在 Unix Domain Socket (UDS) 上开启监听。
3.  **心跳广播**: 启动 `heartbeat.ts` 逻辑，定期向 `.claude/pids/` 汇报存活状态。

### 2.2 任务分发与 PTY 托管
Daemon 并不只是在跑逻辑，它经常托管着活跃的 `PTY` 句柄（见 `Shell.ts`）。
*   **状态保持**: 当用户断开 TUI 连接后，Daemon 仍维持 PTY 输出的读取缓冲区（`CircularBuffer.ts`）。
*   **重连协议**: 用户再次登录时，Bridge 模块会将缓冲区内容“回传”给前端，实现会话平滑接力。

## 3. 后台治理任务 (`BackgroundHousekeeping.ts`)
系统内包含大量的自维护逻辑：
*   **自动更新检查**: `autoUpdater.ts`。
*   **日志轮转**: 防止 `~/.claude/logs/` 膨胀占满磁盘。
*   **资源回收**: `cleanup.ts`。

## 4. 源码深度点拨
*   **`src/utils/background/`**: 这里是守护进程的逻辑腹地。研究 `ActivityManager.ts` 是如何量化“活跃度”并据此决定是否自动进入休眠模式的。
*   **`mcpWarp.ts`**: 了解 Daemon 如何包装 MCP 协议，使其支持跨网络的工具发现。

## 5. 思考与练习
1.  在 Daemon 模式下，如果主进程意外崩溃，子 PTY 进程会发生什么？（查阅 `gracefulShutdown.ts` 寻找答案）。
2.  守护进程如何感知用户的 `CLAUDE.json` 配置发生了物理变动？
