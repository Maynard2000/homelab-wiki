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

### capability_gate.py — Tool Matching

This script determines the appropriate tools and whether the prompt requires context history:

- **Intent Matching** — Determines if the prompt requires reasoning or action.
- **Tool Selection** — Selects the appropriate tool from the `REGISTRY` based on the intent and prompt content.
- **Context History** — Decides whether to include context history in the prompt.

### history_budget.py — Context Window Management

This script manages the context window size, ensuring that the prompt does not exceed the VRAM capacity of the model:

- **Window Size** — Sets the maximum number of tokens in the context window.
- **Token Count** — Counts the number of tokens in the current context.
- **Trimming** — Trims the context window if it exceeds the maximum size.

### runner.py — Prompt Dispatch

This script dispatches the prompt to the appropriate model or tool:

- **Model Selection** — Selects the appropriate model based on the prompt tier.
- **Tool Execution** — Executes the selected tool and returns the result.
- **Error Handling** — Handles errors and retries if necessary.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **ROUTER_URL** — The URL of the router model, typically `http://localhost:8080`.
- **RAG_URL** — The URL of the Qdrant vector index, typically `http://localhost:6333`.

### systemd

The following systemd services are used to manage the components:

- **router.service** — Manages the `router_triage.py` script.
- **capability.service** — Manages the `capability_gate.py` script.
- **history.service** — Manages the `history_budget.py` script.
- **runner.service** — Manages the `runner.py` script.
- **rag.service** — Manages the `sync_rag.py` script.

### Playbooks

The following Ansible playbooks are used to deploy and manage the components:

- **deploy.yml** — Deploys the components to the target host.
- **update.yml** — Updates the components to the latest version.
- **restart.yml** — Restarts the components to apply changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM** — Video RAM, a type of memory used to store graphics data in a computer's video card.
- **Qdrant** — A vector database that allows efficient similarity search and retrieval of data.
- **Ansible** — An open-source automation tool that automates application deployment, configuration management, and application orchestration.
- **systemd** — A system and service manager for Linux operating systems.
- **OpenAI API** — A set of APIs provided by OpenAI for interacting with their language models.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:36 PM EST.*
