# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

This subsystem acts as the **Tier-0 intelligence layer** of lab-runner, ensuring that user prompts are routed to the appropriate models and tools based on their complexity and requirements. The architecture is designed to achieve **VRAM isolation** by using a small 3B model for routing and triage, while larger models (14B, 32B+) handle the actual reasoning and task execution.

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

- **CHAT** — Greetings, thanks, simple conversational replies. No tools needed.
- **CODE** — Single-file scripts, shell commands, tool lookups, memory/history search, status checks, git/file operations.
- **STRATEGY** — Architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis, system planning.

### capability_gate.py — Intent & Tool Matching

This script determines the appropriate tools and whether the prompt requires context history. It uses a JSON prompt to classify the user intent and match it with available tools.

### history_budget.py — Context Window Management

This script manages the size of the context window, ensuring that the model does not carry unnecessary historical context.

### runner.py — Dispatch

This script dispatches the user prompt to the appropriate model or tool based on the classification and tool matching results.

### sync_rag.py — RAG Pipeline

This script maintains a vector index of homelab documentation, wiki pages, and repo files, enabling efficient retrieval of grounded answers through tool calls like `rag_search`.

## 3. Deployment & Wiring

### Ports

- **ROUTER_URL** — OpenAI-compatible `/chat/completions` and `/models` API endpoint.
- **RAG_URL** — Qdrant vector index endpoint.

### systemd Services

- **router_triage.service** — Manages the `router_triage.py` script.
- **capability_gate.service** — Manages the `capability_gate.py` script.
- **history_budget.service** — Manages the `history_budget.py` script.
- **runner.service** — Manages the `runner.py` script.
- **sync_rag.service** — Manages the `sync_rag.py` script.

### Playbooks

- **deploy.yml** — Deploys all necessary components and services.
- **update.yml** — Updates the RAG index and other components.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM** — Video RAM, a type of memory used in graphics processing units to store images and other data.
- **QDRANT** — A vector database that allows efficient similarity search and retrieval of data.
- **CHAT** — Short for chatbot, a type of artificial intelligence designed to simulate human conversation.
- **CODE** — Short for coding, the process of writing computer programs.
- **STRATEGY** — A plan or approach to achieve a specific goal.
- **TOOL** — A software application or program used to perform a specific task.
- **CONTEXT** — The information or data that provides background and helps understand a particular situation or task.
- **HISTORY** — A record of past events or actions.
- **RAG** — Retrieval-Augmented Generation, a technique that combines retrieval-based and generation-based approaches to improve the quality of generated text.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:34 AM EST.*
