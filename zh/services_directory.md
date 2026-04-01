# 服务层深度架构 (Services & Integration) 大师级精讲
[ **中文版** ] | [ **English Version** ](../en/services_directory.md)

## 1. 总体定位
`src/services/` 为模型逻辑提供了各种高层抽象接口（API、MCP、通知等）。它们是智能体能力的“外部插件包”。

## 2. 核心服务深度拆解

### 2.1 MCP 集成层 (`src/services/mcp/`)
*   **机制**: Model Context Protocol 是本项目最重要的扩展协议。
*   **实现**: `MCPManager` 负责扫描 `.claude.json` 中的 MCP 服务器配置。
*   **深度**: 它实现了一个基于 JSON-RPC 的**能力代理 (Capability Proxy)**。当远程 MCP 返回工具列表时，系统会将其动态封装为本地的 `Tool` 接口，模型感知不到这是本地工具还是通过 MCP 挂在而来的远程工具。

### 2.2 通信服务 (`src/services/api/`)
*   **`claude.ts` (SDK Wrapper)**: 
    *   精读: 它不仅是包一层请求。它处理了复杂的缓存策略和请求流水线（Pipelining）。
    *   特征: 实现了 **Request Collapsing**，防止在极短时间内发送完全重复的上下文查询。

### 2.3 状态同步与持久化 (`settingsSync/`)
*   **挑战**: 如何在多台电脑间同步用户的 AI 偏好？
*   **方案**: 采用了基于 **ETag** 的增量同步算法，确保在网络不稳定的情况下，本地配置不会被旧的云端副本覆盖（Conflict Resolution）。

## 3. 诊断与反馈系统

### 3.1 `telemetry/` (遥测服务)
*   **深度**: 设计遵循了高度的匿名性。
*   **工程细节**: 使用了 **Batch Flush（批量刷送）**。所有的追踪数据先存入磁盘 Buffer，仅在进程空闲或退出时才发起单一 POST 请求，最大程度降低对主逻辑的干扰。

## 4. 源码实验
1.  查找 `src/services/api/claude.ts`。尝试修改 `TIMEOUT` 参数，观察系统如何通过 `AbortSignal` 级联终止下游的所有 Shell 任务。
2.  研究 `src/services/mcp/`。试想如果要接入一个数据库 MCP，消息是如何从 SQL 语句转化为模型读取的消息块的？
