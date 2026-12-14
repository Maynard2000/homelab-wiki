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

This script manages the context window size, ensuring that the prompt does not exceed the model's VRAM limits:

- **Window Size** — Adjusts the context window size based on the prompt's complexity.
- **Token Count** — Counts the number of tokens in the prompt and context history.
- **Trimming** — Trims the context history if it exceeds the token limit.

### runner.py — Prompt Dispatch

This script dispatches the prompt to the appropriate model or tool:

- **Model Selection** — Routes the prompt to the 3B router model for triage or the appropriate large model for reasoning.
- **Tool Execution** — Executes the selected tools and combines their outputs.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **ROUTER_URL** — The endpoint for querying the 3B router model, typically accessible via `http://router-host:8080`.
- **RAG_URL** — The endpoint for accessing the Qdrant RAG index, typically accessible via `http://rag-host:6333`.

### systemd

- **router_triage.service** — Manages the `router_triage.py` script, ensuring it runs continuously.
- **capability_gate.service** — Manages the `capability_gate.py` script, ensuring it runs continuously.
- **history_budget.service** — Manages the `history_budget.py` script, ensuring it runs continuously.
- **runner.service** — Manages the `runner.py` script, ensuring it runs continuously.
- **sync_rag.service** — Manages the `sync_rag.py` script, ensuring it runs continuously.

### Playbooks

- **deploy.yml** — Deploys the Capability Gate subsystem and RAG pipeline to the homelab.
- **update.yml** — Updates the Capability Gate subsystem and RAG pipeline to the latest version.
- **rollback.yml** — Rolls back the Capability Gate subsystem and RAG pipeline to a previous version.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM** — Video RAM, a type of memory used to store images and other graphical data in a computer's video card.
- **Qdrant** — An open-source vector search engine designed for efficient similarity search and clustering of large datasets.
- **CHAT** — Short for "chatbot," a type of artificial intelligence designed to simulate human conversation.
- **CODE** — Short for "coding," the process of writing computer programs.
- **STRATEGY** — A plan or approach for achieving a specific goal.
- **REASONING** — The process of using logic and facts to draw conclusions.
- **ACTION_AVAILABLE** — A request that can be fulfilled by the available tools.
- **ACTION_MISSING** — A request that cannot be fulfilled by the available tools.
- **TOOL_REGISTRY** — A list of available tools that can be used to fulfill user requests.
- **CONTEXT_HISTORY** — A record of previous interactions between the user and the system, used to provide context for the current prompt.
- **TOKEN_COUNT** — The number of tokens in a prompt, used to determine the appropriate context window size.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:02 PM EST.*
