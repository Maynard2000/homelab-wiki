# AI Master Node

## Overview

The **AI Master Node** (`ai-master` / `192.168.1.102`) is the stateless control plane for the homelab's AI stack. It hosts **Raphael**—a FastAPI/Uvicorn web application that orchestrates LLM inference, tool execution, and Web Push notifications across the cluster. It runs on a compact Lenovo ThinkCentre with an Intel i5-8500T (6 cores, no discrete GPU), delegating all heavy compute to dedicated GPU workers.

## Hardware Profile

| Component | Detail |
|-----------|--------|
| `ai-master` (`192.168.1.102`) | Lenovo ThinkCentre 10T8S2BC00 |
| CPU | Intel i5-8500T @ 2.10 GHz (6C/6T) |
| Memory | 16 GB DDR4-2666 (1 of 2 slots) |
| Storage | 238.5 GB NVMe (Lenovo 2280S) |
| Network | eno1 @ 1000 Mb/s (Intel I219-V) |
| GPU | None (Intel UHD 630 iGPU only) |

No discrete GPU means all LLM inference is offloaded to worker nodes such as `z170n` (GTX 1080 Ti) or `thinkpad-p53`.

## What's Installed & Configured

### Raphael Control Plane (FastAPI Web App)

The core service is **Raphael**, a Python web application serving as the homelab's AI orchestration layer. It provides:

- **Chat interface** with persistent thread storage (`/mnt/raphael-state/chat_threads.json`)
- **Tool execution harness** with a 4-zone KV cache architecture, thread lifecycle management, and a context-aware `create_tool` gate
- **Retry logic** capped at 2 consecutive tool parse/lint errors before aborting
- **Web Push notifications** via `pywebpush` + `py-vapid`
- **OpenAI-compatible API routing** to downstream inference nodes

### Key Python Dependencies

| Package | Purpose |
|---------|---------|
| `fastapi` 0.165 + `uvicorn` 0.55 | Async web framework & ASGI server |
| `openai` 3.61 | Client library for LLM API calls |
| `pywebpush` 2.5 + `py-vapid` 1.9 | Web Push notification delivery |
| `httpx2` 2.17 + `aiohttp` 3.14 | Async HTTP client for API routing |
| `pydantic` 2.14 | Request/response schema validation |
| `python-dotenv` 1.2 | Environment variable loading |
| `lxml` 6.2 + `requests` 2.34 | HTML parsing & sync HTTP |
| `ddgs` 9.16 | DuckDuckGo search integration |
| `opentelemetry-api` 1.45 | Observability / tracing hooks |

## Deployment & Wiring

### Ansible Playbook: `deploy_ai_master.yml`

The entire control plane is provisioned via a single Ansible playbook targeting the `control` host group. Here's how it wires together:

1. **System packages** — Installs `python3-venv`, `python3-pip`, `git`, `ansible`, and `openssh-client` via apt.
2. **Python venv** — Creates a virtual environment at `~/lab-runner/.venv`.
3. **Pinned dependencies** — Copies `ai-master-requirements.txt` into the app directory and installs all packages into the venv.
4. **Systemd user service** — Deploys `raphael-web.service` as a **user-level** systemd unit (not system-wide), ensuring it runs under the logged-in user's context.

### Service Configuration

The `raphael-web.service` unit is configured as follows:

- **Working directory:** `~/lab-runner`
- **ExecStart:** `~/lab-runner/.venv/bin/uvicorn web:app --host <node-IP> --port 8090`
- **Restart policy:** `always` with a 3-second delay
- **Environment:** `PYTHONUNBUFFERED=1` for real-time log streaming
- **State drop-in:** A separate `state.conf` sets `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` and `TimeoutStopSec=3`

### Persistence Across Reboots

The playbook runs `loginctl enable-linger` for the deploying user, which allows user-level systemd services to start automatically at boot without an active login session. The service is then enabled and started immediately via `systemctl --user`.

### Network & Port Summary

| Service | Port | Protocol |
|---------|------|----------|
| Raphael Web UI + API | 8090 | HTTP (Uvicorn) |

The service binds to the node's LAN IP (`192.168.1.102`) on port **8090**, making it reachable from other homelab nodes and client devices on the local network.

### Data Flow

```
Client Browser
      │
      ▼ (port 8090)
┌─────────────────────┐
│  Raphael (ai-master) │
│  FastAPI / Uvicorn   │
│                     │
│  • Chat threads ────┼──▶ /mnt/raphael-state/chat_threads.json
│  • Tool harness ────┼──▶ 4-zone KV cache (in-process)
│  • Web Push ────────┼──▶ pywebpush → browser VAPID endpoint
│  • LLM routing ─────┼──▶ openai client → z170n:8080 (llama.cpp)
└─────────────────────┘
```

Raphael acts as a **stateless orchestrator**: it holds no model weights and no GPU. All inference requests are forwarded via the OpenAI-compatible client library to downstream GPU workers (e.g., `z170n` running llama.cpp on port 8080 with a 24K context window). Tool execution results are cached in a 4-zone KV cache managed in-process, and conversation threads persist to a JSON file on disk.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:05 AM EST.*
