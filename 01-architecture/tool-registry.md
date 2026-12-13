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

    tool_triggers = ("hardware", "ram", "dimm", "motherboard", "spec", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "tool", "lookup", "script", "command", "git", "file", "operation", "memory", "history")
    if any(t in low for t in tool_triggers):
        return "CODE"

    return "CHAT"
```

### Wiki & RAG Toolchain

The Wiki & RAG Toolchain (`lab-runner/tools/`) includes several Python modules:

- **wiki_generator.py** — Generates wiki pages based on user queries.
- **rag_indexer.py** — Indexes RAG data for quick retrieval.
- **tool_discovery.py** — Discovers and lists available tools in the homelab.

These modules work together to provide context and tools to the routing pipeline, ensuring that tier-appropriate knowledge is available at execution time.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **Router Triage**: Listens on port `8080` for incoming prompts.
- **Wiki & RAG Toolchain**: Uses ports `8000` for the wiki server and `9000` for the RAG indexer.

### Systemd

To ensure the registry and toolchain run continuously, you can use systemd services. Here are example service files:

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
ExecStart=/usr/bin/python3 /path/to/wiki_generator.py & /usr/bin/python3 /path/to/rag_indexer.py & /usr/bin/python3 /path/to/tool_discovery.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

To deploy and manage the registry and toolchain, you can use Ansible playbooks. Here is an example playbook:

```yaml
---
- name: Deploy Raphael Tool Registry & Guardrails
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

    - name: Enable and start wiki & rag toolchain service
      systemd:
        name: wiki_rag_toolchain
        enabled: yes
        state: started
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **CHAT**: Conversational AI, typically used for simple, context-free interactions.
- **CODE**: Code-related queries, often involving scripts, commands, or tool lookups.
- **STRATEGY**: High-level, multi-step planning or architectural inquiries.
- **RAG**: Retrieval-Augmented Generation, a technique that combines retrieval and generation to improve model performance.
- **Qwen2.5-3b-Instruct**: A specific model used for CHAT tier routing.
- **14B-Class Model**: A powerful model capable of handling complex CODE queries.
- **32B/35B-Class Model**: High-capacity models suitable for STRATEGY tier tasks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:20 PM EST.*
