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

### history_budget.py — Context Window Management

This script manages the context window size, ensuring that the model does not exceed the available VRAM.

### runner.py — Prompt Dispatch

This script dispatches the prompt to the appropriate model or tool based on the classification and tool selection.

## 3. Deployment & Wiring

### Ports

- **ROUTER_URL** — The endpoint for the 3B router model, compatible with OpenAI's API.
- **RAG_URL** — The endpoint for the Qdrant vector index.

### Systemd Services

- **router_triage.service** — Runs `router_triage.py` to classify user prompts.
- **capability_gate.service** — Runs `capability_gate.py` to determine tools and context requirements.
- **history_budget.service** — Runs `history_budget.py` to manage context window size.
- **runner.service** — Runs `runner.py` to dispatch prompts to appropriate models or tools.
- **sync_rag.service** — Runs `sync_rag.py` to update the Qdrant vector index.

### Playbooks

- **deploy.yml** — Deploys the Capability Gate and RAG pipeline components.
- **update.yml** — Updates the Qdrant vector index.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM** — Video RAM, a type of memory used to store images and other data for display on a computer screen.
- **Qdrant** — A vector database designed for efficient similarity search and clustering of large datasets.
- **OpenAI API** — A set of APIs provided by OpenAI for interacting with their language models and other services.
- **Systemd** — A system and service manager for Linux operating systems.
- **Playbook** — A script or set of instructions used to automate the deployment and management of software and infrastructure.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:43 PM EST.*
