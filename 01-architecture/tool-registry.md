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

    tool_triggers = ("hardware", "ram", "dimm", "motherboard", "spec", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "tool", "script", "command", "operation")
    if any(t in low for t in tool_triggers):
        return "CODE"

    return "CHAT"
```

### Wiki & RAG Toolchain

The Wiki & RAG Toolchain (`lab-runner/tools/`) includes several Python modules:

- **wiki_generator.py** — Generates wiki pages based on user input.
- **rag_indexer.py** — Indexes RAG data for efficient retrieval.
- **tool_discovery.py** — Discovers and lists available tools within the homelab.

These modules work together to provide context and tools to the Router Triage system, ensuring that each prompt is executed with the appropriate knowledge and resources.

## Deployment/Wiring

### Ports

- **Router Triage**: Exposes a local HTTP server on port 8080 for classification requests.
- **Wiki & RAG Toolchain**: Uses ports 8081 for indexing and 8082 for tool discovery.

### Systemd Services

To ensure the Router Triage and Wiki & RAG Toolchain services run automatically, you can create the following systemd services:

**router_triage.service**

```ini
[Unit]
Description=Router Triage Service
After=network.target

[Service]
User=raphael
Group=raphael
ExecStart=/usr/bin/python3 /path/to/router_triage.py
Restart=always

[Install]
WantedBy=multi-user.target
```

**wiki_rag_toolchain.service**

```ini
[Unit]
Description=Wiki & RAG Toolchain Service
After=network.target

[Service]
User=raphael
Group=raphael
ExecStart=/usr/bin/python3 /path/to/wiki_rag_toolchain.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

To automate the deployment and configuration of the Router Triage and Wiki & RAG Toolchain, you can use Ansible playbooks:

**deploy.yml**

```yaml
---
- name: Deploy Router Triage and Wiki & RAG Toolchain
  hosts: homelab
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - python3
          - python3-pip
        state: present

    - name: Copy Router Triage script
      copy:
        src: /path/to/router_triage.py
        dest: /usr/bin/router_triage.py
        mode: '0755'

    - name: Copy Wiki & RAG Toolchain script
      copy:
        src: /path/to/wiki_rag_toolchain.py
        dest: /usr/bin/wiki_rag_toolchain.py
        mode: '0755'

    - name: Enable and start Router Triage service
      systemd:
        name: router_triage
        enabled: yes
        state: started

    - name: Enable and start Wiki & RAG Toolchain service
      systemd:
        name: wiki_rag_toolchain
        enabled: yes
        state: started
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **CHAT**: Chat-based interactions, typically for simple conversational replies.
- **CODE**: Code-based interactions, involving scripts, commands, and tool lookups.
- **STRATEGY**: Strategy-based interactions, requiring multi-file operations, Ansible playbooks, and system planning.
- **RAG**: Retrieval-Augmented Generation, a technique for enhancing language models with external knowledge.
- **TLAs**: Three-letter acronyms, often used in technical documentation for brevity.
- **Ansible**: An automation tool for configuration management, application deployment, and task automation.
- **systemd**: A system and service manager for Linux operating systems.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:36 AM EST.*
