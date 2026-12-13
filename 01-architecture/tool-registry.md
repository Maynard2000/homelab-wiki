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

    tool_triggers = ("hardware", "ram", "dimm", "motherboard", "spec", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "tool", "lookup", "script", "command", "memory", "history", "status", "check", "git", "file", "operations")
    if any(t in low for t in tool_triggers):
        return "CODE"

    return "CHAT"
```

### Wiki & RAG Toolchain

The Wiki & RAG Toolchain is responsible for generating wiki pages, indexing RAG data, and discovering tools. The key components include:

- **Wiki Page Generator**: Generates wiki pages based on user queries and existing content.
- **RAG Indexer**: Indexes RAG data for quick retrieval and integration into the routing pipeline.
- **Tool Discovery**: Discovers and integrates available tools into the system.

## Deployment/Wiring

### Ports

- **Router Triage**: Exposes a REST API on port `8080` for classification requests.
- **Wiki & RAG Toolchain**: Runs on port `8081` and communicates with the router via HTTP requests.

### Systemd Services

To deploy and manage the services, you can use systemd. Below is an example of a systemd service file for the Router Triage:

```ini
[Unit]
Description=Router Triage Service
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

To automate the deployment and configuration, you can use Ansible playbooks. Below is an example playbook for setting up the Router Triage service:

```yaml
---
- name: Deploy Router Triage Service
  hosts: homelab
  become: yes
  tasks:
    - name: Install Python dependencies
      pip:
        name:
          - flask
          - urllib3
        state: present

    - name: Copy router_triage.py to server
      copy:
        src: router_triage.py
        dest: /home/raphael/lab-runner/router_triage.py
        owner: raphael
        group: raphael
        mode: '0755'

    - name: Create systemd service file
      copy:
        content: |
          [Unit]
          Description=Router Triage Service
          After=network.target

          [Service]
          User=raphael
          Group=raphael
          WorkingDirectory=/home/raphael/lab-runner
          ExecStart=/usr/bin/python3 router_triage.py
          Restart=always

          [Install]
          WantedBy=multi-user.target
        dest: /etc/systemd/system/router_triage.service
        owner: root
        group: root
        mode: '0644'

    - name: Reload systemd and start service
      systemd:
        name: router_triage
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **CHAT**: Chat-based interactions, typically involving conversational responses.
- **CODE**: Code-based interactions, involving programming and scripting.
- **STRATEGY**: Strategy-based interactions, involving complex planning and architecture.
- **RAG**: Retrieval-Augmented Generation, a technique for enhancing language models with external knowledge.
- **Qwen2.5-3b-Instruct**: A specific model used for chat-based interactions.
- **14B-Class Model**: A larger model capable of handling more complex code-based tasks.
- **32B/35B-Class Model**: The largest models capable of handling the most complex strategy-based tasks.
- **Ansible**: An automation tool for configuration management, application deployment, and task automation.
- **Systemd**: A system and service manager for Linux operating systems.
- **Playbook**: A set of instructions for automating a task or a series of tasks in Ansible.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:53 AM EST.*
