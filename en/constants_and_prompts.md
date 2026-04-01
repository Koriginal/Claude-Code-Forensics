# Lesson 09: System Prompts & Global Constraints

[ **中文版** ](../zh/constants_and_prompts.md) | [ **English Version** ]

## 1. The Challenge: Defining the Personality and Boundaries of an Agent
In Claude Code, `src/constants/` is not just for magic numbers; it is where the "Soft Law" of the system is written—the instructions that guide the AI's every decision.

## 2. System Prompt Engineering (`src/constants/prompts.ts`)

The system prompt is the **Prime Directive** for the model. It is constructed dynamically using a modular "Layered" approach:

### 2.1 The Layers of Intent
1.  **Identity Layer**: "You are Claude Code, an expert software engineer..."
2.  **Environment Context**: Injects OS version, shell type, and current working directory.
3.  **Behavioral Rules**: Enforces the KISS principle and warns against over-engineering (`getSimpleDoingTasksSection`).
4.  **Tool Catalog**: An automatically generated XML index of all currently loaded tools and their capabilities.

### 2.2 Optimization: Prompt Caching
```typescript
// Located in prompts.ts
const DYNAMIC_BOUNDARY = '__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__'
```
*   **The Cache Line**: Everything above the boundary is static and highly reusable.
*   **Token Efficiency**: By keeping the stable instructions at the top, the system exploits **Anthropic's Prompt Caching**, reducing the cost of 80% of the system prompt to near-zero for subsequent turns in the same session.

## 3. API Limits & Safety Rails (`apiLimits.ts`)

*   **Sampling Constraints**: Hard limits on `max_tokens` to prevent runaway generation.
*   **Media Handling**: Restrictions on image sizes and PDF page counts to ensure API compatibility.
*   **Retry Policy**: Constants that define the Exponential Backoff strategy for API rate limits.

## 4. Engineering Pointers
*   **`systemPromptSections.ts`**: See how the system uses a "Provider" pattern to allow different modules to inject their own specific instructions into the final prompt.
*   **XML Sanitization**: Study `xml.ts` to see how complex JSON data is safely wrapped into XML tags, which are the model's preferred format for structured reasoning.

## 5. Summary
The prompt is the software that runs on the model. In our final lesson, we will see how the Agent's thoughts are turned back into human-readable text via the **ClaudeMD Rendering Engine**.
