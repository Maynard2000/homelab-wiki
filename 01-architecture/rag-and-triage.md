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
- **Tool Matching** — Selects tools from the `REGISTRY` based on the prompt's intent.
- **Context History** — Decides whether to include context history in the prompt.

### history_budget.py — Context Window Management

This script manages the context window size to ensure that the model does not exceed its VRAM limits:

- **Window Size** — Adjusts the context window size based on the prompt's complexity and the available VRAM.
- **Token Count** — Counts the number of tokens in the context window to ensure it does not exceed the model's capacity.

### runner.py — Prompt Dispatch

This script dispatches the prompt to the appropriate model or tool:

- **Model Selection** — Routes the prompt to the 3B router model for triage or the appropriate 14B/32B+ model for reasoning.
- **Tool Execution** — Executes the selected tools and combines their outputs to form the final response.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Router Model** — Exposes the `ROUTER_URL` endpoint on port 8080.
- **RAG Index** — Exposes the Qdrant RAG index on port 6333.

### systemd

- **router_triage.service** — Manages the `router_triage.py` script.
- **capability_gate.service** — Manages the `capability_gate.py` script.
- **history_budget.service** — Manages the `history_budget.py` script.
- **runner.service** — Manages the `runner.py` script.
- **sync_rag.service** — Manages the `sync_rag.py` script.

### Playbooks

- **deploy.yml** — Deploys the Capability Gate subsystem and the RAG pipeline.
- **update.yml** — Updates the Capability Gate subsystem and the RAG pipeline.
- **rollback.yml** — Rolls back the Capability Gate subsystem and the RAG pipeline.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM** — Video RAM, a type of memory used in graphics processing units (GPUs) to store data that is currently being used by the GPU.
- **Qdrant** — A vector search engine that allows for efficient similarity search and retrieval of data.
- **CHAT** — A tier of user prompts that are classified as conversational and do not require tools or multi-step planning.
- **CODE** — A tier of user prompts that are classified as requiring tools or multi-step planning.
- **STRATEGY** — A tier of user prompts that are classified as requiring complex planning and decision-making.
- **REGISTRY** — A list of available tools that can be selected based on the user prompt's intent.
- **ROUTER_URL** — The endpoint used to query the 3B router model for triage.
- **RAG_INDEX_URL** — The endpoint used to access the Qdrant RAG index.
- **HASH_CACHE** — A cache of file hashes used to determine which files have changed and need to be updated in the RAG index.
- **SKIP_PARTS** — A list of file and directory names that should be skipped when collecting documentation for the RAG index.
- **ALLOWED_EXTS** — A list of file extensions that are allowed when collecting documentation for the RAG index.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:14 PM EST.*
