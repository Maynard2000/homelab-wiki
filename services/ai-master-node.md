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

The playbook injects two aliases into `maynard`'s `.bashrc` via `blockinfile`:

| Alias | Command | Purpose |
|-------|---------|---------|
| `lab` | `~/lab-runner/.venv/bin/python ~/lab-runner/runner.py` | Invoke the Raphael CLI runner |
| `lab-tool` | `~/lab-runner/.venv/bin/python ~/lab-runner/make_tool.py` | Scaffold a new tool script |

### 4. Systemd User Service — `raphael.service`

Deployed to `~maynard/.config/systemd/user/raphael.service` and enabled with linger so it survives reboots without an interactive login.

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

This is the homelab's AI agent interface. It runs a **FastAPI** web application (`web.py`) served by **uvicorn** on `127.0.0.1:8090`. When you hit that port, you get an HTTP API that accepts chat-style requests, forwards them to an LLM via the **OpenAI** client library, and can invoke local tool scripts from the `tools/` directory. It also supports DuckDuckGo web search (`ddgs`) for retrieval-augmented responses.

The service stores conversation threads at `/mnt/raphael-state/chat_threads.json` (set via the `THREADS_STORE_PATH` environment variable), giving it persistent memory across restarts.

Because it binds to `127.0.0.1`, it is **not directly exposed** to the network — access is expected through a reverse proxy or SSH tunnel.

### The CLI Runner (`lab`)

`runner.py` is a command-line entry point for interacting with Raphael outside the web UI. It shares the same virtualenv and tool ecosystem but runs interactively in a terminal.

### Tool Scaffolding (`lab-tool`)

`make_tool.py` generates boilerplate for new tool scripts, which get dropped into `/home/maynard/lab-runner/tools/`. This lets the agent's capabilities grow over time without manual file creation.

---

## How It Is Deployed & Wired Together

### Deployment Flow

The entire node is provisioned by running the `ai-master.yml` playbook against the `ai-master` host group. The playbook executes as root (`become: true`) but switches to user `maynard` for user-scoped tasks.

**Step-by-step execution order:**

1. **Install system packages** — `apt` installs `ansible`, `git`, `jq`, `python3-venv` with a 1-hour cache TTL.
2. **Create directories** — Ensures `/home/maynard/lab-runner/`, `tools/`, and `~/.config/systemd/user/` exist with mode `0775`.
3. **Create virtualenv & install Python deps** — Runs `python3 -m venv` and `pip install` for the five Python packages, all as user `maynard`.
4. **Inject shell aliases** — Uses `blockinfile` with an Ansible-managed marker block in `.bashrc`.
5. **Enable systemd linger** — Runs `loginctl enable-linger maynard` so user services start at boot without login.
6. **Deploy `raphael.service` unit file** — Writes the systemd unit to `~maynard/.config/systemd/user/raphael.service`.
7. **Enable & start the service** — Calls `systemd` module with `scope: user`, `daemon_reload: true`, `enabled: true`, `state: started`.
8. **Disable retired services** — Stops and disables the five legacy Hermes/SkillClaw services.

### Key Ports & Network

| Service | Bind Address | Port | Scope |
|---------|-------------|------|-------|
| Raphael web runner | `127.0.0.1` | `8090` | Localhost only |

### Systemd Unit Details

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

Key behaviors:
- **`Restart=always` / `RestartSec=3`** — The service auto-restarts on crash with a 3-second backoff.
- **`WantedBy=default.target`** — Starts on boot (enabled via linger).
- **`After=network.target`** — Waits for network availability before starting.

### Data Flow

```
User request → 127.0.0.1:8090 (reverse proxy / SSH tunnel)
    → uvicorn → FastAPI (web.py)
        → OpenAI API (LLM inference)
        → tools/ scripts (local execution)
        → ddgs (web search)
        → /mnt/raphael-state/chat_threads.json (thread persistence)
```

### Hardware Agnosticism

Per the homelab's **Flux-Resilient Hardware & Playbook Rule**, the playbook avoids hardcoding mutable hardware state. Interface names, block device paths, and RAM sizes are never referenced in `ai-master.yml`. Live hardware specs are sourced from `~/homelab-iac/hardware/ai-master.yaml` (generated by `hardware_inventory` and `discover_nodes`), keeping the playbook portable across hardware swaps.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:51 UTC.*
