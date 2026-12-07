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

### 4. Retired Services (Explicitly Disabled)

The playbook actively stops and disables five legacy user-level systemd units that are no longer needed:

- `hermes-dashboard.service`
- `hermes-gateway.service`
- `skillclaw-dashboard.service`
- `skillclaw-evolve.service`
- `skillclaw-proxy.service`

---

## How It Is Deployed & Wired Together

### Ansible Playbook Flow

The playbook `ai-master.yml` targets `hosts: ai-master` with `become: true` (root). It runs as user `maynard` for all user-scoped tasks. The sequence:

1. **`apt` install** — installs the four control-plane packages with a 1-hour cache TTL.
2. **Directory creation** — ensures `/home/maynard/lab-runner/`, `tools/`, and `~/.config/systemd/user/` exist with mode `0775`.
3. **`pip` install** — creates the virtualenv at `.venv/` and installs the five Python packages.
4. **`blockinfile`** — injects the `lab` and `lab-tool` aliases into `.bashrc`.
5. **`loginctl enable-linger`** — enables systemd linger for `maynard` so user services survive reboots without an active login session.
6. **Deploy `raphael.service`** — writes the user-level systemd unit to `~/.config/systemd/user/raphael.service`.
7. **Enable & start** — activates the service with `daemon_reload: true`.
8. **Cleanup** — disables and stops the five retired services.

### Raphael Service Unit

The systemd unit that runs the web runner:

| Field | Value |
|-------|-------|
| **Unit file** | `~maynard/.config/systemd/user/raphael.service` |
| **Scope** | User (not system) — runs as `maynard` |
| **ExecStart** | `~/lab-runner/.venv/bin/uvicorn web:app --host 127.0.0.1 --port 8090` |
| **Port** | `8090` (localhost only) |
| **Environment** | `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` |
| **Restart policy** | `always`, with 3-second delay |
| **WantedBy** | `default.target` |

The service binds to `127.0.0.1:8090`, meaning it is only accessible locally on the node. External access would require a reverse proxy or port forward from another machine.

### Data Flow

```
User (SSH/browser)
  │
  ▼
raphael.service (uvicorn, 127.0.0.1:8090)
  │
  ├──► web.py (FastAPI app)
  │       │
  │       ├──► openai client ──► LLM API (cloud or local llama-server on z170n)
  │       ├──► ddgs ──► DuckDuckGo search
  │       └──► tools/ ──► custom tool scripts
  │
  └──► /mnt/raphael-state/chat_threads.json (conversation persistence)
```

### Key Design Decisions

- **User-scoped systemd + linger:** Rather than a system-level service, Raphael runs under `maynard`'s user session. `loginctl enable-linger` ensures it starts at boot without requiring a login. This keeps the service sandboxed to the user's permissions.
- **Localhost binding:** The `--host 127.0.0.1` flag means the runner is not directly exposed to the network. This is intentional for a control-plane node — access is mediated through SSH tunnels or a reverse proxy on another node.
- **Hardware-agnostic playbooks:** Per the project's Flux-Resilient rule, the playbook avoids hardcoding hardware details (RAM size, disk paths, interface names). Live hardware specs are tracked separately in `~/homelab-iac/hardware/ai-master.yaml`, generated by the `hardware_inventory` and `discover_nodes` tools.
- **State on `/mnt`:** Chat thread history is stored at `/mnt/raphael-state/chat_threads.json`, separating persistent state from the OS drive and simplifying backups or migrations.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:01 PM EST.*
