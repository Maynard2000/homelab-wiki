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
| `python-dotenv` | Loads `.env` secrets from disk |
| `ddgs` | DuckDuckGo search library (web-search tool capability) |

### 3. Shell Aliases

Two convenience aliases are injected into `~maynard/.bashrc` via an Ansible-managed block:

| Alias | Resolves To |
|-------|-------------|
| `lab` | `~/lab-runner/.venv/bin/python ~/lab-runner/runner.py` |
| `lab-tool` | `~/lab-runner/.venv/bin/python ~/lab-runner/make_tool.py` |

### 4. Retired Services (Explicitly Disabled)

The playbook actively stops and disables five legacy user-level systemd units that are no longer needed:

- `hermes-dashboard.service`
- `hermes-gateway.service`
- `skillclaw-dashboard.service`
- `skillclaw-evolve.service`
- `skillclaw-proxy.service`

---

## How It Is Deployed & Wired Together

### Deployment Flow

The entire node is provisioned by running the single playbook `ai-master.yml` against the `ai-master` host group with `become: true` (root escalation). The playbook executes in this order:

1. **`apt install`** — installs the four control-plane packages with a 1-hour cache TTL.
2. **Directory creation** — ensures `/home/maynard/lab-runner/`, `tools/`, and `~/.config/systemd/user/` exist with mode `0775`, owned by `maynard`.
3. **`pip install`** — creates the `.venv` virtualenv and installs the five Python dependencies, running as user `maynard`.
4. **Blockinfile** — injects the `lab` and `lab-tool` aliases into `.bashrc`.
5. **Systemd linger** — runs `loginctl enable-linger maynard` so user-level services survive reboots without an active login session.
6. **Service unit deploy** — copies `raphael.service` into `~/.config/systemd/user/`.
7. **Service enable + start** — enables and starts `raphael.service` in user scope.
8. **Retired service cleanup** — stops and disables the five legacy services.

### Raphael Service Unit

The `raphael.service` user unit is the key wiring:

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
| **Server** | `uvicorn` serving the FastAPI `web:app` |
| **State persistence** | Chat threads stored at `/mnt/raphael-state/chat_threads.json` |
| **Restart policy** | `always`, with 3-second backoff |
| **Scope** | User-level (`maynard`), enabled via systemd linger |

### Data Flow

```
User/Client ──HTTP──▶ 127.0.0.1:8090 (uvicorn)
                          │
                          ▼
                      web.py (FastAPI)
                          │
              ┌───────────┼───────────┐
              ▼           ▼           ▼
         openai SDK    ddgs lib    tools/ scripts
         (LLM calls)  (web search) (custom tools)
              │                       │
              ▼                       ▼
         Remote LLM API         /home/maynard/lab-runner/tools/
              
         Chat state ◀──────────────────────▶ /mnt/raphael-state/chat_threads.json
```

The Raphael runner binds to localhost only, meaning external access requires a reverse proxy or SSH tunnel. It calls out to remote LLM APIs via the `openai` package (not local inference — there's no GPU here), uses `ddgs` for DuckDuckGo search results, and can execute custom tool scripts from the `tools/` directory. Conversation state is persisted as JSON on a mounted path.

### Relationship to Other Nodes

The `ai-master` does **not** run inference locally. LLM inference is handled by `z170n`, which runs `llama-server` (a llama.cpp OpenAI-compatible server) on a GTX 1080 Ti, deployed via its own playbook `z170n.yml`. The `ai-master` communicates with LLM endpoints over the network using the OpenAI client library, making it a pure orchestration and API-routing layer.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:57 AM EST.*
