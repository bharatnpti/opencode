# Code Analysis and Storage Architecture

This document outlines how OpenCode analyzes code and manages data storage, addressing how it interacts with local files and external resources.

## Overview

OpenCode employs a hybrid approach to code analysis:
1.  **Local Code Analysis**: Uses efficient text search and file system operations (via `ripgrep` and `glob`).
2.  **External Knowledge Retrieval**: Uses vector-based semantic search via external providers (Exa.ai) for libraries and documentation.

Contrary to some AI coding assistants that index the entire local codebase into a local vector database (like Chroma or generic PGVector), OpenCode currently relies on high-performance text search for local files.

## Local Code Analysis

OpenCode analyzes the user's local codebase primarily through direct file system interaction and fast text search.

### Tools Used
*   **Ripgrep (`rg`)**: Used for high-speed text search across the codebase. It respects `.gitignore` and handles various file encodings.
    *   **Implementation**: `packages/opencode/src/file/ripgrep.ts`
    *   **Usage**: The `explore` agent uses the `grep` tool (backed by `ripgrep`) to find code patterns, function definitions, and references.
*   **File System (`fs`)**: Used for traversing directories, listing files, and reading file content.
    *   **Implementation**: `packages/opencode/src/util/filesystem.ts` and `packages/opencode/src/tool/ls.ts`, `read.ts`.
    *   **Usage**: The `ls` and `read` tools allow agents to inspect the project structure and file contents.
*   **Language Server Protocol (LSP)**: OpenCode can connect to LSP servers to get semantic information (definitions, references) if configured, but this is distinct from vector storage.

### Data Flow
1.  **Agent Request**: The AI agent decides it needs to find a specific piece of code (e.g., "Where is the `CodeSearchTool` defined?").
2.  **Tool Execution**: The agent calls the `grep` tool with a pattern (e.g., `grep -rn "CodeSearchTool"`).
3.  **Process Execution**: OpenCode spawns a `rg` process to scan the files.
4.  **Result Return**: The text output from `rg` is returned to the agent's context.

## Vector Database Usage

OpenCode does **not** maintain a local vector database for the user's source code in the default configuration. Instead, it leverages vector technology for *external* knowledge.

### External Code Search (Exa.ai)
The `codesearch` tool is designed to find relevant context for libraries, SDKs, and APIs that are not part of the local codebase.

*   **Provider**: [Exa.ai](https://exa.ai) (specifically the Exa Code API).
*   **Mechanism**:
    *   The agent calls the `codesearch` tool with a natural language query (e.g., "React useState hook examples").
    *   OpenCode sends this query to the Exa API.
    *   Exa uses its own vector search index (embedding models) to find relevant documentation and code snippets from the web.
    *   The results are returned to the agent.
*   **Implementation**: `packages/opencode/src/tool/codesearch.ts`

### OpenAI File Search (Optional/Provider-Dependent)
The codebase includes support for OpenAI's `file_search` tool (formerly "Retrieval"), which uses OpenAI's internal vector stores.

*   **Implementation**: `packages/opencode/src/provider/sdk/openai-compatible/src/responses/tool/file-search.ts`
*   **Usage**: This is an interface to the OpenAI Assistants API. If a user configures an agent to use `openai.file_search` and provides `vectorStoreIds`, the system can search those remote vector stores. However, OpenCode does not currently automatically ingest local files into these stores.

## Summary

| Feature | Mechanism | Vector DB Used? |
| :--- | :--- | :--- |
| **Local Code Search** | `ripgrep` (Text Search) | No |
| **Project Structure** | `fs` / `glob` | No |
| **External Libs/Docs** | `CodeSearchTool` (Exa.ai) | Yes (Remote) |
| **Conversation History** | JSON Files (`storage.ts`) | No |

OpenCode prioritizes immediate, deterministic access to the current state of files (via `ripgrep`) over maintaining a potentially out-of-sync vector index for local code.
