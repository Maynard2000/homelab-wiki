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
- **Tool Matching** — Selects the appropriate tool from the `REGISTRY` based on the prompt's intent.

### history_budget.py — Context Window Management

This script manages the context window size, ensuring that the model does not exceed the available VRAM.

### runner.py — Prompt Dispatch

This script dispatches the prompt to the appropriate model or tool based on the classification and tool selection.

## 3. Deployment & Wiring

### Ports

- **ROUTER_URL** — The endpoint for the 3B router model, typically accessible via a web server.
- **RAG_URL** — The endpoint for the Qdrant vector index, used by the RAG pipeline.

### systemd

- **lab-runner.service** — Manages the main lab-runner service, which includes the Capability Gate and RAG pipeline.
- **rag-sync.service** — Manages the RAG pipeline synchronization service, which updates the Qdrant index.

### Playbooks

- **lab-runner.yml** — Ansible playbook for deploying and configuring the lab-runner service.
- **rag-sync.yml** — Ansible playbook for deploying and configuring the RAG pipeline synchronization service.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM** — Video RAM, a type of memory used in graphics processing units (GPUs) to store data for rendering.
- **Qdrant** — A vector database used for efficient similarity search and retrieval.
- **Ansible** — An open-source automation tool for configuration management, application deployment, and task automation.
- **JSON** — JavaScript Object Notation, a lightweight data-interchange format that is easy for humans to read and write and easy for machines to parse and generate.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:54 PM EST.*
