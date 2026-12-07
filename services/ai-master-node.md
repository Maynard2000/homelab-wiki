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

Two convenience aliases are injected into `~maynard/.bashrc` via an Ansible-managed block:

| Alias | Command |
|-------|---------|
| `lab` | `~/lab-runner/.venv/bin/python ~/lab-runner/runner.py` |
| `lab-tool` | `~/lab-runner/.venv/bin/python ~/lab-runner/make_tool.py` |

These let you invoke the Raphael CLI runner and the tool-scaffolding utility from any shell session.

### 4. Retired Services (Explicitly Disabled)

The playbook actively stops and disables five legacy user-level systemd units that are no longer needed:

- `hermes-dashboard.service`
- `hermes-gateway.service`
- `skillclaw-dashboard.service`
- `skillclaw-evolve.service`
- `skillclaw-proxy.service`

This ensures no zombie processes or port conflicts from previous iterations of the stack.

---

## How It Is Deployed & Wired Together

### Deployment Flow

The entire node is provisioned by running the `ai-master.yml` playbook against the `ai-master` host group. The playbook runs with `become: true` (root) but switches to `become_user: maynard` for user-scoped tasks. The sequence is:

1. **Install system packages** (`apt`) — ansible, git, jq, python3-venv.
2. **Create directory structure** — `lab-runner/`, `lab-runner/tools/`, and `~/.config/systemd/user/` owned by `maynard` with mode `0775`.
3. **Create Python venv and install dependencies** — `python3 -m venv` at `{{ runner_dir }}/.venv`, then `pip install` the five Python packages.
4. **Inject shell aliases** — `blockinfile` writes the `lab` and `lab-tool` aliases into `.bashrc`.
5. **Enable systemd linger** — `loginctl enable-linger maynard` so user services start at boot without an active login session.
6. **Deploy the Raphael systemd unit** — writes `~/.config/systemd/user/raphael.service`.
7. **Enable and start the service** — `systemctl --user enable raphael.service` with `daemon_reload: true`.
8. **Disable retired services** — loops over the five legacy units, stopping and disabling each.

### Raphael Service Unit

The systemd user unit (`raphael.service`) is the key wiring:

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
| **Restart policy** | `always`, with 3-second backoff |
| **State persistence** | Chat threads stored at `/mnt/raphael-state/chat_threads.json` |
| **Scope** | User-level (`scope: user`), enabled via linger |
| **Runtime dir** | `XDG_RUNTIME_DIR=/run/user/1000` (UID 1000 = maynard) |

### Data Flow

```
User/Client ──HTTP──▶ 127.0.0.1:8090 (uvicorn)
                          │
                          ▼
                      web.py (FastAPI)
                          │
              ┌───────────┼───────────┐
              ▼           ▼           ▼
         OpenAI API   ddgs search   tools/
         (LLM calls)  (web queries) (scripts)
              │                       │
              ▼                       ▼
         /mnt/raphael-state/    runner.py CLI
         chat_threads.json      (lab alias)
```

The Raphael runner binds to localhost only, meaning external access requires a reverse proxy or SSH tunnel. The `THREADS_STORE_PATH` environment variable points to a mounted path (`/mnt/raphael-state/`) for persistent conversation state across restarts.

### Relationship to Other Nodes

The `ai-master` does **not** run inference locally. LLM inference is handled by `z170n`, which runs `llama-server` (a llama.cpp OpenAI-compatible server) on a GTX 1080 Ti, deployed via its own playbook (`z170n.yml`). The `ai-master` communicates with inference endpoints via the `openai` Python client, treating remote nodes as OpenAI-compatible API backends. Additionally, `orin-nano` hosts the Raphael AST Repo & Web Contract Mapper on port `8003` (deployed via `deploy_mapper.yml`), providing code-analysis capabilities that the Raphael runner can invoke as tools.

### Hardware-Agnostic Design

Per the project's Flux-Resilient Hardware rule, the `ai-master.yml` playbook avoids hardcoding mutable hardware state (RAM size, disk paths, interface names). Hardware facts live in `~/homelab-iac/hardware/ai-master.yaml`, generated by the `hardware_inventory` and `discover_nodes` tools. The playbook itself only references logical paths and user-scoped operations, making it resilient to drive swaps, NIC replacements, or memory upgrades without edits.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:22 PM EST.*
