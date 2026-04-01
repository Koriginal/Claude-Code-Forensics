# Lesson 10: 终端富文本渲染引擎 (ClaudeMD & Rules) 大师级精讲
[ **中文版** ] | [ **English Version** ](../en/claudemd_engine.md)

## 1. 深度挑战：如何连接“静态规则文件”与“动态 AI 指令”？
`claudemd.ts` (`src/utils/claudemd.ts`) 是系统的规则分发核心。它负责处理 `.claude/rules/*.md` 及 `CLAUDE.md` 文件，将它们转化为 AI 必须执行的金科玉律。

## 2. 核心算法：层级化规则搜索 (Hierarchical Rule Discovery)

### 2.1 冒泡搜索与优先级
当用户在 `/path/to/project/subdir` 执行任务时，引擎会按以下顺序“向上冒泡”加载规则：
1.  当前目录的 `.claude/rules/*.md`。
2.  父级目录直到 Git 根目录。
3.  用户家目录 (`~/.claude/CLAUDE.md`)。
4.  系统全局配置。
**规则**: 越靠近当前操作文件的规则，优先级越高。

## 3. 文档处理技术栈

### 3.1 基于 Marked 的深度定制
`claudemd.ts` 底层使用了 `Marked` (Lexer)，但进行了重度魔改：
*   **HTML 注释剥离**: AI 不需要看到指令文件中的注释 (`stripHtmlComments`)。
*   **@Include 指令支持**: 允许在 Markdown 中通过 `@./file.md` 语法实现文档复用。
*   **Frontmatter 感知**: 能够解析规则头部的 YAML，根据 `paths` 指点识别该规则适用于哪些具体文件。

## 4. 渲染到终端 (To ANSI)
该模块不仅用于给 AI 看，还涉及将复杂的 Markdown 渲染为带颜色的终端文本：
*   **Token 层级着色**: 将 Markdown 代码块通过 `cliHighlight.ts` 染色。
*   **列表缩进重算**: 自动计算 TUI 视口宽度，防止文字溢出导致终端排版错乱。

## 5. 源码深度点拨
*   **`processMdRules`**: 这是一个高性能的递归函数。注意它是如何利用 `Dirent` 缓存来避免重复的 `stat` 系统调用的。
*   **`truncateEntrypointContent`**: 了解系统如何限制单个规则文件的 Token 大小，防止低质量的巨量文档撑爆上下文。

## 6. 思考与练习
1.  为什么 `claudemd.ts` 必须实现对循环引用的检测？（提示：见 `@include` 递归深度控制）。
2.  如果你想临时为一个大项目增加一套临时的 Coding Style，你应该把规则文件放在哪里？
