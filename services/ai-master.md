# AI Master Node

## Overview

The **AI Master Node** (`ai-master` / `192.168.1.102`) is the stateless control plane for the homelab's AI stack. It hosts **Raphael**—a FastAPI/Uvicorn web application that orchestrates LLM inference, tool execution, and Web Push notifications across the cluster. It runs on a compact Lenovo ThinkCentre with an Intel i5-8500T (6 cores, no discrete GPU), delegating all heavy compute to dedicated GPU workers.

## Hardware Profile

| Component | Detail |
|-----------|--------|
| Node | `ai-master` (`192.168.1.102`) |
| Model | Lenovo ThinkCentre 10T8S2BC00 |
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
| `httpx2` 2.17 + `httpcore2` 2.17 | Async HTTP client for API routing |
| `pydantic` 2.14 | Request/response schema validation |
| `ddgs` 9.16 | DuckDuckGo search integration |
| `lxml` 6.2 | HTML/XML parsing for tool results |
| `python-dotenv` 1.2 | Environment variable loading |
| `cryptography` 51.0 | VAPID key handling for Web Push |
| `opentelemetry-api` 1.45 | Observability/tracing hooks |

## Deployment & Wiring

### Ansible Playbook: `deploy_ai_master.yml`

The control plane is provisioned via an Ansible playbook targeting the `control` host group. The deployment sequence:

1. **System packages** — installs `python3-venv`, `python3-pip`, `git`, `ansible`, `openssh-client`
2. **Python venv** — creates a virtual environment at `~/lab-runner/.venv`
3. **Dependencies** — copies `ai-master-requirements.txt` into the app directory and installs all pinned packages
4. **Systemd unit** — deploys a user-level systemd service (`raphael-web.service`)
5. **Linger** — enables `loginctl enable-linger` so the user service survives reboots without an active login session

### Service Configuration

| Setting | Value |
|---------|-------|
| Service unit | `raphael-web.service` (user scope) |
| Working directory | `~/lab-runner` |
| ExecStart | `uvicorn web:app --host <node-ip> --port 8090` |
| Threads store | `/mnt/raphael-state/chat_threads.json` |
| Restart policy | `always` (3s delay) |
| Stop timeout | 3 seconds |

Key details:

- **Port 8090** — Uvicorn binds to the node's LAN IP on port 8090, serving the Raphael API
- **Environment** — `PYTHONUNBUFFERED=1` ensures logs stream in real time; `THREADS_STORE_PATH` is injected via a systemd drop-in (`state.conf`)
- **User scope** — runs as the deploying user (not root), with `WantedBy=default.target` for boot persistence

### Data Flow

```
User Browser / API Client
        │
        ▼
  ai-master:8090 (Raphael / Uvicorn)
        │
        ├──► Chat threads → /mnt/raphael-state/chat_threads.json
        ├──► Tool harness → 4-zone KV cache + retry gate
        ├──► Web Push → pywebpush (VAPID-signed)
        │
        ▼ (OpenAI-compatible routing)
  z170n:8080 (llama.cpp / GTX 1080 Ti)
  thinkpad-p53 (TTS / Piper voice)
```

### Downstream Workers

- **`z170n`** — runs `llama.cpp` on port **8080** with a GTX 1080 Ti, serving `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` at 24576 context length. Raphael routes inference requests here via the OpenAI-compatible API.
- **`thinkpad-p53`** — hosts the Raphael TTS pipeline (Piper voice `en_US-amy-medium`) deployed via `deploy_raphael_tts_ubuntu.yml`, handling text-to-speech requests.

### Statelessness

The node is designed to be **stateless**—all persistent state (chat threads) lives on a mounted path (`/mnt/raphael-state/`), and the application itself can be rebuilt from the Ansible playbook + pinned requirements at any time. This enables rapid redeployment or migration without data loss.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:12 AM EST.*
