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

The playbook injects two aliases into `~maynard/.bashrc` via `blockinfile`:

| Alias | Command | Purpose |
|-------|---------|---------|
| `lab` | `~/lab-runner/.venv/bin/python ~/lab-runner/runner.py` | Invoke the Raphael CLI runner |
| `lab-tool` | `~/lab-runner/.venv/bin/python ~/lab-runner/make_tool.py` | Scaffold a new tool script |

### 4. Systemd User Service

A **user-level** systemd unit (`raphael.service`) is deployed to `~maynard/.config/systemd/user/raphael.service`. Systemd linger is enabled for user `maynard` so the service persists across reboots without an active login session.

### 5. Retired Services Cleanup

The playbook explicitly disables and stops five legacy services that are no longer needed:

- `hermes-dashboard.service`
- `hermes-gateway.service`
- `skillclaw-dashboard.service`
- `skillclaw-evolve.service`
- `skillclaw-proxy.service`

---

## What Each Service Does in Plain English

### Raphael Web Runner (`raphael.service`)

This is the main event. The Raphael runner is a **FastAPI web application** (`web.py`) that exposes an AI agent interface over HTTP. It uses the `openai` Python client to call LLM APIs, processes user requests, and can invoke tool scripts from the `tools/` directory. Think of it as a personal AI assistant with a web UI — you send it a prompt, it reasons, calls tools if needed, and responds.

- **Listens on:** `127.0.0.1:8090` (localhost only — not exposed to the network directly)
- **Served by:** `uvicorn` (the ASGI server)
- **State persistence:** Chat thread history is stored at `/mnt/raphael-state/chat_threads.json` (set via the `THREADS_STORE_PATH` environment variable)
- **Restart policy:** `Restart=always` with a 3-second delay — if it crashes, it comes back automatically

### Why User-Level Systemd?

The service runs under user `maynard` rather than as a root system service. This is a deliberate design choice: the runner needs access to the user's home directory, `.env` secrets, and the lab-runner virtualenv. **Systemd linger** (`loginctl enable-linger maynard`) ensures the user's systemd instance starts at boot, so the service runs even when nobody is logged in.

---

## How It's Deployed & Wired Together

### Deployment Flow

```
Ansible Control Node
  └─ playbook: ai-master.yml
       ├─ apt install (ansible, git, jq, python3-venv)
       ├─ mkdir /home/maynard/lab-runner/{tools,.venv}
       ├─ pip install into .venv (openai, fastapi, uvicorn, etc.)
       ├─ blockinfile → .bashrc aliases
       ├─ loginctl enable-linger maynard
       ├─ copy → ~/.config/systemd/user/raphael.service
       ├─ handler: daemon-reload + restart raphael.service
       └─ systemd: enable + start raphael.service (user scope)
```

### Port & Network Map

| Service | Port | Bind Address | Scope |
|---------|------|-------------|-------|
| Raphael Web Runner | `8090` | `127.0.0.1` (localhost) | User systemd (`maynard`) |

The runner binds to localhost only. External access (if needed) would require a reverse proxy on another node or an SSH tunnel.

### Data Flow

```
User/Client → 127.0.0.1:8090 → uvicorn → web.py (FastAPI)
                                              │
                                              ├─→ OpenAI API (LLM calls)
                                              ├─→ tools/ (script execution)
                                              └─→ /mnt/raphael-state/chat_threads.json (persistence)
```

### Key Systemd Unit Details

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

The unit is installed at `~maynard/.config/systemd/user/raphael.service` with mode `0664`, owned by `maynard`. The Ansible task uses `notify` to trigger a handler that reloads the user systemd daemon and restarts the service whenever the unit file changes.

### Relationship to Other Nodes

The `ai-master` does **not** run inference locally. LLM inference is handled by `z170n`, which runs `llama-server` (a llama.cpp OpenAI-compatible inference server) on a GTX 1080 Ti. The `ai-master`'s Raphael runner calls out to LLM APIs (via the `openai` client) — whether that's a cloud API or the local `llama-server` on `z170n` depends on the `.env` configuration. The `orin-nano` node runs a separate `raphael-mapper` service on port `8003` for AST repo mapping, deployed via its own playbook (`deploy_mapper.yml`).

### Hardware-Agnostic Design

Per the project's **Flux-Resilient Hardware & Playbook Rule**, the `ai-master.yml` playbook avoids hardcoding mutable hardware state (RAM size, GPU model, block device paths, interface names). Hardware specs are tracked separately in `~/homelab-iac/hardware/ai-master.yaml`, generated by the `hardware_inventory` and `discover_nodes` tools. This means the playbook survives drive swaps, memory upgrades, and NIC replacements without edits.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:35 AM EST.*
