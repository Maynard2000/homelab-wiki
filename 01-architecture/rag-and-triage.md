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

- **Intent** — Classifies the prompt into **REASONING**, **ACTION_AVAILABLE**, or **ACTION_MISSING**.
- **Tool Matching** — Selects tools from a registry based on the prompt's requirements.
- **Context History** — Manages whether the prompt requires historical context.

### history_budget.py — Context Window Management

This script manages the context window size to ensure that the model does not exceed its VRAM limits:

- **Window Size** — Adjusts the context window based on the prompt's complexity.
- **Token Count** — Counts the number of tokens in the prompt to ensure it stays within the model's capacity.

### runner.py — Prompt Dispatch

This script dispatches the prompt to the appropriate model or tool:

- **Model Selection** — Routes the prompt to the appropriate model based on the tier classification.
- **Tool Execution** — Executes the selected tools and combines their outputs.
- **Context Management** — Manages the context window for multi-step prompts.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **ROUTER_URL** — The endpoint for the 3B router model, typically accessible via HTTP/HTTPS.
- **RAG_URL** — The endpoint for the Qdrant vector index, typically accessible via HTTP/HTTPS.

### systemd

- **lab-runner.service** — Manages the main lab-runner service, which includes the Capability Gate and RAG pipeline.
- **sync_rag.service** — Manages the RAG pipeline service, which rebuilds or updates the Qdrant index.

### Playbooks

- **deploy_lab_runner.yml** — Deploys the lab-runner service, including the Capability Gate and RAG pipeline.
- **deploy_rag_pipeline.yml** — Deploys the RAG pipeline service, which rebuilds or updates the Qdrant index.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM** — Video RAM, a type of memory used to store images and other data for display on a computer screen.
- **Qdrant** — A vector search engine that allows for efficient similarity search and retrieval of data.
- **Ansible** — An open-source automation tool that simplifies IT infrastructure management.
- **systemd** — A system and service manager for Linux operating systems, providing a system and service manager for Linux operating systems.
- **HTTP/HTTPS** — Hypertext Transfer Protocol (HTTP) and Hypertext Transfer Protocol Secure (HTTPS), protocols used for transmitting data over the internet.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:18 PM EST.*
