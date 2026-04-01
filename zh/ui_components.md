# UI 组件与 TUI 渲染机制 (UI & Components) 大师级精讲
[ **中文版** ] | [ **English Version** ](../en/ui_components.md)

## 1. 深度挑战：终端中的声明式渲染
终端是一个只有 80x24（典型值）字符的平面缓冲区。Ink 框架虽然提供了 React 层，但高性能的交互（如无限滚动、自适应宽度）仍需在组件级进行深度优化。

## 2. 核心布局架构 (`src/components/`)

### 2.1 `REPL.tsx` (交互主节点)
*   **精读**: 这是应用最复杂的组件。它承载了 `useAssistantHistory` 状态，并动态计算消息流的展示高度。
*   **布局逻辑**: 采用了 **Virtual Scroller（虚拟滚动）** 思想。即使对话有数千行，它只会向终端输出当前视口（Viewport）内的字符。

### 2.2 `PromptInput.tsx` (输入控制器)
*   **深度**: 远非一个 `TextInput`。它集成了：
    *   **历史搜索**: 通过 `useArrowKeyHistory` 实现。
    *   **自动补全**: 挂接 `useTypeahead`。
    *   **语法高亮**: 实时解析输入文本中的斜杠命令并赋予不同颜色。

### 2.3 `Progress` 族群 (`ProgressBar.tsx`, `Spinner.tsx`)
*   **原理解析**: 如何在阻塞的 CPU 操作中间隙驱动动画？
*   **方案**: 它们基于 `useEffect` 驱动的 `setInterval`。由于 Ink 的单线程特性，优秀的 Spinner 组件必须能在主线程空闲的极短时间内（微秒级）完成字符切换并触发重绘。

## 3. 页面容器 (`src/screens/`)

*   **`TerminalScreen.tsx`**: 直连 `PTY`。它展示了如何将底层的原始二进制流直接导向终端显示器，越过 React 内容层，实现最高性能的实时交互。

## 4. 主题与样式总线 (`src/theme.ts`)
*   **色度空间**: 项目弃用了简单的 ANSI 颜色，采用了基于 **HSL** 的调色盘。
*   **动态性**: 样式会根据终端是否支持 TrueColor（24位色）自动降级到 256 色或 16 色。

## 5. 源码深度点拨
*   阅读 `src/components/Markdown.tsx`：了解系统如何通过正则拆分文本，将代码块（Fenced Blocks）异步分发给高亮引擎渲染。

## 6. 思考与练习
1.  如果要在终端实现一个平滑滚动的“浮动窗口”，在 Ink 的布局模型中应如何处理偏移量（Offset）？
2.  如何利用组件的卸载（Unmount）周期来确保终端的光标位置复位？
