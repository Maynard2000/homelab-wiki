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

- **CHAT** — Greetings, thanks, simple conversational replies
- **CODE** — Single-file scripts, shell commands, tool lookups, memory/history search, status checks, git/file operations
- **STRATEGY** — Architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis, system planning

### capability_gate.py — Tool Matching

This script determines the appropriate tools and whether the prompt requires context history:

- **Intent** — Classifies the user's intent as **REASONING**, **ACTION_AVAILABLE**, or **ACTION_MISSING**.
- **Tool Matching** — Selects the appropriate tools from the `REGISTRY` based on the user's intent.
- **Context History** — Decides whether the prompt requires access to the context history.

### history_budget.py — Context Window Management

This script manages the context window size to ensure that the model does not exceed its VRAM capacity:

- **Window Size** — Adjusts the context window size based on the complexity of the prompt.
- **Token Count** — Counts the number of tokens in the context window to prevent overflow.

### runner.py — Prompt Dispatch

This script dispatches the prompt to the appropriate model or tool:

- **Model Selection** — Routes the prompt to the appropriate model based on the tier classification.
- **Tool Execution** — Executes the selected tools and returns the results.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **ROUTER_URL** — The endpoint for the 3B router model, typically accessible via `http://<router-host>:<port>/chat/completions`.
- **RAG_URL** — The endpoint for the Qdrant vector index, typically accessible via `http://<rag-host>:<port>/index`.

### systemd

To deploy the subsystem, you can use the following systemd service files:

- **router.service** — Manages the `router_triage.py` script.
- **capability.service** — Manages the `capability_gate.py` script.
- **history.service** — Manages the `history_budget.py` script.
- **runner.service** — Manages the `runner.py` script.
- **rag.service** — Manages the `sync_rag.py` script.

### Playbooks

To deploy the subsystem using Ansible, you can use the following playbooks:

- **deploy_router.yml** — Deploys the `router_triage.py` script.
- **deploy_capability.yml** — Deploys the `capability_gate.py` script.
- **deploy_history.yml** — Deploys the `history_budget.py` script.
- **deploy_runner.yml** — Deploys the `runner.py` script.
- **deploy_rag.yml** — Deploys the `sync_rag.py` script.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM** — Video RAM, a type of memory used in graphics processing units (GPUs) to store images and other data.
- **Qdrant** — An open-source vector search engine designed for efficient similarity search and clustering of large datasets.
- **OpenAI API** — A set of APIs provided by OpenAI for interacting with their language models, including GPT-3 and GPT-4.
- **systemd** — A system and service manager for Linux operating systems, designed to start, stop, and manage system services.
- **Ansible** — An automation tool for configuration management, application deployment, and task automation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:50 AM EST.*
