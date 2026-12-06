# Raphael Tool Registry

A plain-English catalog of every callable tool in `tools/*.py`, grouped by what it is actually for, with its arguments and the inference tier that normally handles the request that would invoke it.

---

## 1. Triage First: How a Request Picks a Tier

Before any tool runs, `router_triage.py` decides which model tier answers. The decision is a pure function, `classify_tier(prompt)`, evaluated in this order:

```
User prompt
    │
    ▼
┌──────────────────────────────────┐
│ router_triage.classify_tier()    │
└──────────────────────────────────┘
    │
    ├─ "@router" / "@3b" ────────────────────────────► CHAT
    ├─ "@14b" / "@tactician" ────────────────────────► CODE
    ├─ "@32b" / "@35b" / "@strategist" / "@think"
    │  OR len(prompt) >= 601 chars ─────────────────► STRATEGY
    │
    ├─ strategy keywords present ────────────────────► STRATEGY
    │   (architect, refactor, surgery, multi-file,
    │    diagnose, root cause, strategy, design,
    │    ansible, playbook, systemd)
    │
    ├─ tool keywords present ────────────────────────► CODE
    │   (status, health, scan, check, temp, uptime,
    │    inventory, search, rag, wiki, log, restart,
    │    deploy, git, discover, service, node, gpu,
    │    display, result, detail, show, output, list)
    │
    └─ no keyword matched
            │
            ▼
       POST {ROUTER_URL}/chat/completions
       model:       qwen2.5-3b-instruct
       max_tokens:  6
       temperature: 0.0
       prompt:      first 500 chars
       timeout:     2.5 s
            │
            ├─ reply contains CHAT / CODE / STRATEGY ─► that tier
            └─ timeout, error, or no keyword in reply
                   └─ strategy keywords? ─► STRATEGY
                      otherwise ─────────► CODE
```

### Tier aliases and their meaning

| Tier | Aliases that force it | Router definition |
|---|---|---|
| `CHAT` | `@router`, `@3b` | Greetings, thanks, acknowledgments, simple conversational replies, no tools or multi-step planning. |
| `CODE` | `@14b`, `@tactician` | Single-file scripts, shell commands, syntax fixes, git/file operations. |
| `STRATEGY` | `@32b`, `@35b`, `@strategist`, `@think` | Architecture, multi-file surgery, Ansible playbooks, root-cause diagnosis, system planning. |

> **Note on the tables below:** the "Typical tier" column is derived from the router's own trigger vocabulary — a tool whose name or job matches a `tool_triggers` word lands in `CODE`, while tools whose job matches a `strat_triggers` word land in `STRATEGY`. The router does not hardcode tool names; it matches prompt words.

---

## 2. Infrastructure & Cluster Observation

Read-only eyes on the cluster. Everything here reads from `inventory.json` or probes nodes over SSH.

| Tool file | Function | What it does | Arguments | Typical tier |
|---|---|---|---|---|
| `read_inventory.py` | `read_inventory` | Lists all known cluster machines with their IPs, OS, hardware, RAM, and GPUs from `inventory.json`. | *(none)* | `CODE` — "inventory", "list", "node" |
| `discover_nodes.py` | `discover_nodes` | Scans the local LAN for SSH-accessible cluster nodes; detects OS, init system, hardware, RAM, GPU

---
*Auto-curated by Raphael (`agx-orin`) from Git on 2026-12-06 07:32 UTC.*
