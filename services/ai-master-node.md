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
| `uvicorn` | ASGI server that runs the FastAPI app |
| `python-dotenv` | Loads environment variables from `.env` files |
| `ddgs` | DuckDuckGo search integration for web lookups |

### 3. Shell Aliases

Two convenience aliases are injected into `~maynard/.bashrc` via an Ansible-managed block:

| Alias | Command |
|-------|---------|
| `lab` | `~/lab-runner/.venv/bin/python ~/lab-runner/runner.py` |
| `lab-tool` | `~/lab-runner/.venv/bin/python ~/lab-runner/make_tool.py` |

### 4. Systemd User Service

A **user-scoped** systemd unit (`raphael.service`) is deployed to `~maynard/.config/systemd/user/raphael.service`. Systemd linger is enabled for `maynard` so the service persists across reboots without requiring an interactive login.

### 5. Retired Services Cleaned Up

The playbook explicitly disables and stops five legacy user services that are no longer needed:

- `hermes-dashboard.service`
- `hermes-gateway.service`
- `skillclaw-dashboard.service`
- `skillclaw-evolve.service`
- `skillclaw-proxy.service`

---

## How It Is Deployed & Wired Together

### Deployment Flow

The entire node is provisioned by running the playbook `ai-master.yml` against the `ai-master` host group with `become: true` (root privileges). The playbook executes these tasks in order:

1. **Install system packages** — `apt` installs `ansible`, `git`, `jq`, and `python3-venv`.
2. **Create directories** — Ensures `/home/maynard/lab-runner/`, its `tools/` subdirectory, and `~maynard/.config/systemd/user/` exist with mode `0775`.
3. **Create virtualenv & install Python deps** — Runs `pip` into `/home/maynard/lab-runner/.venv/` as user `maynard`.
4. **Inject shell aliases** — Uses `blockinfile` to add `lab` and `lab-tool` aliases to `.bashrc`.
5. **Enable systemd linger** — Runs `loginctl enable-linger maynard` so user services survive reboots.
6. **Deploy `raphael.service`** — Copies the systemd unit file into the user's systemd directory.
7. **Enable & start the service** — Uses `systemd` module with `scope: user` and `XDG_RUNTIME_DIR=/run/user/1000`.
8. **Disable retired services** — Stops and disables the five legacy Hermes/SkillClaw units.

### Raphael Service — Under the Hood

The `raphael.service` unit is the heart of this node:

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

| Aspect | Detail |
|--------|--------|
| **Port** | `8090` (bound to `127.0.0.1` — localhost only) |
| **Server** | `uvicorn` serving the FastAPI app in `web.py` |
| **State persistence** | Chat threads stored at `/mnt/raphael-state/chat_threads.json` |
| **Restart policy** | `Restart=always` with 3-second backoff |
| **Scope** | User-level systemd (runs as `maynard`, not root) |

The service binds to **localhost only**, meaning external access requires a reverse proxy or SSH tunnel — it is not directly exposed on the network.

### Data Flow Summary

```
User request → 127.0.0.1:8090 (uvicorn)
                    ↓
              web.py (FastAPI)
                    ↓
         ┌──────────┴──────────┐
         ↓                     ↓
   OpenAI API            tools/ scripts
   (LLM inference)       (local actions)
         ↓                     ↓
   Response ←──────────────────┘
         ↓
   chat_threads.json (state)
```

The Raphael runner receives HTTP requests, orchestrates LLM calls via the OpenAI client, executes local tool scripts from the `tools/` directory, and persists conversation state to a JSON file on disk.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|------|------|--------------------------|
| `z170n` | GPU inference (GTX 1080 Ti, `llama-server`) | ai-master routes inference requests here |
| `orin-nano` | Raphael AST Repo & Web Contract Mapper (port 8003) | Separate service deployed via `deploy_mapper.yml` |

The `ai-master` node is the **orchestrator** — it doesn't run GPU workloads itself. It coordinates Ansible playbooks across the cluster, hosts the Raphael web interface, and delegates heavy AI inference to GPU-equipped nodes like `z170n`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:59 UTC.*
