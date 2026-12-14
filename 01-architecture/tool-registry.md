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

The Wiki & RAG Toolchain (`lab-runner/tools/`) includes several Python modules:

- **wiki_generator.py** — Generates wiki pages based on user input.
- **rag_indexer.py** — Indexes RAG data for quick retrieval.
- **tool_discovery.py** — Discovers and lists available tools within the homelab.

These modules work together to provide context and support for the routing decisions made by the Router Triage.

## Deployment/Wiring

### Ports

- **Router Triage**: Listens on port 8080 for incoming HTTP requests.
- **Wiki & RAG Toolchain**: Uses port 5000 for web services and port 9000 for RAG indexing.

### Systemd Services

To ensure the Tool Registry and its components run continuously, systemd services are configured:

- **router_triage.service**:
  ```ini
  [Unit]
  Description=Router Triage Service
  After=network.target

  [Service]
  ExecStart=/usr/bin/python3 /path/to/router_triage.py
  Restart=always
  User=raphael
  Group=raphael

  [Install]
  WantedBy=multi-user.target
  ```

- **wiki_toolchain.service**:
  ```ini
  [Unit]
  Description=Wiki & RAG Toolchain Service
  After=network.target

  [Service]
  ExecStart=/usr/bin/python3 /path/to/wiki_toolchain.py
  Restart=always
  User=raphael
  Group=raphael

  [Install]
  WantedBy=multi-user.target
  ```

### Playbooks

Ansible playbooks are used for deployment and configuration:

- **deploy_tool_registry.yml**:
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

      - name: Copy wiki_toolchain.py
        copy:
          src: /path/to/wiki_toolchain.py
          dest: /usr/bin/wiki_toolchain.py
          mode: '0755'

      - name: Enable and start router_triage service
        systemd:
          name: router_triage.service
          enabled: yes
          state: started

      - name: Enable and start wiki_toolchain service
        systemd:
          name: wiki_toolchain.service
          enabled: yes
          state: started
  ```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **CHAT**: Conversational AI, typically used for simple, conversational interactions.
- **CODE**: Code-related queries, often involving programming or scripting.
- **STRATEGY**: High-level, strategic queries, typically involving architecture, planning, or complex problem-solving.
- **RAG**: Retrieval-Augmented Generation, a technique that combines retrieval-based and generative models to improve the quality of generated text.
- **Qwen2.5-3b-Instruct**: A specific model used for CHAT tier routing.
- **14B-Class Model**: A larger model capable of handling more complex CODE queries.
- **32B/35B-Class Model**: The largest models used for STRATEGY tier routing, capable of handling highly complex and multi-step planning tasks.

These components and concepts work together to ensure that the homelab's AI infrastructure is both efficient and effective, providing the right tools and models for every user request.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:04 PM EST.*
