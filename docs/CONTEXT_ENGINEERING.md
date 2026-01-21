# Context Engineering and Management

This document details the techniques and "tricks" OpenCode uses to manage the context window effectively, ensuring the LLM remains focused and operates within its token limits while retaining access to necessary information.

## 1. Context Construction

The final context sent to the LLM is constructed from several layers:

### System Prompt Assembly
The system prompt is dynamically built for each request in `packages/opencode/src/session/llm.ts` and `packages/opencode/src/session/system.ts`. It includes:

1.  **Provider Headers**: Specific headers or "spoofing" prompts required for certain providers (e.g., Anthropic).
2.  **Agent Prompt**: The specific instructions for the active agent (e.g., "explore", "build").
3.  **Model Prompt**: Model-specific optimizations (e.g., "Beast mode" for reasoning models like o1/o3).
4.  **Environment Context**: Automatically injected details about the runtime environment:
    *   Current working directory.
    *   Git status (is it a repo?).
    *   OS Platform and Date.
5.  **Custom Rules (RAG-lite)**: Content from rule files found in the project hierarchy is injected:
    *   `AGENTS.md` (Standard OpenCode rules).
    *   `CLAUDE.md` (Anthropic compatibility).
    *   `.opencode/AGENTS.md`.
    *   Remote rules via URLs defined in config.

### Message History
The conversation history is appended after the system prompt. This includes:
*   User messages.
*   Assistant responses (text and tool calls).
*   Tool results.

## 2. Context Optimization Techniques

OpenCode employs several aggressive strategies to manage the context size, primarily defined in `packages/opencode/src/session/compaction.ts` and `packages/opencode/src/tool/truncation.ts`.

### A. Tool Output Truncation ("Save & Hint")
Large tool outputs (e.g., reading a massive log file or listing thousands of files) are the most common cause of context overflow.

*   **Limits**: Tool outputs are strictly limited to **2,000 lines** or **50KB** (whichever is hit first).
*   **The "Trick"**: When output is truncated:
    1.  The *full* output is saved to a temporary file on disk (`.opencode/data/tool-output/tool_<timestamp>`).
    2.  The context receives the truncated preview (head or tail).
    3.  A **System Hint** is appended: *"The tool call succeeded but the output was truncated. Full output saved to: [filepath]. Use Grep to search the full content or Read with offset/limit..."*

    This technique allows the agent to "see" that data exists and access specific parts of it via other tools without clogging the context window.

### B. History Pruning (Tool Output Erasure)
To keep the conversation going over long sessions, OpenCode aggressively prunes old tool outputs.

*   **Threshold**: It maintains a "protected buffer" of the most recent **40,000 tokens** of tool outputs.
*   **Mechanism**: It iterates backwards through the history. Once the cumulative size of tool outputs exceeds 40k tokens, older tool outputs are "compacted" (essentially removed or collapsed).
*   **Logic**: The reasoning is that old `ls` or `grep` results from 10 turns ago are likely no longer relevant to the immediate next step.

### C. Session Compaction (Summarization)
When the total context usage approaches the model's limit (detected via `isOverflow`), OpenCode triggers a "Compaction" event.

*   **Compaction Agent**: A specialized agent is spawned to read the entire conversation history.
*   **Prompt**: It is asked to generate a *new prompt* that summarizes the session state: *"Focus on information that would be helpful for continuing the conversation, including what we did, what we're doing, which files we're working on, and what we're going to do next..."*
*   **Result**: This summary effectively replaces the detailed history for the next phase of the conversation, resetting the token count while preserving semantic state.

### D. LiteLLM/Proxy Compatibility
A small but important "trick" for compatibility:
*   If the conversation history contains tool calls, but the user has disabled all tools for the current turn, some APIs (like Anthropic or LiteLLM) will error out.
*   OpenCode injects a **`_noop`** (dummy) tool into the API call. This tool does nothing but satisfies the API's validation requirements, preventing crashes.

## 3. Token Management

*   **Estimation**: Tokens are estimated internally to make fast decisions about pruning and compaction without waiting for API errors.
*   **Tracking**: Detailed metrics are tracked for Input, Output, Reasoning, and Cache tokens (Read/Write) to monitor costs and limits.
