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

Determines the intent behind the user prompt and matches it with available tools. It outputs a JSON object with the following fields:

- `intent`: `REASONING`, `ACTION_AVAILABLE`, or `ACTION_MISSING`
- `matched_tools`: List of tools that can handle the prompt
- `mutating`: `true` if the user explicitly asks to write, save, edit, restart, deploy, create, delete, or commit
- `missing_capability`: Short phrase indicating the missing capability if `intent` is `ACTION_MISSING`

### history_budget.py — Context Window Management

Manages the context window by trimming the conversation history to ensure it does not exceed the VRAM capacity of the reasoning model. It keeps the most relevant context while removing older or less important messages.

### runner.py — Model Dispatch

Dispatches the prompt to the appropriate model based on the output from `router_triage.py` and `capability_gate.py`. It handles the actual execution of the task.

## 3. Deployment & Wiring

### Ports

- `ROUTER_URL`: The endpoint for querying the router model (e.g., `http://router-host:8080`)
- `RAG_URL`: The endpoint for the Qdrant vector index (e.g., `http://rag-host:6333`)

### Systemd Services

- `router.service`: Manages the `router_triage.py` script
- `capability.service`: Manages the `capability_gate.py` script
- `history.service`: Manages the `history_budget.py` script
- `runner.service`: Manages the `runner.py` script
- `sync_rag.service`: Manages the `sync_rag.py` script

### Playbooks

- `deploy.yml`: Deploys all the necessary components and services
- `update.yml`: Updates the existing components and services

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM**: Video RAM, a type of memory used in graphics processing units to store images and other data.
- **Qdrant**: An open-source vector similarity search engine.
- **CHAT**: Chat, a type of interaction where the user and the system exchange messages in a conversational manner.
- **CODE**: Code, a type of interaction where the user provides a script or command for the system to execute.
- **STRATEGY**: Strategy, a type of interaction where the user provides a high-level plan or architecture for the system to execute.
- **Triage**: Triage, the process of sorting and prioritizing tasks or prompts based on their urgency and importance.
- **Intent**: Intent, the purpose or goal behind a user's prompt or action.
- **Tool Matching**: Tool Matching, the process of identifying and selecting the appropriate tools to handle a user's prompt or action.
- **Context Window Management**: Context Window Management, the process of managing the conversation history to ensure it does not exceed the VRAM capacity of the reasoning model.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:17 AM EST.*
