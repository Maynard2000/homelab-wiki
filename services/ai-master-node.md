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
| `fastapi` | Async web framework for the runner API |
| `uvicorn` | ASGI server to serve the FastAPI app |
| `python-dotenv` | Load environment variables from `.env` files |
| `ddgs` | DuckDuckGo search integration for web queries |

### 3. Shell Aliases

Two convenience aliases are injected into `~maynard/.bashrc` via an Ansible-managed block:

| Alias | Command |
|-------|---------|
| `lab` | `~/lab-runner/.venv/bin/python ~/lab-runner/runner.py` |
| `lab-tool` | `~/lab-runner/.venv/bin/python ~/lab-runner/make_tool.py` |

### 4. Retired Services (Explicitly Disabled)

The playbook actively stops and disables five legacy user-level systemd services to prevent conflicts:

- `hermes-dashboard.service`
- `hermes-gateway.service`
- `skillclaw-dashboard.service`
- `skillclaw-evolve.service`
- `skillclaw-proxy.service`

---

## How It Is Deployed & Wired Together

### Ansible Playbook Flow

The playbook `ai-master.yml` targets `hosts: ai-master` with `become: true` (root escalation). It runs as user `maynard` for all user-scoped tasks. The sequence:

1. **Install system packages** — `apt` with cache refresh (3600s TTL).
2. **Create directories** — `runner_dir`, `tools/`, and `~/.config/systemd/user/` with mode `0775`.
3. **Create virtualenv & install pip deps** — `python3 -m venv` then `pip install` into `.venv`.
4. **Inject shell aliases** — `blockinfile` into `.bashrc`.
5. **Enable systemd linger** — `loginctl enable-linger maynard` so user services survive reboots without an active login session.
6. **Deploy `raphael.service`** — user-level systemd unit written to `~/.config/systemd/user/raphael.service`.
7. **Enable & start `raphael.service`** — with `daemon_reload: true`.
8. **Disable retired services** — loop over five legacy units, setting `enabled: false` and `state: stopped`.

### Raphael Service Unit

The systemd unit that keeps the web runner alive:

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

| Setting | Value | Meaning |
|---------|-------|---------|
| **Port** | `8090` | Raphael web API listens on localhost only |
| **Bind address** | `127.0.0.1` | Not exposed externally — requires a reverse proxy or SSH tunnel |
| **Restart policy** | `always` / 3s delay | Self-healing; crashes auto-recover |
| **State path** | `/mnt/raphael-state/chat_threads.json` | Chat thread persistence on a mounted volume |
| **Scope** | User-level (`scope: user`) | Runs as `maynard`, not root |

### Data Flow

```
User/Client
    │
    ▼ (localhost:8090)
raphael.service (uvicorn → web.py FastAPI app)
    │
    ├──► OpenAI API (via `openai` package) — LLM inference
    ├──► DuckDuckGo (via `ddgs`) — web search tool
    ├──► /mnt/raphael-state/chat_threads.json — thread persistence
    └──► /home/maynard/lab-runner/tools/ — custom tool scripts
```

The node itself does **no local inference**. It delegates LLM calls to external APIs (OpenAI) or to other cluster nodes like `z170n` (which runs `llama-server` on port 8080 with a GTX 1080 Ti). The `ai-master` is purely an orchestration and agent-hosting layer.

### Cluster Relationships

| Node | Role | Relationship to ai-master |
|------|------|---------------------------|
| `ai-master` | Control plane, Raphael runner | — |
| `z170n` | GPU inference (`llama-server`, GTX 1080 Ti) | Raphael can route inference here |
| `orin-nano` | Raphael AST Repo & Web Contract Mapper (port 8003) | Separate service, deployed via `deploy_mapper.yml` |

### Design Principles

Per the project's `SKILLS.md` rules:

- **Hardware-agnostic playbooks** — use `ansible_facts` and capability checks rather than hardcoded paths or interface names.
- **No mutable hardware state in playbooks** — RAM, GPU model, and block device paths live in `~/homelab-iac/hardware/<node>.yaml` (generated by `hardware_inventory` and `discover_nodes`), not in `profile_infra.yaml` or systemd units.
- **Token-efficient investigation** — search before reading; respect context budgets.

This keeps `ai-master` resilient to hardware swaps and simplifies node migrations — the playbook adapts automatically.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:12 PM EST.*
