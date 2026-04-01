# Lesson 10: Terminal Rich Text Engine (ClaudeMD)

[ **中文版** ](../zh/claudemd_engine.md) | [ **English Version** ]

## 1. The Challenge: Connecting Static Rules to Dynamic Actions
`claudemd.ts` (`src/utils/claudemd.ts`) is the brain of the "Rule System." It parses files like `CLAUDE.md` and `.claude/rules/*.md`, transforming static text into actionable, high-priority instructions for the AI.

## 2. Hierarchical Rule Discovery (The Bubbling Algorithm)

When an operation happens in `/path/to/project/subdir`, the engine "bubbles up" to find every relevant rule:
1.  Check `.claude/rules/*.md` in the current directory.
2.  Traverse up to the parent directory, until the Git root is reached.
3.  Check the user's home directory (`~/.claude/CLAUDE.md`).
4.  Apply global system defaults.
**The Rule**: Proximity equals Priority. Rules found closer to the active file override those found further away.

## 3. Markdown Processing Architecture

### 3.1 Extended Marked Lexer
Built on top of `Marked`, Claude Code adds several agent-specific layers:
*   **Comment Stripping**: Removes HTML comments (`<!-- ... -->`) from the input; the AI doesn't need to see the developer's notes.
*   **Recursive Inclusion**: Supports `@./other_rule.md` syntax to allow for rule composability and modularity.
*   **Frontmatter Parsing**: Extracts YAML metadata to identify which file glob patterns a rule should apply to.

## 4. TUI Rendering (Markdown to ANSI)
Beyond feeding instructions to the AI, this module also renders readable text for the human user in the TUI:
*   **Syntax Highlighting**: Uses `cliHighlight.ts` to colorize code blocks within the terminal.
*   **Reflow & Truncation**: Automatically calculates terminal width and reflows lists and paragraphs to avoid messy line breaks.

## 5. Engineering Pointers
*   **`processMdRules`**: A high-performance recursive function. Notice how it uses `Dirent` caching to minimize expensive disk `stat` calls.
*   **`truncateEntrypointContent`**: Study how the system handles massive rule files by smartly truncating them while keeping the most relevant sections, preventing "Prompt Bloat."

## 6. Closing Thoughts
You have now completed the full engineering syllabus for Claude Code. From the async reasoning loop to the ANSI rendering engine, you have mastered the building blocks of a modern Agentic OS. Happy coding!
