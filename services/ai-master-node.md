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
| `python-dotenv` | Loads `.env` secrets/config at runtime |
| `ddgs` | DuckDuckGo search integration for tool use |

### 3. Shell Aliases

Two convenience aliases are injected into `~maynard/.bashrc` via an Ansible-managed `blockinfile`:

| Alias | Resolves To | Purpose |
|-------|-------------|---------|
| `lab` | `~/lab-runner/.venv/bin/python ~/lab-runner/runner.py` | CLI entry point for the Raphael agent |
| `lab-tool` | `~/lab-runner/.venv/bin/python ~/lab-runner/make_tool.py` | Scaffolds new tool scripts |

### 4. Systemd User Service — `raphael.service`

Deployed to `~maynard/.config/systemd/user/raphael.service`. This is a **user-scoped** systemd unit (not system-level), enabled via `loginctl enable-linger maynard` so it persists across reboots without requiring an interactive login.

**Unit configuration:**

| Setting | Value |
|---------|-------|
| **ExecStart** | `~/lab-runner/.venv/bin/uvicorn web:app --host 127.0.0.1 --port 8090` |
| **WorkingDirectory** | `/home/maynard/lab-runner` |
| **Environment** | `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` |
| **Restart** | `always` (3-second delay) |
| **WantedBy** | `default.target` |
| **Port** | `8090` (localhost only) |

### 5. Retired Services (Explicitly Disabled)

The playbook also ensures five legacy user services are **stopped and disabled** to prevent conflicts:

- `hermes-dashboard.service`
- `hermes-gateway.service`
- `skillclaw-dashboard.service`
- `skillclaw-evolve.service`
- `skillclaw-proxy.service`

---

## How It's Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** `ai-master.yml` targets `hosts: ai-master` with `become: true`.
2. **Packages** are installed via `apt` with a 1-hour cache TTL.
3. **Directories** (`lab-runner/`, `lab-runner/tools/`, `~/.config/systemd/user/`) are created with mode `0775`, owned by `maynard`.
4. **Python venv** is created at `lab-runner/.venv` and dependencies are pip-installed.
5. **Shell aliases** are injected into `.bashrc` via `blockinfile` with a unique Ansible marker.
6. **Linger** is enabled for `maynard` so user systemd services survive reboots.
7. **`raphael.service`** unit file is copied, then the service is daemon-reloaded, enabled, and started.
8. **Retired services** are explicitly disabled and stopped.

### Data Flow & Networking

```
User/Client ──HTTP──▶ 127.0.0.1:8090 (uvicorn)
                          │
                          ▼
                      web.py (FastAPI)
                          │
              ┌───────────┼───────────┐
              ▼           ▼           ▼
         OpenAI API   ddgs search  tools/ scripts
              │
              ▼
         LLM Response
```

- The Raphael web runner binds to **127.0.0.1:8090** — localhost only, not exposed to the network directly. External access would require a reverse proxy or port forward.
- Chat thread state is persisted to `/mnt/raphael-state/chat_threads.json` (a mounted path, likely shared storage or a separate partition).
- The `openai` package makes outbound API calls to OpenAI's LLM endpoints for inference — the node itself does **no local model serving**.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|------|------|---------------------------|
| `z170n` | GPU inference node (GTX 1080 Ti, `llama-server`) | ai-master routes inference requests here instead of running models locally |
| `orin-nano` | Raphael AST Repo & Web Contract Mapper (port 8003) | Separate service deployed via `deploy_mapper.yml`; ai-master's RAG/wiki tools may reference it |

### Key Design Decisions

- **User-scoped systemd** (not system-level) keeps the runner isolated under `maynard`'s permissions and avoids root-level service sprawl.
- **Linger** ensures the service starts at boot without requiring a login session.
- **Localhost binding** on port 8090 is a security choice — the runner is not directly internet-facing.
- **Hardware-agnostic playbooks** per the SKILLS.md flux-resilient rule: the playbook uses `ansible_facts` and capability checks rather than hardcoded hardware paths, so it survives drive swaps or node migrations.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:53 UTC.*
