# Capability Gate, Context Budget & RAG Pipeline

## 1. Purpose & Architecture

This subsystem is the **Tier-0 intelligence layer** of lab-runner. Before any prompt reaches a reasoning model, it passes through three sequential gates that decide *what kind of model should handle it*, *which tools it may invoke*, and *how much context history to carry forward*. The design goal is **VRAM isolation**: a small 3B model handles routing and triage cheaply, reserving larger models (14B, 32B+) for tasks that genuinely need deep reasoning.

The pipeline flows as follows:

```
User Prompt
  → router_triage.py   (CHAT / CODE / STRATEGY tier)
  → capability_gate.py (intent + tool matching)
  → history_budget.py  (context window management)
  → runner.py          (dispatch to target model)
```

A parallel **RAG pipeline** (`sync_rag.py` → Qdrant) keeps a vector index of all homelab documentation, wiki pages, and repo files so that tool calls like `rag_search` can retrieve grounded answers without bloating context.

### Key Design Decisions

| Component | Model Used | Purpose |
|-----------|-----------|---------|
| Triage | `qwen2.5-3b-instruct` | Fast tier classification |
| Capability Gate | `qwen2.5-3b-instruct` | Intent + tool matching |
| Reasoning | 14B / 32B+ (routed) | Actual task execution |

The 3B router model is queried via the `ROUTER_URL` endpoint (OpenAI-compatible `/chat/completions` and `/models` API). Both `router_triage.py` and `capability_gate.py` share this endpoint, keeping the routing footprint minimal.

## 2. Configuration & Components

### router_triage.py — Tier Classification

Classifies every prompt into exactly one of three tiers:

- **CHAT** — greetings, thanks, simple conversational replies. No tools needed.
- **CODE** — single-file scripts, shell commands, tool lookups, memory/history search, status checks, git/file operations.
- **STRATEGY** — architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis, system planning.

### capability_gate.py — Intent & Tool Matching

Determines the intent of the user prompt and matches it with available tools:

- **Intent** — Classifies the prompt as `REASONING`, `ACTION_AVAILABLE`, or `ACTION_MISSING`.
- **Tool Matching** — Selects the appropriate tool from the `REGISTRY` based on the prompt's intent.

### history_budget.py — Context Window Management

Manages the context window size to ensure that the model does not consume excessive VRAM:

- **Context Window** — Limits the amount of historical context passed to the model to prevent resource exhaustion.

### runner.py — Model Dispatch

Dispatches the prompt to the appropriate model based on the routing and triage decisions:

- **Model Selection** — Routes the prompt to the 3B router model for triage and the 14B/32B+ model for actual reasoning.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Router Model** — Listens on `ROUTER_URL` (default: `http://localhost:8080`).
- **Qdrant** — Listens on `RAG_URL` (default: `http://localhost:6333`).

### systemd

- **Router Service** — Manages the `router_triage.py` service.
- **Capability Gate Service** — Manages the `capability_gate.py` service.
- **History Budget Service** — Manages the `history_budget.py` service.
- **Runner Service** — Manages the `runner.py` service.
- **RAG Sync Service** — Manages the `sync_rag.py` service.

### Playbooks

- **Install Playbook** — Installs all necessary dependencies and configurations.
- **Deploy Playbook** — Deploys the services to the target machine.
- **Update Playbook** — Updates the services to the latest version.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM** — Video RAM, a type of memory used in graphics processing units to store images and data.
- **Qdrant** — An open-source vector similarity search engine.
- **OpenAI API** — A set of APIs provided by OpenAI for interacting with their models.
- **systemd** — A system and service manager for Linux operating systems.
- **Playbook** — A set of instructions for automating a task or process.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:56 AM EST.*
