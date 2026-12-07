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
| `python-dotenv` | Loads `.env` secrets from disk |
| `ddgs` | DuckDuckGo search integration for tool use |

### 3. Shell Aliases

Two convenience aliases are injected into `~maynard/.bashrc` via an Ansible-managed block:

| Alias | Command |
|-------|---------|
| `lab` | `~/lab-runner/.venv/bin/python ~/lab-runner/runner.py` |
| `lab-tool` | `~/lab-runner/.venv/bin/python ~/lab-runner/make_tool.py` |

### 4. Retired Services (Disabled)

The playbook explicitly disables and stops five legacy user-level systemd services that are no longer needed:

- `hermes-dashboard.service`
- `hermes-gateway.service`
- `skillclaw-dashboard.service`
- `skillclaw-evolve.service`
- `skillclaw-proxy.service`

---

## How It Is Deployed & Wired Together

### Ansible Playbook Flow

The playbook `ai-master.yml` targets `hosts: ai-master` with `become: true` (root). It runs as user `maynard` for most tasks. The sequence:

1. **Install packages** — `apt` installs `ansible`, `git`, `jq`, `python3-venv` with a 1-hour cache TTL.
2. **Create directories** — Ensures `/home/maynard/lab-runner/`, `tools/`, and `~/.config/systemd/user/` exist with mode `0775`.
3. **Create virtualenv & install deps** — Runs `pip` into `.venv` as user `maynard`, installing the five Python packages listed above.
4. **Inject shell aliases** — Uses `blockinfile` to add `lab` and `lab-tool` aliases to `.bashrc`.
5. **Enable systemd linger** — Runs `loginctl enable-linger maynard` so user services start at boot without a login session.
6. **Deploy Raphael systemd unit** — Writes `~/.config/systemd/user/raphael.service`.
7. **Enable & start the service** — Uses `systemd` module with `scope: user` and `XDG_RUNTIME_DIR=/run/user/1000`.
8. **Disable retired services** — Stops and disables all five legacy units.

### Raphael Service Unit

The user-level systemd unit `raphael.service` is the key wiring:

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

| Aspect | Value |
|--------|-------|
| **Port** | `8090` (bound to `127.0.0.1` — localhost only) |
| **Server** | `uvicorn` serving the FastAPI `web:app` |
| **State persistence** | Chat threads stored at `/mnt/raphael-state/chat_threads.json` |
| **Restart policy** | `always` with 3-second backoff |
| **Scope** | User-level (`maynard`), enabled via linger |

### Data Flow

```
User/Client ──HTTP──▶ 127.0.0.1:8090 (uvicorn)
                          │
                          ▼
                     web.py (FastAPI)
                          │
              ┌───────────┼───────────┐
              ▼           ▼           ▼
         openai SDK    tools/     chat_threads.json
         (LLM calls)  (scripts)  (/mnt/raphael-state/)
```

The Raphael runner binds to localhost only, meaning external access requires a reverse proxy or SSH tunnel. It calls the OpenAI API for LLM inference (not local models), executes tool scripts from the `tools/` directory, and persists conversation threads to a JSON file on a mounted path.

### Relationship to Other Nodes

The `ai-master` does **not** run inference locally. GPU workloads are handled by `z170n` (GTX 1080 Ti running `llama-server` on a separate systemd unit). The `ai-master` orchestrates via Ansible and routes AI requests through the OpenAI API or potentially to `z170n`'s OpenAI-compatible endpoint. The `orin-nano` node hosts the Raphael AST Repo & Web Contract Mapper on port `8003` (deployed via `deploy_mapper.yml`), a separate service from the runner on `ai-master`.

### Hardware-Agnostic Design

Per the project's Flux-Resilient rule, the playbook avoids hardcoding mutable hardware state. Live specs are sourced from `~/homelab-iac/hardware/ai-master.yaml` (generated by `hardware_inventory` and `discover_nodes` tools). The playbook uses capability checks and `ansible_facts` rather than fixed device paths or interface names, ensuring it survives drive swaps, NIC replacements, or node migrations without edits.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 10:14 AM EST.*
