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

- **CHAT** — Greetings, thanks, simple conversational replies
- **CODE** — Single-file scripts, shell commands, tool lookups, memory/history search, status checks, git/file operations
- **STRATEGY** — Architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis, system planning

### capability_gate.py — Tool Matching

This script determines the appropriate tools and whether the prompt requires context history:

- **Intent + Tool Matching**: Analyzes the user prompt to identify the required tools and whether context history is needed.

### history_budget.py — Context Window Management

This script manages the context window size to ensure that the model does not exceed its VRAM limits:

- **Context Window Size**: Adjusts the size of the context window based on the complexity of the prompt.

### runner.py — Prompt Dispatch

This script dispatches the prompt to the appropriate model or tool:

- **Model/Tool Dispatch**: Routes the prompt to the correct model or tool based on the classification and tool matching results.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Router Model**: Listens on `ROUTER_URL` (e.g., `http://localhost:8000`)
- **RAG Pipeline**: Listens on `RAG_URL` (e.g., `http://localhost:8001`)

### systemd

- **router_triage.service**: Manages the `router_triage.py` script
- **capability_gate.service**: Manages the `capability_gate.py` script
- **history_budget.service**: Manages the `history_budget.py` script
- **runner.service**: Manages the `runner.py` script
- **sync_rag.service**: Manages the `sync_rag.py` script

### Playbooks

- **deploy.yml**: Deploys the subsystem to the homelab
- **update.yml**: Updates the subsystem to the latest version
- **rollback.yml**: Rolls back the subsystem to a previous version

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM**: Video RAM, a type of memory used to store images and other data for display on a computer screen.
- **Qdrant**: An open-source vector search engine that allows for efficient similarity search and retrieval of data.
- **CHAT**: Chat, a type of communication where messages are exchanged in a back-and-forth manner.
- **CODE**: Code, a set of instructions written in a programming language that are executed by a computer.
- **STRATEGY**: Strategy, a plan or approach for achieving a specific goal or set of goals.
- **Triage**: Triage, the process of sorting and prioritizing tasks or patients based on their urgency and severity.
- **Router Model**: A model used for routing and classifying user prompts.
- **Capability Gate**: A model used for determining the appropriate tools and whether the prompt requires context history.
- **History Budget**: A model used for managing the context window size to ensure that the model does not exceed its VRAM limits.
- **Runner**: A script used for dispatching prompts to the appropriate model or tool.
- **RAG Pipeline**: A pipeline used for maintaining a vector index of homelab documentation, wiki pages, and repo files, enabling tool calls like `rag_search` to retrieve grounded answers efficiently.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:11 AM EST.*
