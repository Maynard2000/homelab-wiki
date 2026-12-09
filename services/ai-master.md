# AI Master Node

## Overview

The **AI Master Node** (`ai-master` / `192.168.1.102`) is the stateless control plane for the homelab's AI stack. It hosts the Raphael web interface—a FastAPI/Uvicorn application that orchestrates inference, tool execution, and notification services across the cluster. It runs on a compact Lenovo ThinkCentre with an Intel i5-8500T (6 cores, no discrete GPU), delegating heavy compute to dedicated GPU workers.

## Hardware Profile

| Component | Detail |
|-----------|--------|
| `ai-master` (`192.168.1.102`) | Lenovo ThinkCentre, i5-8500T @ 2.10 GHz |
| Memory | 16 GB DDR4 (1 of 2 slots populated) |
| Storage | 238.5 GB NVMe (Lenovo 2280S) |
| Network | eno1 @ 1000 Mb/s (Intel I219-V) |
| GPU | None (Intel UHD 630 iGPU only) |

No discrete GPU means all LLM inference is offloaded to worker nodes like `z170n` (GTX 1080 Ti) or `thinkpad-p53`.

## What's Installed & Configured

### Raphael Control Plane (FastAPI Web App)

The core service is **Raphael**—a Python web application serving as the homelab's AI orchestration layer. It provides:

- **Chat interface** with persistent thread storage
- **Tool execution harness** with a 4-zone KV cache architecture, thread lifecycle management, and context-aware `create_tool` gate
- **Retry logic** capped at 2 consecutive tool parse/lint errors before aborting
- **Web Push notifications** (bidirectional ON/OFF toggle + unsubscribe endpoint)
- **OpenAI-compatible API routing** to downstream inference nodes

### Key Python Dependencies

| Package | Purpose |
|---------|---------|
| `fastapi` + `uvicorn` | Async web framework & ASGI server |
| `openai` | Client library for LLM API calls |
| `pywebpush` + `py-vapid` | Web Push notification delivery |
| `httpx2` / `aiohttp` | Async HTTP for inter-node communication |
| `ddgs` | DuckDuckGo search integration |
| `lxml` | HTML parsing for web scraping tools |
| `pydantic` | Request/response schema validation |
| `python-dotenv` | Environment variable loading |
| `opentelemetry-api` | Observability / tracing hooks |

## Deployment Architecture

### Ansible Playbook: `deploy_ai_master.yml`

The control plane is provisioned via a single Ansible playbook targeting the `control` host group. Here's the full deployment flow:

1. **System packages** — `python3-venv`, `python3-pip`, `git`, `ansible`, `openssh-client` installed via `apt`.
2. **Python venv** — Created at `~/lab-runner/.venv`.
3. **Pinned dependencies** — `ai-master-requirements.txt` is copied into `~/lab-runner/` and installed into the venv.
4. **Systemd user unit** — A `raphael-web.service` unit is deployed to `~/.config/systemd/user/`.
5. **State drop-in** — A `state.conf` override sets `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json`.
6. **Linger enabled** — `loginctl enable-linger` ensures the user service survives reboots without an active login session.
7. **Service started** — `daemon_reload`, `enabled`, and `state: started` in one pass.

### Systemd Unit Details

The `raphael-web.service` runs as a **user-level** systemd unit:

- **ExecStart:** `~/lab-runner/.venv/bin/uvicorn web:app --host <node-ip> --port 8090`
- **Restart policy:** `always` with 3-second backoff
- **Environment:** `PYTHONUNBUFFERED=1` (for real-time log streaming)
- **Timeout:** `TimeoutStopSec=3` (fast shutdown for stateless design)

### Port & Data Flow

| Service | Port | Protocol |
|---------|------|----------|
| Raphael Web UI | 8090 | HTTP |
| Thread store | — | JSON file on disk |

**Data flow summary:**

- Inbound requests hit port **8090** on `ai-master`.
- Chat threads persist to `/mnt/raphael-state/chat_threads.json`.
- Inference requests are proxied via the `openai` client to GPU workers (e.g., `z170n` on port 8080 running llama.cpp).
- Tool execution (search, scraping) runs locally on `ai-master` using `ddgs` and `lxml`.
- Web Push notifications are delivered via `pywebpush` using VAPID keys.

## How It Wires Together

```
Browser ──► ai-master:8090 (Raphael/FastAPI)
                │
                ├──► z170n:8080 (llama.cpp, Qwen2.5-Coder-14B)
                ├──► thinkpad-p53 (TTS/Piper)
                ├──► DuckDuckGo (search tools)
                └──► Web Push (browser subscriptions)
```

The 4-zone KV cache architecture manages context windows per thread, ensuring the orchestrator can maintain multi-turn conversations without exceeding downstream model context limits. The `create_tool` gate is context-aware—tools are only instantiated when the conversation state warrants it, reducing unnecessary overhead.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:54 AM EST.*
