# AI Master Node — Deep Dive

## Overview

The **AI Master Node** (`ai-master`) is the control plane and Raphael runner host in the homelab cluster. It serves as the orchestration brain — running Ansible, hosting the Raphael web runner (a FastAPI-based AI agent interface), and managing user-level systemd services. It is a compact Lenovo ThinkCentre with an Intel i5-8500T, 16 GB RAM, and integrated UHD Graphics 630 (no discrete GPU), making it a CPU-only orchestration node rather than an inference node.

---

## Hardware Profile

| Component | Detail |
|-----------|--------|
| **Hostname** | `ai-master` |
| **IP Address** | `192.168.1.102` |
| **Chassis** | Lenovo ThinkCentre (model 10T8S2BC00, board 312D) |
| **CPU** | Intel Core i5-8500T @ 2.10 GHz (6 cores, 6 threads, max 3.5 GHz) |
| **RAM** | 16 GB DDR4-2666 (SK Hynix, single DIMM in ChannelA-DIMM0; slot B empty) |
| **Storage** | 238.5 GB Lenovo NVMe SSD (Lenovo NVMe 2280S 256GB) |
| **GPU** | Intel UHD Graphics 630 (integrated) — no discrete GPU |
| **Network** | Intel I219-V Gigabit Ethernet (`eno1`, 1000 Mb/s, MAC `e8:6a:64:e8:3f:5b`) |
| **BIOS** | LENOVO M1UKT28A (2019-02-18) |

> **Note:** The second DIMM slot is empty, leaving a clear upgrade path to 32 GB. There is no discrete GPU, so all AI inference workloads are routed to other nodes (e.g., `z170n` with a GTX 1080 Ti running `llama-server`).

---

## What Is Installed & Configured

The node is provisioned via the Ansible playbook `homelab-iac/playbooks/ai-master.yml`. Here's what it sets up:

### 1. Control-Plane Packages

Installed via `apt`:

| Package | Purpose |
|---------|---------|
| `ansible` | Infrastructure-as-code orchestration engine |
| `git` | Version control for repo operations |
| `jq` | JSON processing for tool pipelines |
| `python3-venv` | Python virtual environment support |

### 2. Raphael Runner (Web AI Agent)

The core workload on this node. Installed under `/home/maynard/lab-runner/` with its own Python virtual environment.

**Directory structure:**

```
/home/maynard/lab-runner/
├── .venv/          # Python virtualenv
├── tools/          # Tool scripts directory
├── runner.py       # CLI entry point (aliased as `lab`)
├── make_tool.py    # Tool scaffolding script (aliased as `lab-tool`)
└── web.py          # FastAPI app (served by uvicorn)
```

**Python dependencies** (installed into `.venv`):

| Package | Role |
|---------|------|
| `openai` | OpenAI API client for LLM calls |
| `fastapi` | Async web framework for the HTTP API |
| `uvicorn` | ASGI server that runs the FastAPI app |
| `python-dotenv` | Loads environment variables from `.env` files |
| `ddgs` | DuckDuckGo search integration for web lookups |

### 3. Shell Aliases

Two convenience aliases are injected into `~maynard/.bashrc` via an Ansible-managed block:

| Alias | Command |
|-------|---------|
| `lab` | `~/lab-runner/.venv/bin/python ~/lab-runner/runner.py` |
| `lab-tool` | `~/lab-runner/.venv/bin/python ~/lab-runner/make_tool.py` |

### 4. Systemd User Service — `raphael.service`

Deployed to `~maynard/.config/systemd/user/raphael.service` and enabled with `loginctl enable-linger maynard` so it persists across reboots without an active login session.

### 5. Retired Services (Explicitly Disabled)

The playbook actively stops and disables five legacy user services to prevent conflicts:

- `hermes-dashboard.service`
- `hermes-gateway.service`
- `skillclaw-dashboard.service`
- `skillclaw-evolve.service`
- `skillclaw-proxy.service`

---

## What Each Service Does in Plain English

### Raphael Runner (`raphael.service`)

