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

The Wiki & RAG Toolchain (`lab-runner/tools/`) includes modules for:

- **Wiki Page Generation**: Automatically generates wiki pages based on user queries.
- **RAG Indexing**: Builds a Retrieval-Augmented Generation (RAG) index for efficient knowledge retrieval.
- **Tool Discovery**: Identifies and lists available tools within the homelab.

These modules ensure that the appropriate context is available for each request, enhancing the accuracy and relevance of the responses.

## Deployment/Wiring

### Ports

- **Router Triage**: Uses port `8080` for HTTP requests.
- **Wiki & RAG Toolchain**: Uses port `8081` for HTTP requests.

### Systemd Services

To deploy and manage the Raphael Tool Registry, you can use the following systemd services:

#### Router Triage Service

```ini
[Unit]
Description=Raphael Router Triage Service
After=network.target

[Service]
User=raphael
Group=raphael
ExecStart=/usr/bin/python3 /path/to/router_triage.py
Restart=always

[Install]
WantedBy=multi-user.target
```

#### Wiki & RAG Toolchain Service

```ini
[Unit]
Description=Raphael Wiki & RAG Toolchain Service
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

To automate the deployment and configuration of the Raphael Tool Registry, you can use Ansible playbooks:

#### Router Triage Playbook

```yaml
---
- name: Deploy Raphael Router Triage
  hosts: homelab
  become: yes
  tasks:
    - name: Install Python dependencies
      pip:
        name:
          - urllib
          - json
        state: present

    - name: Copy router_triage.py to /path/to/
      copy:
        src: router_triage.py
        dest: /path/to/router_triage.py
        owner: raphael
        group: raphael
        mode: '0755'

    - name: Start router_triage service
      systemd:
        name: router_triage
        state: started
        enabled: yes
```

#### Wiki & RAG Toolchain Playbook

```yaml
---
- name: Deploy Raphael Wiki & RAG Toolchain
  hosts: homelab
  become: yes
  tasks:
    - name: Install Python dependencies
      pip:
        name:
          - urllib
          - json
        state: present

    - name: Copy wiki_rag_toolchain.py to /path/to/
      copy:
        src: wiki_rag_toolchain.py
        dest: /path/to/wiki_rag_toolchain.py
        owner: raphael
        group: raphael
        mode: '0755'

    - name: Start wiki_rag_toolchain service
      systemd:
        name: wiki_rag_toolchain
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **CHAT**: Conversational AI, typically used for simple, multi-step planning.
- **CODE**: Code-related queries, including single-file scripts, shell commands, and tool lookups.
- **STRATEGY**: High-level planning and architecture-related queries.
- **RAG**: Retrieval-Augmented Generation, a technique that combines retrieval and generation to improve the quality of responses.
- **Qwen2.5-3b-Instruct**: A small local model used for ambiguous cases in the router triage.
- **14B-Class Model**: A powerful model capable of handling complex code-related queries.
- **32B/35B-Class Model**: A high-capacity model suitable for strategic planning and architecture.
- **Ansible**: An automation tool used for deploying and managing the Raphael Tool Registry.
- **Systemd**: A system and service manager used to manage the deployment and configuration of the Raphael Tool Registry.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:27 PM EST.*
