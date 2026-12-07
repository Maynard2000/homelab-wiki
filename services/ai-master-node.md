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

The playbook injects two aliases into `~maynard/.bashrc` via `blockinfile`:

| Alias | Command | Purpose |
|-------|---------|---------|
| `lab` | `~/lab-runner/.venv/bin/python ~/lab-runner/runner.py` | Invoke the Raphael CLI runner |
| `lab-tool` | `~/lab-runner/.venv/bin/python ~/lab-runner/make_tool.py` | Scaffold a new tool script |

### 4. Retired Services (Explicitly Disabled)

The playbook actively stops and disables five legacy user-level systemd units to prevent conflicts:

- `hermes-dashboard.service`
- `hermes-gateway.service`
- `skillclaw-dashboard.service`
- `skillclaw-evolve.service`
- `skillclaw-proxy.service`

---

## How It Is Deployed & Wired Together

### Deployment Flow

The entire node is provisioned by a single Ansible playbook run:

```
homelab-iac/playbooks/ai-master.yml
```

The playbook targets `hosts: ai-master` with `become: true` (root), then drops into user context (`become_user: maynard`) for user-scoped tasks. The sequence is:

1. **Install system packages** (`apt`) — ansible, git, jq, python3-venv.
2. **Create directories** — `/home/maynard/lab-runner/`, `tools/`, and `~/.config/systemd/user/`.
3. **Create virtualenv & install Python deps** — `pip` into `.venv` as user `maynard`.
4. **Inject shell aliases** — `blockinfile` into `.bashrc`.
5. **Enable systemd linger** — `loginctl enable-linger maynard` so user services survive reboots without an active login session.
6. **Deploy the Raphael systemd unit** — writes `~/.config/systemd/user/raphael.service`.
7. **Enable & start the service** — `systemd` module with `scope: user`, `daemon_reload: true`.
8. **Disable retired services** — ensures old Hermes/SkillClaw units stay off.

### Raphael Service Unit

The systemd unit deployed at `~maynard/.config/systemd/user/raphael.service`:

| Field | Value |
|-------|-------|
| **Description** | Raphael Homelab Web Runner |
| **WorkingDirectory** | `/home/maynard/lab-runner` |
| **ExecStart** | `.venv/bin/uvicorn web:app --host 127.0.0.1 --port 8090` |
| **Environment** | `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` |
| **Restart** | `always`, with 3-second delay |
| **WantedBy** | `default.target` |

Key design choices:

- **Binds to `127.0.0.1:8090`** — the service is localhost-only. External access would require a reverse proxy or SSH tunnel, keeping the API surface minimal.
- **User-scoped systemd** — runs under `maynard`'s user session, not as a system service. Linger is enabled so it starts at boot.
- **Thread persistence** — chat threads are stored at `/mnt/raphael-state/chat_threads.json`, suggesting a mounted volume or shared path for state durability.

### Data Flow

```
User (browser/CLI)
  │
  ▼
raphael.service (uvicorn, 127.0.0.1:8090)
  │
  ├──► OpenAI API (via `openai` package) — LLM inference
  ├──► DuckDuckGo (via `ddgs`) — web search
  ├──► /mnt/raphael-state/chat_threads.json — thread persistence
  └──► tools/ directory — extensible tool scripts
```

Raphael acts as an orchestrator: it receives requests via its FastAPI endpoint, calls out to LLM APIs for reasoning, uses search tools for grounding, and persists conversation state to disk. It does **not** run local inference — that work is delegated to GPU-equipped nodes like `z170n` (which runs `llama-server` on a GTX 1080 Ti, deployed via its own playbook `homelab-iac/playbooks/z170n.yml`).

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|------|------|--------------------------|
| `ai-master` | Control plane, Raphael runner | This node — orchestrates, no GPU inference |
| `z170n` | GPU inference node | Runs `llama-server` (GTX 1080 Ti); Raphael may call it for local LLM inference |
| `orin-nano` | RAG/mapper node | Runs `raphael-mapper` on port 8003; hosts Qdrant RAG index |

The `ai-master` node is the glue: it runs Ansible to provision everything else, hosts the Raphael agent that users interact with, and coordinates the cluster's AI capabilities without needing its own GPU.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 09:14 PM EST.*
