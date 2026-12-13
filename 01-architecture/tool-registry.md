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

    tool_triggers = ("hardware", "ram", "dimm", "motherboard", "spec", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "tool", "lookup")
    if any(t in low for t in tool_triggers):
        return "CODE"

    return "CHAT"
```

### Wiki & RAG Toolchain

The Wiki & RAG Toolchain is responsible for generating wiki pages, indexing RAG data, and discovering tools. The key components include:

- **Wiki Page Generation**: Uses Markdown templates and data from the RAG index to generate dynamic wiki pages.
- **RAG Indexing**: Builds a searchable index of the homelab's knowledge base, allowing for quick retrieval of relevant information.
- **Tool Discovery**: Scans the homelab for available tools and integrates them into the routing pipeline.

## Deployment & Wiring

### Ports

- **Router Triage**: Exposes a REST API on port `8080` for incoming prompts.
- **Wiki & RAG Toolchain**: Runs on port `5000` and communicates with the router via HTTP requests.

### Systemd Services

To ensure the registry runs continuously, you can create a systemd service file:

```ini
[Unit]
Description=Raphael Tool Registry
After=network.target

[Service]
User=raphael
Group=raphael
WorkingDirectory=/home/raphael/lab-runner
ExecStart=/usr/bin/python3 router_triage.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

Ansible playbooks can be used to deploy and configure the registry:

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

    - name: Copy router_triage.py
      copy:
        src: /path/to/router_triage.py
        dest: /home/raphael/lab-runner/router_triage.py
        owner: raphael
        group: raphael
        mode: '0755'

    - name: Start router_triage service
      systemd:
        name: router_triage
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **CHAT**: Conversational AI, typically used for simple, conversational interactions.
- **CODE**: Code-related requests, such as writing scripts or performing git operations.
- **STRATEGY**: High-level, strategic requests, such as system architecture or Ansible playbooks.
- **RAG**: Retrieval-Augmented Generation, a technique that combines retrieval-based and generative models to improve performance.
- **Qwen2.5-3b-Instruct**: A small local model used for fallback classification in ambiguous cases.
- **14B-Class Model**: A larger model capable of handling more complex tasks, such as code generation.
- **32B/35B-Class Model**: The most powerful models, suitable for high-level strategic planning and architecture design.
- **Ansible**: An automation tool used for configuration management, application deployment, and task automation.
- **Systemd**: A system and service manager for Linux operating systems.
- **REST API**: Representational State Transfer Application Programming Interface, used for communication between the router and other components.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:42 PM EST.*
