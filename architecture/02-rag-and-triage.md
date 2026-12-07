# Triage, Tool Loop & Incremental RAG Pipeline

## Overview

Raphael's request-handling architecture rests on three tightly coupled subsystems: the **tier triage classifier**, the **tool execution loop**, and the **incremental RAG indexing pipeline**. Together they ensure every user prompt is routed to the right model tier, executed with the appropriate tools, and kept in sync with the latest knowledge base. This deep-dive explains what each component does, how it is wired, and how data flows between them.

---

## 1. Tier Triage Classifier (`router_triage.py`)

### What It Does

The triage classifier is the first gate every incoming prompt passes through. It assigns exactly one tier—**CHAT**, **CODE**, or **STRATEGY**—which determines which downstream model handles the request.

| Tier | Target Model | Use Case |
|------|-------------|----------|
| CHAT | Qwen 2.5-3B (fast) | Greetings, acknowledgments, simple conversation |
| CODE | 14B / Tactician | Single-file scripts, shell commands, syntax fixes, git operations |
| STRATEGY | 32B/35B / Strategist | Architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis |

### Classification Logic (Ordered)

The `classify_tier()` function uses a cascading decision chain:

1. **Explicit mentions** — `@router`, `@3b` → CHAT; `@14b`, `@tactician` → CODE; `@32b`, `@35b`, `@strategist`, `@think` → STRATEGY
2. **Prompt length** — ≥ 601 characters → STRATEGY (long prompts imply complexity)
3. **Strategy keyword triggers** — "architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd" → STRATEGY
4. **Short-prompt heuristic** — If the prompt is ≤ 4 words and contains no known target identifiers (hostnames like `ai-master`, `z170n`, `agx-orin`, `orin-nano`) → CHAT

### Deployment & Wiring

- **Ports**: Not directly exposed; integrated into the `web.py` FastAPI server.
- **Systemd Units**: Not applicable; runs as part of the web server process.
- **Playbooks**: Not applicable; handled by Python scripts.
- **Data Flow**: Receives user prompts from `web.py`, classifies them, and forwards to the appropriate model via `web.py`.

---

## 2. Tool Execution Loop (`runner.py` & `web.py`)

### What It Does

The tool execution loop handles the actual processing of user requests. It routes prompts to the appropriate model based on the tier classification, executes tools if necessary, and manages the conversation state.

### Key Components

- **`runner.py`**: Acts as a client to the `web.py` server, sending user queries and receiving responses.
- **`web.py`**: Serves as the main API endpoint, handling incoming requests, managing conversation state, and interacting with models and tools.

### Deployment & Wiring

- **Ports**: Exposed on port 8090 (default) via FastAPI.
- **Systemd Units**: Not applicable; runs as part of the web server process.
- **Playbooks**: Not applicable; handled by Python scripts.
- **Data Flow**: Receives user queries from `runner.py`, classifies them using `router_triage.py`, routes to the appropriate model, executes tools if needed, and returns responses to `runner.py`.

---

## 3. Incremental RAG Indexing Pipeline (`sync_rag.py`)

### What It Does

The RAG (Retrieval-Augmented Generation) indexing pipeline ensures the knowledge base is up-to-date. It periodically rebuilds or incrementally updates the Qdrant RAG index from canonical Git files, skipping unchanged files.

### Key Components

- **`sync_rag.py`**: Collects documents from specified Git repositories, computes hashes, and updates the Qdrant index.

### Deployment & Wiring

- **Ports**: Not directly exposed; runs as a standalone script.
- **Systemd Units**: Can be configured as a systemd service for automated execution.
- **Playbooks**: Not applicable; handled by Python scripts.
- **Data Flow**: Collects documents from `homelab-iac` and `lab-runner` repositories, computes hashes, and updates the Qdrant index on `orin-nano`.

---

## 4. Capability Gate (`capability_gate.py`)

### What It Does

The capability gate evaluates user requests to determine if they can be fulfilled with the available tools and models. It classifies requests into three categories: REASONING, ACTION_AVAILABLE, or ACTION_MISSING.

### Key Components

- **`capability_gate.py`**: Evaluates user prompts and determines the appropriate action based on available tools and models.

### Deployment & Wiring

- **Ports**: Not directly exposed; integrated into the `web.py` FastAPI server.
- **Systemd Units**: Not applicable; runs as part of the web server process.
- **Playbooks**: Not applicable; handled by Python scripts.
- **Data Flow**: Receives user prompts from `web.py`, evaluates them, and forwards the appropriate action to the model or tool execution loop.

---

## 5. History Budget Management (`history_budget.py`)

### What It Does

The history budget manager ensures that the conversation history does not exceed a predefined limit. It packs the most relevant messages into the context and compacts the summary if necessary.

### Key Components

- **`history_budget.py`**: Manages the conversation history, estimating token usage and packing the most relevant messages into the context.

### Deployment & Wiring

- **Ports**: Not directly exposed; integrated into the `web.py` FastAPI server.
- **Systemd Units**: Not applicable; runs as part of the web server process.
- **Playbooks**: Not applicable; handled by Python scripts.
- **Data Flow**: Receives conversation threads from `web.py`, estimates token usage, packs relevant messages, and compacts the summary if necessary.

---

## Summary

The tier triage classifier, tool execution loop, incremental RAG indexing pipeline, capability gate, and history budget management work together to ensure that user requests are efficiently processed, the knowledge base is up-to-date, and the conversation history is managed effectively. Each component is tightly integrated into the overall architecture, with clear data flows and minimal dependencies.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:05 PM EST.*
