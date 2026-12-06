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
| `ddgs` | DuckDuckGo search integration for web queries |

### 3. Shell Aliases

The playbook injects two aliases into `~maynard/.bashrc` via an Ansible-managed `blockinfile`:

| Alias | Command | Purpose |
|-------|---------|---------|
| `lab` | `~/lab-runner/.venv/bin/python ~/lab-runner/runner.py` | Invoke the Raphael CLI runner |
| `lab-tool` | `~/lab-runner/.venv/bin/python ~/lab-runner/make_tool.py` | Scaffold a new tool script |

### 4. Systemd User Service — `raphael.service`

A **user-level** systemd unit is deployed to `~maynard/.config/systemd/user/raphael.service`. Systemd linger is enabled for `maynard` so the service persists across reboots without an active login session.

**Unit configuration:**

| Setting | Value |
|---------|-------|
| **Description** | Raphael Homelab Web Runner |
| **WorkingDirectory** | `/home/maynard/lab-runner` |
| **ExecStart** | `.venv/bin/uvicorn web:app --host 127.0.0.1 --port 8090` |
| **Environment** | `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` |
| **Restart** | `always` (3-second delay) |
| **WantedBy** | `default.target` |

The service binds to **localhost only** (`127.0.0.1:8090`), meaning it is not directly reachable from the network — a reverse proxy or SSH tunnel is expected in front of it.

### 5. Retired Services (Explicitly Disabled)

The playbook also ensures five legacy user services are **stopped and disabled** to prevent conflicts:

- `hermes-dashboard.service`
- `hermes-gateway.service`
- `skillclaw-dashboard.service`
- `skillclaw-evolve.service`
- `skillclaw-proxy.service`

These are remnants of earlier homelab architectures (Hermes and SkillClaw) that have been superseded by the Raphael runner.

---

## How It Is Deployed & Wired Together

### Deployment Flow

The entire node is provisioned by running the Ansible playbook `ai-master.yml` against the `ai-master` host group. The playbook executes with `become: true` (root) but switches to `become_user: maynard` for user-scoped tasks. The sequence is:

1. **`apt` install** — control-plane packages (cached for 1 hour via `cache_valid_time: 3600`).
2. **Directory creation** — `lab-runner/`, `lab-runner/tools/`, and `~maynard/.config/systemd/user/` are created with mode `0775`, owned by `maynard`.
3. **Python venv + pip install** — a virtualenv is created at `/home/maynard/lab-runner/.venv` and all five Python packages are installed into it.
4. **Bashrc aliases** — a `blockinfile` block (marker: `ANSIBLE MANAGED RAPHAEL ALIASES`) is inserted into `.bashrc`.
5. **Systemd linger** — `loginctl enable-linger maynard` is run (idempotent via `creates` check on `/var/lib/systemd/linger/maynard`).
6. **Service unit deploy** — `raphael.service` is written to the user systemd directory. A handler (`notify`) triggers a daemon-reload and service restart if the unit file changes.
7. **Service enable + start** — `raphael.service` is enabled and started in user scope, with `XDG_RUNTIME_DIR=/run/user/1000` set so systemd can locate the user manager.
8. **Retired service cleanup** — five legacy services are explicitly disabled and stopped.

### Data Flow

```
User (SSH / browser)
  │
  ▼
raphael.service (uvicorn, 127.0.0.1:8090)
  │
  ├── web.py (FastAPI app)
  │     ├── openai client → LLM API calls
  │     ├── ddgs → web search queries
  │     └── tools/ → tool scripts invoked by the agent
  │
  └── THREADS_STORE_PATH → /mnt/raphael-state/chat_threads.json
        (persistent chat thread storage on mounted volume)
```

The runner reads and writes conversation threads to `/mnt/raphael-state/chat_threads.json`, which lives on a separate mount — likely a shared or persistent volume decoupled from the OS disk.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|------|------|---------------------------|
| **z170n** | GPU inference node (GTX 1080 Ti, `llama-server`) | ai-master routes inference requests here; z170n runs its own systemd service (`llama-server.service`) deployed by `z170n.yml` |
| **orin-nano** | RAG / mapper node | Runs `raphael-mapper` on port `8003` (deployed by `deploy_mapper.yml`); ai-master's Raphael agent may query it for wiki/RAG operations |

### Key Ports

| Port | Service | Bind | Notes |
|------|---------|------|-------|
| **8090** | Raphael web runner | `127.0.0.1` | Localhost only; requires proxy/tunnel for external access |
| **8003** | Raphael mapper (orin-nano) | — | Separate node, not on ai-master |

### Design Principles

The playbook follows the homelab's **flux-resilient** rules: hardware specs are never hardcoded in playbooks. Instead, live hardware data lives in `~/homelab-iac/hardware/ai-master.yaml` (generated by `hardware_inventory` and `discover_nodes`), and playbooks use `ansible_facts` and capability checks so they survive hardware swaps without edits. The `ai-master` node's role is purely orchestration — it runs no GPU workloads and delegates all inference to capable nodes in the cluster.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:48 UTC.*
