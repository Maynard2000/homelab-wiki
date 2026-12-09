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
| `httpx2` 2.17 + `aiohttp` 3.14 | Async HTTP client for API routing |
| `pydantic` 2.14 | Request/response schema validation |
| `python-dotenv` 1.2 | Environment variable loading |
| `lxml` 6.2 + `requests` 2.34 | HTML parsing & sync HTTP |
| `ddgs` 9.16 | DuckDuckGo search integration |
| `opentelemetry-api` 1.45 | Observability/tracing hooks |

## Deployment & Wiring

### Ansible Playbook: `deploy_ai_master.yml`

The entire control plane is provisioned via a single Ansible playbook targeting the `control` host group. Here's the step-by-step flow:

1. **System packages** — Installs `python3-venv`, `python3-pip`, `git`, `ansible`, and `openssh-client` via apt.
2. **Python venv** — Creates a virtual environment at `~/lab-runner/.venv`.
3. **Dependencies** — Copies the pinned `ai-master-requirements.txt` into `~/lab-runner/` and installs all packages into the venv.
4. **Systemd user unit** — Deploys `raphael-web.service` to `~/.config/systemd/user/` with a drop-in override for state configuration.
5. **Linger** — Enables `loginctl enable-linger` so the user-level systemd service survives reboots without an active login session.
6. **Start** — Reloads systemd, enables, and starts `raphael-web.service`.

### Service Configuration

The `raphael-web.service` unit runs:

```
ExecStart=~/lab-runner/.venv/bin/uvicorn web:app --host <node-ip> --port 8090
```

Key settings:

- **Port**: `8090` — Raphael's HTTP API endpoint
- **Restart policy**: `always` with 3-second backoff
- **State drop-in** (`state.conf`): Sets `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` and `TimeoutStopSec=3`
- **Working directory**: `~/lab-runner/`

### Data Flow

```
User Browser / API Client
        │
        ▼
  ai-master:8090 (Raphael/FastAPI)
        │
        ├──► LLM Inference ──► z170n:8080 (llama.cpp, Qwen2.5-Coder-14B, ctx 24576)
        │                     └── thinkpad-p53 (TTS via Piper)
        │
        ├──► Tool Execution (4-zone KV cache, 2-retry cap)
        │
        └──► Web Push Notifications (pywebpush)
```

### Downstream Worker: `z170n`

The primary inference worker runs **llama.cpp** with a GTX 1080 Ti:

- **Model**: `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (alias: `qwen2.5-coder-14b`)
- **Port**: `8080`
- **Context size**: 24,576 tokens
- **CUDA arch**: 61 (Pascal)
- **Directory**: `/home/maynard/ai-stack/llama.cpp`

### Downstream Worker: `thinkpad-p53` (TTS)

A secondary worker handles text-to-speech via **Piper TTS**:

- **Voice model**: `en_US-amy-medium`
- **Directory**: `/opt/raphael-tts` with Piper at `/opt/piper`
- **Dependencies**: `ffmpeg`, `yt-dlp`, `espeak-ng`

## Recent Changes

Recent commits have focused on:

- **4-zone KV cache architecture** with thread lifecycle and context-aware `create_tool` gating in the orchestrator
- **Tool error retry cap** at 2 consecutive parse/lint failures in the harness
- **Wiki guard improvements** — mobile table linter (max 4 columns), centralized path/markdown linting, and defensive tool JSON/Markdown parsing with error recovery

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:18 PM EST.*
