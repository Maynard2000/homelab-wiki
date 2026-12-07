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
| `python-dotenv` | `.env` file loading for secrets/config |
| `ddgs` | DuckDuckGo search integration for tool use |

### 3. Shell Aliases

The playbook injects two aliases into `~maynard/.bashrc` via `blockinfile`:

| Alias | Command |
|-------|---------|
| `lab` | `~/lab-runner/.venv/bin/python ~/lab-runner/runner.py` |
| `lab-tool` | `~/lab-runner/.venv/bin/python ~/lab-runner/make_tool.py` |

These give quick CLI access to the runner and a tool-scaffolding utility without activating the venv manually.

### 4. Retired Services Cleanup

The playbook explicitly disables and stops five legacy user-level systemd services that are no longer needed:

- `hermes-dashboard.service`
- `hermes-gateway.service`
- `skillclaw-dashboard.service`
- `skillclaw-evolve.service`
- `skillclaw-proxy.service`

This ensures no zombie processes or port conflicts from previous iterations.

---

## How It Is Deployed & Wired Together

### Ansible Playbook Flow

The playbook `ai-master.yml` runs as user `maynard` with `become: true` (sudo). Key variables:

| Variable | Value |
|----------|-------|
| `ctrl_user` | `maynard` |
| `ctrl_home` | `/home/maynard` |
| `runner_dir` | `/home/maynard/lab-runner` |
| `raphael_port` | `8090` |

**Task sequence:**

1. **Install system packages** — `apt` with cache refresh (valid 1 hour).
2. **Create directories** — `lab-runner/`, `lab-runner/tools/`, and `~/.config/systemd/user/` with mode `0775`.
3. **Create Python venv & install deps** — `pip` module targeting `.venv`, run as `maynard`.
4. **Inject shell aliases** — `blockinfile` into `.bashrc` with an Ansible-managed marker.
5. **Enable systemd linger** — `loginctl enable-linger maynard` so user services survive reboots without an active login session.
6. **Deploy `raphael.service`** — writes a user-level systemd unit file.
7. **Enable & start `raphael.service`** — with `daemon_reload: true`.
8. **Disable retired services** — loop over five legacy units, stopping and disabling each.

### Raphael Service Unit

The deployed unit at `~maynard/.config/systemd/user/raphael.service`:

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

| Aspect | Detail |
|--------|--------|
| **Bind address** | `127.0.0.1` (localhost only — not exposed to the network directly) |
| **Port** | `8090` |
| **Restart policy** | `always` with 3-second backoff |
| **State persistence** | Chat threads stored at `/mnt/raphael-state/chat_threads.json` |
| **Scope** | User-level systemd (not root), enabled via linger |

### Data Flow

```
User/Client ──▶ localhost:8090 ──▶ uvicorn ──▶ FastAPI (web.py)
                                                    │
                                                    ▼
                                              OpenAI API (LLM calls)
                                              + tools/ scripts
                                              + ddgs (search)
                                                    │
                                                    ▼
                                         /mnt/raphael-state/chat_threads.json
```

The service binds to loopback only, meaning external access requires a reverse proxy or SSH tunnel. The `THREADS_STORE_PATH` environment variable points to persistent chat history on a mounted path (`/mnt/raphael-state/`), decoupling state from the runner code.

### Relationship to Other Nodes

The `ai-master` does **not** run inference locally. LLM inference is handled by `z170n`, which runs `llama-server` (a llama.cpp OpenAI-compatible server) on a GTX 1080 Ti, deployed via its own playbook (`z170n.yml`) as a system-level systemd service. The Raphael runner on `ai-master` uses the `openai` Python client to call LLM endpoints — whether that's the OpenAI cloud API or a local `llama-server` on another node depends on the configured base URL in the runner's environment.

Additionally, `orin-nano` hosts the `raphael-mapper` service (port `8003`) deployed via `deploy_mapper.yml`, which provides AST-based repo and web contract mapping — a complementary service in the Raphael ecosystem but running on separate hardware.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:49 AM EST.*
