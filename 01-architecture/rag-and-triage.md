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
- **Tool Matching** — Selects tools from a registry based on the prompt's intent.
- **Context History** — Decides whether to include context history in the prompt.

### history_budget.py — Context Window Management

This script manages the context window size, ensuring that the prompt does not exceed the model's VRAM capacity:

- **Window Size** — Adjusts the context window based on the prompt's length and complexity.
- **Token Count** — Counts the number of tokens in the prompt to ensure it stays within the model's VRAM limits.

### runner.py — Prompt Dispatch

This script dispatches the prompt to the appropriate model or tool:

- **Model Selection** — Routes the prompt to the 3B router model for triage or the 14B/32B+ model for reasoning.
- **Tool Execution** — Executes the selected tools and combines their outputs into a single response.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Router Model** — Exposes a REST API on `ROUTER_URL` for classification and tool matching.
- **RAG Pipeline** — Exposes a REST API on `RAG_URL` for vector indexing and search.

### systemd

- **Router Service** — Runs `router_triage.py` and `capability_gate.py` as a systemd service.
- **RAG Service** — Runs `sync_rag.py` as a systemd service.

### Playbooks

- **Router Playbook** — Deploys and configures the router model and API.
- **RAG Playbook** — Deploys and configures the RAG pipeline and API.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM** — Video RAM, a type of memory used in graphics processing units (GPUs) to store data for rendering.
- **Triage** — The process of sorting and prioritizing tasks or patients based on their urgency and severity.
- **Intent** — The purpose or goal of a user's request or action.
- **Tool Matching** — The process of selecting the appropriate tools or resources to fulfill a user's request.
- **Context History** — The previous interactions or data that are relevant to a user's current request.
- **Token Count** — The number of discrete units of text (usually words or subwords) in a prompt or response.
- **REST API** — Representational State Transfer Application Programming Interface, a set of rules for building web services that allows for communication between different software systems.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:40 PM EST.*
