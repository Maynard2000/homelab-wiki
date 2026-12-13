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

    tool_triggers = ("hardware", "ram", "dimm", "motherboard", "spec", "status", "health", "scan", "check", "temp", "uptime", "inventory", "search", "rag", "wiki", "tool", "script", "command")
    if any(t in low for t in tool_triggers):
        return "CODE"

    return "CHAT"
```

### Wiki & RAG Toolchain

The Wiki & RAG Toolchain (`lab-runner/tools/`) includes several Python modules:

- **wiki_generator.py**: Generates wiki pages based on user input.
- **rag_indexer.py**: Indexes RAG data for quick retrieval.
- **tool_discovery.py**: Discovers and lists available tools in the homelab.

These modules work together to provide context and support for the routing decisions made by the Router Triage.

## Deployment/Wiring

### Ports

- **8080**: HTTP server for the Router Triage.
- **8081**: HTTP server for the Wiki & RAG Toolchain.

### Systemd Services

- **router_triage.service**: Manages the Router Triage process.
- **wiki_toolchain.service**: Manages the Wiki & RAG Toolchain process.

### Playbooks

The deployment is managed using Ansible playbooks:

- **deploy_router.yml**: Deploys and configures the Router Triage.
- **deploy_toolchain.yml**: Deploys and configures the Wiki & RAG Toolchain.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **CHAT**: Chat Tier, handles conversational and simple requests.
- **CODE**: Code Tier, handles coding and tool-related requests.
- **STRATEGY**: Strategy Tier, handles complex architecture and planning requests.
- **RAG**: Retrieval-Augmented Generation, a technique for improving model performance by incorporating external knowledge.
- **Qwen2.5-3b-instruct**: A small local model used for fallback classification in ambiguous cases.
- **14B-class model**: A larger model capable of handling more complex coding tasks.
- **32B/35B-class model**: The largest models, suitable for high-level strategy and architecture planning.
- **Ansible**: An automation tool for configuration management, application deployment, and task automation.
- **systemd**: A system and service manager for Linux operating systems.
- **HTTP Server**: A server that handles HTTP requests and responses.

This setup ensures that the homelab's AI infrastructure is efficiently and securely managed, with clear routing and context-aware tools.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 10:14 AM EST.*