This is the **web-based AI agent interface** for the homelab. It runs a FastAPI application (`web.py`) served by `uvicorn` on **port 8090**, bound to `127.0.0.1` (localhost only — not exposed to the network directly). The service:

- Accepts HTTP requests from the user or other tools.
- Uses the `openai` Python client to call an LLM (likely routed to `z170n`'s `llama-server` or an external API).
- Stores conversation/chat thread state at `/mnt/raphael-state/chat_threads.json` (set via the `THREADS_STORE_PATH` environment variable).
- Has access to tool scripts in `/home/maynard/lab-runner/tools/` for homelab operations (hardware inventory, wiki management, repo searching, etc.).
- Auto-restarts on failure (`Restart=always`, `RestartSec=3`).

### `runner.py` (CLI)

A command-line entry point for interacting with Raphael outside the web UI. Invoked via the `lab` alias. Useful for scripting or terminal-based interactions.

### `make_tool.py` (Tool Scaffolder)

A utility script (invoked via `lab-tool`) that generates boilerplate for new tool scripts in the `tools/` directory, standardizing how Raphael's capabilities are extended.

---

## How It Is Deployed & Wired Together

### Deployment Flow

```
┌─────────────────────────────────────────────────────────┐
│  Ansible Control (ai-master itself or another node)     │
│  Playbook: homelab-iac/playbooks/ai-master.yml          │
└──────────────────────┬──────────────────────────────────┘
                       │ SSH → ai-master (become: true)
                       ▼
┌─────────────────────────────────────────────────────────┐
│  1. apt install: ansible, git, jq, python3-venv        │
│  2. mkdir: /home/maynard/lab-runner/{,tools}           │
│          /home/maynard/.config/systemd/user            │
│  3. pip install into .venv: openai, fastapi, uvicorn,  │
│     python-dotenv, ddgs                                │
│  4. blockinfile → .bashrc aliases (lab, lab-tool)      │
│  5. loginctl enable-linger maynard                     │
│  6. copy → raphael.service unit file                   │
│  7. systemd enable+start raphael.service (user scope)  │
│  8. disable legacy services (hermes, skillclaw)        │
└─────────────────────────────────────────────────────────┘
```

### Port & Network Map

| Service | Port | Bind Address | Scope |
|---------|------|--------------|-------|
| Raphael Web Runner | **8090** | `127.0.0.1` | User systemd, localhost only |

The service binds to loopback only, meaning external access requires a reverse proxy or SSH tunnel. This is a deliberate security choice — the AI agent has tool execution capabilities and should not be directly exposed.

### Data Flow

```
User/Client ──HTTP──▶ uvicorn:8090 (web.py)
                          │
                          ├──▶ openai client ──▶ LLM (remote or local llama-server on z170n)
                          │
                          ├──▶ tools/ scripts (homelab operations)
                          │
                          └──▶ /mnt/raphael-state/chat_threads.json (conversation persistence)
```

### Systemd Persistence Mechanism

The playbook enables **linger** for user `maynard` (`loginctl enable-linger maynard`), which creates `/var/lib/systemd/linger/maynard`. This ensures `raphael.service` starts at boot via `default.target` without requiring an interactive login — critical for a headless server node.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|------|------|---------------------------|
| `z170n` | GPU inference (`llama-server` on GTX 1080 Ti) | Raphael likely calls this node's OpenAI-compatible API for LLM completions |
| `orin-nano` | RAG/vector store, wiki mapper (`raphael-mapper` on port 8003) | Raphael's tools query orin-nano's Qdrant instance for knowledge retrieval |

### Key Design Decisions

1. **No GPU on this node** — all heavy inference is offloaded; ai-master stays lightweight and focused on orchestration.
2. **User-level systemd** — services run as `maynard` rather than root, following least-privilege principles.
3. **Localhost binding** — the web runner is not directly network-accessible, requiring intentional tunneling.
4. **Hardware-agnostic playbooks** — per the project's Flux-Resilient rule, playbooks use `ansible_facts` and capability checks rather than hardcoded hardware paths, so the node survives drive swaps or NIC changes without playbook edits.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:42 AM EST.*
