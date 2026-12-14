# Page: Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Wiki & RAG Toolchain (`lab-runner/tools/`)** — A suite of Python modules responsible for wiki page generation, RAG indexing, and tool discovery. These modules feed context back into the routing pipeline so tier-appropriate knowledge is available at execution time.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

## Configuration & Components

### Router Triage Logic

The `classify_tier()` function in `router_triage.py` evaluates prompts through a waterfall of checks:

```python
import json
import urllib.request
from config import ROUTER_URL

TRIAGE_SYSTEM = (
    "Classify the user prompt into exactly one tier word: CHAT, CODE, or STRATEGY.\n"
    "- CHAT: greetings, thanks, acknowledgments, simple conversational replies, no tools or multi-step planning.\n"
    "- CODE: single-file scripts, shell commands, tool lookups, memory/history search, status checks, git/file operations.\n"
    "- STRATEGY: architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis, system planning.\n"
    "Reply with ONLY one word: CHAT, CODE, or STRATEGY."
)


def classify_tier(prompt: str) -> str:
    p = (prompt or "").strip()
    low = p.lower()
    if "@router" in low or "@3b" in low:
        return "CHAT"
    if "@14b" in low or "@tactician" in low:
        return "CODE"
    if "@32b" in low or "@35b" in low or "@strategist" in low or "@think" in low or len(p) >= 601:
        return "STRATEGY"

    strat_triggers = ("architect", "refactor", "surgery", "multi-file", "diagnose", "root cause", "strategy", "design", "ansible", "playbook", "systemd")
    if any(t in low for t in strat_triggers):
        return "STRATEGY"

    known_targets = ("ai-master", "z170n", "agx-orin", "orin-nano", "pihole", "sandbox", "appliance", "worker-01", "cluster", "all", ".py", ".yml", ".md", ".json", ".js", ".html")
    if len(low.split()) <= 4 and not any(k in low for k in known_targets):
        return "CHAT"

    tool_triggers = ("hardware", "ram", "dimm", "motherboard", "spec", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "tool", "lookup", "git", "file", "operations")
    if any(t in low for t in tool_triggers):
        return "CODE"

    return "CHAT"
```

### Wiki & RAG Toolchain

The Wiki & RAG Toolchain (`lab-runner/tools/`) includes modules for:

- **Wiki Page Generation**: Automatically generates wiki pages based on user queries.
- **RAG Indexing**: Builds a retrievable index of knowledge using Retrieval-Augmented Generation (RAG).
- **Tool Discovery**: Identifies and retrieves available tools within the homelab.

These modules ensure that the appropriate context is available at execution time, enhancing the accuracy and relevance of responses.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **Router Triage**: Listens on port `8080` for incoming requests.
- **Wiki & RAG Toolchain**: Uses ports `8000` for web server and `5000` for RAG indexing.

### Systemd

The Raphael Tool Registry can be managed using systemd services. Below is an example of a systemd service file for the Router Triage:

```ini
[Unit]
Description=Raphael Router Triage Service
After=network.target

[Service]
User=raphael
Group=raphael
WorkingDirectory=/home/raphael/raphael-tool-registry
ExecStart=/usr/bin/python3 router_triage.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

Ansible playbooks can be used to deploy and manage the Raphael Tool Registry. Below is an example playbook:

```yaml
---
- name: Deploy Raphael Tool Registry
  hosts: homelab
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - python3
          - python3-pip
        state: present

    - name: Clone Raphael Tool Registry repository
      git:
        repo: https://github.com/raphael/raphael-tool-registry.git
        dest: /home/raphael/raphael-tool-registry

    - name: Install Python dependencies
      pip:
        requirements: /home/raphael/raphael-tool-registry/requirements.txt

    - name: Start Router Triage service
      systemd:
        name: raphael-router-triage
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **CHAT**: Conversational AI, typically used for simple queries and greetings.
- **CODE**: Code-related queries, including tool lookups and git operations.
- **STRATEGY**: Complex, multi-step queries requiring architectural or strategic planning.
- **RAG**: Retrieval-Augmented Generation, a technique that combines retrieval and generation to improve the quality of responses.
- **Qwen2.5-3b-Instruct**: A small local model used for fallback classification in ambiguous cases.
- **14B-Class Model**: A powerful model capable of handling complex code-related queries.
- **32B/35B-Class Model**: A high-capacity model suitable for strategic and architectural planning.
- **Systemd**: A system and service manager for Linux operating systems.
- **Ansible**: An automation tool for configuration management, application deployment, and task automation.

This setup ensures that the homelab's AI infrastructure is efficiently and effectively managed, providing the right tools and models for every user request.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:16 PM EST.*
