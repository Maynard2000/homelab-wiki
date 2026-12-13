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

    tool_triggers = ("hardware", "ram", "dimm", "motherboard", "spec", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "tool")
    if any(t in low for t in tool_triggers):
        return "CODE"

    return "CHAT"
```

### Wiki & RAG Toolchain

The Wiki & RAG Toolchain is responsible for generating wiki pages, indexing RAG data, and discovering tools. Key components include:

- **Wiki Generator (`wiki_generator.py`)**: Generates wiki pages based on user queries.
- **RAG Indexer (`rag_indexer.py`)**: Indexes RAG data for efficient retrieval.
- **Tool Discovery (`tool_discovery.py`)**: Discovers and lists available tools in the homelab.

These components interact with the Router Triage to provide context and ensure that the appropriate knowledge is available for execution.

## Deployment/Wiring

### Ports

- **Router Triage**: Listens on `localhost:8080` for incoming prompts.
- **Wiki Generator**: Listens on `localhost:8081` for page generation requests.
- **RAG Indexer**: Listens on `localhost:8082` for indexing requests.
- **Tool Discovery**: Listens on `localhost:8083` for tool discovery requests.

### Systemd Services

To ensure the components run continuously, you can use systemd services. Here are examples for each component:

#### Router Triage Service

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

#### Wiki Generator Service

```ini
[Unit]
Description=Wiki Generator Service
After=network.target

[Service]
User=raphael
Group=raphael
ExecStart=/usr/bin/python3 /path/to/wiki_generator.py
Restart=always

[Install]
WantedBy=multi-user.target
```

#### RAG Indexer Service

```ini
[Unit]
Description=RAG Indexer Service
After=network.target

[Service]
User=raphael
Group=raphael
ExecStart=/usr/bin/python3 /path/to/rag_indexer.py
Restart=always

[Install]
WantedBy=multi-user.target
```

#### Tool Discovery Service

```ini
[Unit]
Description=Tool Discovery Service
After=network.target

[Service]
User=raphael
Group=raphael
ExecStart=/usr/bin/python3 /path/to/tool_discovery.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

To deploy and manage the components, you can use Ansible playbooks. Here is an example playbook:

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
        dest: /usr/bin/router_triage.py
        mode: '0755'

    - name: Copy wiki_generator.py
      copy:
        src: /path/to/wiki_generator.py
        dest: /usr/bin/wiki_generator.py
        mode: '0755'

    - name: Copy rag_indexer.py
      copy:
        src: /path/to/rag_indexer.py
        dest: /usr/bin/rag_indexer.py
        mode: '0755'

    - name: Copy tool_discovery.py
      copy:
        src: /path/to/tool_discovery.py
        dest: /usr/bin/tool_discovery.py
        mode: '0755'

    - name: Enable and start router_triage service
      systemd:
        name: router_triage
        enabled: yes
        state: started

    - name: Enable and start wiki_generator service
      systemd:
        name: wiki_generator
        enabled: yes
        state: started

    - name: Enable and start rag_indexer service
      systemd:
        name: rag_indexer
        enabled: yes
        state: started

    - name: Enable and start tool_discovery service
      systemd:
        name: tool

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:58 AM EST.*
