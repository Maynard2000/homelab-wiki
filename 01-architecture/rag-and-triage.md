# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

The **Capability Gate** subsystem acts as the **Tier-0 intelligence layer** of lab-runner, ensuring that user prompts are routed to the appropriate models and tools based on their complexity and requirements. The architecture is designed to achieve **VRAM isolation** by using a small 3B model for routing and triage, while larger models (14B, 32B+) handle the actual reasoning and task execution.

The pipeline consists of the following components:

1. **router_triage.py** - Classifies user prompts into three tiers: **CHAT**, **CODE**, or **STRATEGY**.
2. **capability_gate.py** - Determines the appropriate tools and whether the prompt requires context history.
3. **history_budget.py** - Manages the context window size.
4. **runner.py** - Dispatches the prompt to the appropriate model or tool.

A parallel **RAG pipeline** (`sync_rag.py` → Qdrant) maintains a vector index of homelab documentation, wiki pages, and repo files, enabling tool calls like `rag_search` to retrieve grounded answers efficiently.

### Key Design Decisions

| Component | Model Used | Purpose |
|-----------|-----------|---------|
| Triage | `qwen2.5-3b-instruct` | Fast tier classification |
| Capability Gate | `qwen2.5-3b-instruct` | Intent + tool matching |
| Reasoning | 14B / 32B+ (routed) | Actual task execution |

The 3B router model is queried via the `ROUTER_URL` endpoint, which is compatible with OpenAI's `/chat/completions` and `/models` API. Both `router_triage.py` and `capability_gate.py` share this endpoint to minimize routing overhead.

## 2. Configuration & Components

### router_triage.py — Tier Classification

This script classifies user prompts into one of three tiers:

- **CHAT** — Greetings, thanks, simple conversational replies, no tools or multi-step planning.
- **CODE** — Single-file scripts, shell commands, tool lookups, memory/history search, status checks, git/file operations.
- **STRATEGY** — Architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis, system planning.

### capability_gate.py — Intent & Tool Matching

This script determines the appropriate tools and whether the prompt requires context history:

- **Intent** — Classifies the prompt as **REASONING**, **ACTION_AVAILABLE**, or **ACTION_MISSING**.
- **Tool Matching** — Selects the appropriate tool from the `REGISTRY` based on the intent and prompt content.

### history_budget.py — Context Window Management

This script manages the context window size, ensuring that the model does not exceed the VRAM limit by trimming the context history as needed.

### runner.py — Prompt Dispatch

This script dispatches the prompt to the appropriate model or tool based on the classification and tool selection.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **ROUTER_URL** — Exposed on port 8080 for HTTP requests.
- **RAG_URL** — Exposed on port 6333 for Qdrant vector database.

### systemd

- **lab-runner.service** — Manages the main lab-runner service.
- **rag-sync.service** — Manages the RAG index synchronization service.

### Playbooks

- **deploy_lab_runner.yml** — Deploys the lab-runner service and its dependencies.
- **sync_rag_index.yml** — Synchronizes the RAG index with the homelab documentation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM** — Video RAM, a type of memory used in graphics processing units (GPUs) to store images and other data.
- **Qdrant** — An open-source vector database designed for efficient similarity search and clustering of large datasets.
- **CHAT** — Short for "chatbot," a type of artificial intelligence designed to simulate human conversation.
- **CODE** — Short for "coding," the process of writing computer programs.
- **STRATEGY** — A plan or approach to achieve a specific goal or set of goals.
- **REASONING** — The process of using logic and facts to arrive at a conclusion or decision.
- **ACTION_AVAILABLE** — A prompt that requires the execution of a specific action or task.
- **ACTION_MISSING** — A prompt that explicitly commands an external action or hardware control that cannot be performed by the available tools.
- **REGISTRY** — A collection of tools and resources that can be used to execute tasks.
- **CONTEXT_HISTORY** — A record of previous interactions or tasks that can be used to provide context for current tasks.
- **TOOL_NAME** — The name of a specific tool or resource.
- **TOOL_DESC** — A description of a specific tool or resource.
- **RAG_INDEX_URL** — The URL for the Qdrant vector database index.
- **HASH_CACHE** — A cache of file hashes to determine if a file has changed.
- **SKIP_PARTS** — A list of file or directory names to skip during the RAG index synchronization.
- **ALLOWED_EXTS** — A list of file extensions that are allowed during the RAG index synchronization.
- **WIKI_REPO** — The path to the OtterWiki repository.

By understanding the purpose, architecture, configuration, and deployment of the Capability Gate, Context Budget, and RAG Pipeline, homelab owners can effectively manage and optimize their AI-driven infrastructure.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:33 AM EST.*
