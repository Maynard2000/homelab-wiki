# AI Master Node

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
| `uvicorn` | ASGI server to run FastAPI |
| `python-dotenv` | Environment variable loading from `.env` files |
| `ddgs` | DuckDuckGo search integration |

### 3. Shell Aliases

Added to `~maynard/.bashrc` under an Ansible-managed block:

| Alias | Command | Purpose |
|-------|---------|---------|
| `lab` | `~/lab-runner/.venv/bin/python ~/lab-runner/runner.py` | Invoke the Raphael runner CLI |
| `lab-tool` | `~/lab-runner/.venv/bin/python ~/lab-runner/make_tool.py` | Scaffold new tools for the runner |

### 4. Retired Services (Explicitly Disabled)

The playbook actively disables and stops legacy services that are no longer needed:

- `hermes-dashboard.service`
- `hermes-gateway.service`
- `skillclaw-dashboard.service`
- `skillclaw-evolve.service`
- `skillclaw-proxy.service`

This ensures clean state — no zombie services competing for resources or ports.

---

## How It's Deployed & Wired Together

### Deployment Flow

The playbook runs with `become: true` (root privileges) but switches to `become_user: maynard` for user-scoped tasks. The sequence is:

1. **Install system packages** via `apt`
2. **Create directories** (`lab-runner/`, `tools/`, `~/.config/systemd/user/`) owned by `maynard`
3. **Create Python venv** and install pip dependencies
4. **Inject shell aliases** into `.bashrc`
5. **Enable systemd linger** for `maynard` (`loginctl enable-linger maynard`) — this ensures user services start at boot without requiring an interactive login
6. **Deploy the Raphael systemd unit** to `~maynard/.config/systemd/user/raphael.service`
7. **Enable and start** `raphael.service`
8. **Disable retired services**

### Raphael Service Unit

The service runs as a **user-level systemd unit** (not system-level), which is a deliberate design choice — it runs under `maynard`'s UID with linger enabled:

```ini
[Unit]
Description=Raphael Homelab Web Runner
After=network.target

[Service]
WorkingDirectory=/home/maynard/lab-runner
Environment="THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json"
ExecStart=/home/maynard/lab-runner/.venv/bin/uvicorn web:app --host 127.0.0.1 --port 8090
Restart=always
RestartSec=3

[Install]
WantedBy=default.target
```

**Key details:**

| Setting | Value | Why |
|---------|-------|-----|
| **Bind address** | `127.0.0.1` | Localhost only — not directly exposed to the network |
| **Port** | `8090` | Raphael's web API port |
| **Restart policy** | `always` / 3s delay | Self-healing — crashes auto-recover |
| **State persistence** | `/mnt/raphael-state/chat_threads.json` | Chat thread history stored on a mounted path, surviving service restarts |
| **Scope** | User (`scope: user`) | Runs as `maynard`, not root — principle of least privilege |

### Data Flow

```
User/Reverse Proxy
       │
       ▼ (localhost:8090)
┌──────────────────────┐
│  Raphael (uvicorn)   │  ← FastAPI app (web.py)
│  ai-master:8090      │
├──────────────────────┤
│  OpenAI API calls ───┼──▶ External LLM (or local llama-server on z170n)
│  Thread store ───────┼──▶ /mnt/raphael-state/chat_threads.json
│  Tools ──────────────┼──▶ /home/maynard/lab-runner/tools/
└──────────────────────┘
```

The Raphael runner binds to localhost only, meaning external access is expected to come through a reverse proxy or tunnel on the network. It communicates outward to LLM APIs (OpenAI or potentially the local `llama-server` on `z170n` at its own port) and persists conversation state to a dedicated mount path.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|------|------|--------------------------|
| **z170n** | GPU inference node (GTX 1080 Ti, `llama-server`) | Raphael may route inference requests here |
| **orin-nano** | Raphael AST Repo & Web Contract Mapper (port 8003) | Separate service; ai-master is the control plane that can orchestrate deployments to it |

The `ai-master` node is the **Ansible control node** — it's where playbooks live and where orchestration originates. It doesn't serve inference itself (no GPU), but it coordinates the cluster and hosts the Raphael agent that provides the conversational AI interface for the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:50 UTC.*
