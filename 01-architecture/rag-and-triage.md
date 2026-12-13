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

- **Intent** — Classifies the prompt into `REASONING`, `ACTION_AVAILABLE`, or `ACTION_MISSING`.
- **Tool Matching** — Selects the appropriate tools from a registry based on the intent and prompt content.

### history_budget.py — Context Window Management

This script manages the context window size, ensuring that the model does not exceed the available VRAM by limiting the amount of context history it can access.

### runner.py — Prompt Dispatch

This script dispatches the prompt to the appropriate model or tool based on the classification and tool selection:

- **Model Dispatch** — Routes the prompt to the 14B or 32B+ model for reasoning and task execution.
- **Tool Dispatch** — Invokes the selected tools to perform the requested actions.

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Router Triage** — `ROUTER_URL` (e.g., `http://localhost:8080`)
- **RAG Index** — `RAG_URL` (e.g., `http://localhost:6333`)

### systemd

The following systemd services manage the components:

- **router_triage.service**
  ```ini
  [Unit]
  Description=Router Triage Service
  After=network.target

  [Service]
  ExecStart=/usr/bin/python3 /path/to/router_triage.py
  Restart=always

  [Install]
  WantedBy=multi-user.target
  ```

- **capability_gate.service**
  ```ini
  [Unit]
  Description=Capability Gate Service
  After=network.target

  [Service]
  ExecStart=/usr/bin/python3 /path/to/capability_gate.py
  Restart=always

  [Install]
  WantedBy=multi-user.target
  ```

- **history_budget.service**
  ```ini
  [Unit]
  Description=History Budget Service
  After=network.target

  [Service]
  ExecStart=/usr/bin/python3 /path/to/history_budget.py
  Restart=always

  [Install]
  WantedBy=multi-user.target
  ```

- **runner.service**
  ```ini
  [Unit]
  Description=Runner Service
  After=network.target

  [Service]
  ExecStart=/usr/bin/python3 /path/to/runner.py
  Restart=always

  [Install]
  WantedBy=multi-user.target
  ```

- **sync_rag.service**
  ```ini
  [Unit]
  Description=Sync RAG Service
  After=network.target

  [Service]
  ExecStart=/usr/bin/python3 /path/to/sync_rag.py
  Restart=always

  [Install]
  WantedBy=multi-user.target
  ```

### Playbooks

The following Ansible playbooks automate the deployment and configuration:

- **deploy.yml**
  ```yaml
  ---
  - name: Deploy lab-runner components
    hosts: localhost
    tasks:
      - name: Install dependencies
        apt:
          name:
            - python3
            - python3-pip
          state: present

      - name: Copy configuration files
        copy:
          src: /path/to/config
          dest: /etc/lab-runner

      - name: Start services
        systemd:
          name: "{{ item }}"
          state: started
          enabled: yes
        loop:
          - router_triage
          - capability_gate
          - history_budget
          - runner
          - sync_rag
  ```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **VRAM** — Video Random Access Memory, a type of memory used in graphics processing units (GPUs) to store data for rendering.
- **Qdrant** — A vector database designed for efficient similarity search and clustering of large datasets.
- **RAG** — Retrieval-Augmented Generation, a technique that combines the strengths of retrieval-based and generative models to improve the quality of generated text.
- **Ansible** — An open-source automation tool that automates application deployment, configuration management, and application orchestration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:59 PM EST.*
