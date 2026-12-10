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
- **Dynamic LLM node routing** with mode-aware Auto routing and dedicated Profile/Machines tabs

### Key Python Dependencies

| Package | Purpose |
|---------|---------|
| `fastapi` 0.165 + `uvicorn` 0.55 | Async web framework & ASGI server |
| `openai` 3.61 | Client library for LLM API calls |
| `pywebpush` 2.5 + `py-vapid` 1.9 | Web Push notification delivery |
| `httpx2` 2.17 + `aiohttp` 3.14 | Async HTTP client for node routing |
| `pydantic` 2.14 | Request/response schema validation |
| `python-dotenv` 1.2 | Environment variable loading |
| `ddgs` 9.16 | DuckDuckGo search integration |
| `lxml` 6.2 | HTML/XML parsing for tool results |
| `opentelemetry-api` 1.45 | Observability instrumentation |

## Deployment & Wiring

### Ansible Playbook: `deploy_ai_master.yml`

The control plane is provisioned via an Ansible playbook targeting the `control` host group. The playbook performs these steps in order:

1. **System packages** — installs `python3-venv`, `python3-pip`, `git`, `ansible`, and `openssh-client` via apt.
2. **Python venv** — creates a virtual environment at `~/lab-runner/.venv`.
3. **Pinned dependencies** — copies `ai-master-requirements.txt` into the app directory and installs all packages into the venv.
4. **Systemd user unit** — deploys `raphael-web.service` to `~/.config/systemd/user/`.
5. **State drop-in** — adds `state.conf` setting `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` and `TimeoutStopSec=3`.
6. **Linger** — enables `loginctl enable-linger` so the user service survives reboots without an active login session.
7. **Enable & start** — reloads user systemd, enables the unit, and starts it immediately.

### Service Configuration

The `raphael-web.service` unit runs:

```
uvicorn web:app --host <node-ip> --port 8090
```

- **Working directory:** `~/lab-runner`
- **Restart policy:** `always` with 3-second delay
- **Environment:** `PYTHONUNBUFFERED=1`, `THREADS_STORE_PATH` set via drop-in

### Data Flow

```
Browser/PWA → :8090 (Uvicorn) → Raphael FastAPI app
  ├─ Chat threads → /mnt/raphael-state/chat_threads.json
  ├─ LLM inference → z170n :8080 (llama.cpp, Qwen2.5-Coder-14B)
  ├─ TTS pipeline → thinkpad-p53 (Piper, en_US-amy-medium)
  ├─ Web Push → pywebpush → browser push subscriptions
  └─ Tool harness → 4-zone KV cache → context-aware execution
```

### Downstream Worker Nodes

| Node | Role |
|------|------|
| `z170n` | GPU inference (llama.cpp + GTX 1080 Ti, port 8080) |
| `thinkpad-p53` | TTS server (Piper voice pipeline) |

The `z170n` node runs `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` with a 24,576-token context window, built from source with CUDA architecture 61. The `thinkpad-p53` runs a Piper TTS server deployed via `deploy_raphael_tts_ubuntu.yml` using the `en_US-amy-medium` voice model, with `ffmpeg` and `yt-dlp` installed for audio processing.

### Port Summary

- **8090** — Raphael FastAPI control plane (Uvicorn on `ai-master`)
- **8080** — llama.cpp inference server (on `z170n`)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:49 PM EST.*
