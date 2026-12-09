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
| `httpx2` 2.17 / `aiohttp` 3.14 | Async HTTP for inter-node comms |
| `pydantic` 2.14 | Request/response schema validation |
| `ddgs` 9.16 | DuckDuckGo search integration |
| `lxml` 6.2 | HTML/XML parsing for tool results |
| `opentelemetry-api` 1.45 | Observability / tracing hooks |

All versions are pinned in `ai-master-requirements.txt` and installed into an isolated Python venv.

## Deployment & Wiring

### Ansible Playbook: `deploy_ai_master.yml`

The node is provisioned via an Ansible playbook targeting the `control` host group. The playbook performs these steps in order:

1. **System packages** — installs `python3-venv`, `python3-pip`, `git`, `ansible`, `openssh-client`
2. **Python venv** — creates `~/lab-runner/.venv`
3. **Dependencies** — copies `ai-master-requirements.txt` into `~/lab-runner/` and pip-installs all pinned packages
4. **Systemd unit** — deploys a user-level systemd service at `~/.config/systemd/user/raphael-web.service`
5. **State drop-in** — adds `~/.config/systemd/user/raphael-web.service.d/state.conf` with the `THREADS_STORE_PATH` environment variable
6. **Linger** — enables `loginctl enable-linger` so the user service survives reboots without an active login session
7. **Start** — reloads user systemd, enables and starts `raphael-web.service`

### Service Configuration

The `raphael-web.service` unit runs:

```
ExecStart=<venv>/bin/uvicorn web:app --host <node-ip> --port 8090
```

Key details:

- **Port:** `8090` — all inbound API traffic hits this port
- **Restart policy:** `always` with a 3-second delay
- **Working directory:** `~/lab-runner`
- **Environment:** `PYTHONUNBUFFERED=1` for real-time log streaming
- **State path:** `/mnt/raphael-state/chat_threads.json` (injected via drop-in)
- **Shutdown timeout:** 3 seconds (`TimeoutStopSec=3`)

### Data Flow

```
User Browser ──▶ ai-master:8090 (Raphael/FastAPI)
                      │
                      ├──▶ z170n:8080 (llama.cpp, Qwen2.5-Coder-14B, GTX 1080 Ti)
                      ├──▶ thinkpad-p53 (TTS/Piper, en_US-amy-medium voice)
                      └──▶ Web Push (pywebpush → browser subscriptions)
```

- **Inference requests** are routed via the `openai` client library to worker nodes exposing OpenAI-compatible endpoints.
- **TTS requests** go to the Raphael TTS pipeline deployed on `thinkpad-p53` via `deploy_raphael_tts_ubuntu.yml`.
- **Chat threads** persist to a JSON file on local NVMe, making the node stateless in compute but stateful in conversation history.

### Downstream Worker: `z170n`

The primary inference worker runs **llama.cpp** compiled for CUDA architecture 61 (Pascal), serving `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` on port `8080` with a 24,576-token context window. Models are stored at `/home/maynard/ai-stack/models/`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:59 AM EST.*
