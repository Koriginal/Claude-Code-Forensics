# cli.tsx 启动入口原子解析 (Granular Deep Dive)
[ **中文版** ] | [ **English Version** ](../en/cli.tsx.md)

## 1. 职责定位
`src/entrypoints/cli.tsx` 是系统的“流量总控”。

## 2. 核心逻辑链路剖析

### 2.1 依赖与宏
*   **`feature('NAME')`**: 利用编译时常量宏（Constant Inlining）实现功能裁剪。
*   **`Checkpoint`**: 内部耗时打点工具。由于本系统依赖大量文件 IO（配置读取、历史恢复），通过 Checkpoint 记录从主线程开启到 TUI 渲染的每一毫秒。

### 2.2 `main()` 函数内部细节
1.  **命令行解析**: 使用 `yargs` 的子集进行预扫描。
2.  **daemon 检测**: 如果检测到 `--daemon` 标志，逻辑会发生剧烈转向，进入长驻进程模式，启动 TCP/Unix Domain Socket 监听。
3.  **动态导入机制**: 
    ```typescript
    const main = await import('../main');
    ```
    这是一个关键的性能隔离点。它确保了在 `cli.tsx` 运行初期，庞大的 React 组件库、Ink 库以及相关的 UI 资源不会被加载进内存。

## 3. 设计模式：命令分发模式 (Command Dispatcher)

`cli.tsx` 实现了一个变种的工厂模式。它根据 argv 返回不同的执行体：
*   **TerminalUI 执行体**: 进入交互式 REPL。
*   **One-shot 执行体**: 如 `claude analyze`，执行完即退出。
*   **Daemon 执行体**: 进入桥接模式。

## 4. 开发者注意点
在修改此文件时，必须保持其逻辑的高性能与轻量化。任何在此处引入的重型同步包（Synchronous heavy packages）都会直接破坏项目的冷启动指标。
