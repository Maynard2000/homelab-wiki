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
| `httpx2` 2.17 + `aiohttp` 3.14 | Async HTTP client for upstream calls |
| `pydantic` 2.14 | Request/response schema validation |
| `python-dotenv` 1.2 | Environment variable loading |
| `ddgs` 9.16 | DuckDuckGo search integration |
| `lxml` 6.2 | HTML/XML parsing for tool results |
| `cryptography` 51.0 | VAPID key handling for push |
| `opentelemetry-api` 1.45 | Observability/tracing hooks |

## Deployment & Wiring

### Ansible Playbook: `deploy_ai_master.yml`

The entire control plane is provisioned via a single Ansible playbook targeting the `control` host group. Here's the step-by-step flow:

1. **System packages** — installs `python3-venv`, `python3-pip`, `git`, `ansible`, and `openssh-client` via apt.
2. **Python venv** — creates a virtual environment at `~/lab-runner/.venv`.
3. **Pinned dependencies** — copies `ai-master-requirements.txt` into the app directory and installs all packages into the venv.
4. **Systemd user unit** — deploys `raphael-web.service` to `~/.config/systemd/user/` with the following configuration:

```ini
ExecStart=~/lab-runner/.venv/bin/uvicorn web:app --host <node-ip> --port 8090
Restart=always
RestartSec=3
```

5. **State drop-in** — a `state.conf` override injects `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` and sets `TimeoutStopSec=3`.
6. **Linger** — enables `loginctl enable-linger` so the user-level systemd service survives reboots without an active login session.
7. **Enable & start** — reloads the user systemd daemon, enables `raphael-web.service`, and starts it immediately.

### Service Details

| Setting | Value |
|---------|-------|
| Unit name | `raphael-web.service` (user scope) |
| Listen address | `192.168.1.102:8090` |
| Working directory | `~/lab-runner` |
| App entrypoint | `web:app` (FastAPI ASGI) |
| State file | `/mnt/raphael-state/chat_threads.json` |
| Restart policy | Always, 3-second delay |

### Data Flow

- **Inbound**: Users hit `http://ai-master:8090` for the chat UI or OpenAI-compatible API endpoints.
- **Outbound (inference)**: Raphael routes completion requests to GPU worker nodes. For example, `z170n` runs llama.cpp on port `8080` serving `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` with a 24,576-token context window.
- **Outbound (TTS)**: The `thinkpad-p53` worker runs a Piper TTS pipeline (deployed via `deploy_raphael_tts_ubuntu.yml`) using the `en_US-amy-medium` voice model at `/opt/raphael-tts`.
- **Notifications**: Web Push payloads are sent to subscribed browsers using VAPID-signed messages.
- **State persistence**: Chat threads are serialized to a JSON file on `/mnt/raphael-state/`, keeping the node stateless—only the thread store needs to survive redeployment.

### Tool Execution Harness

Recent commits added significant orchestration intelligence:

- **4-zone KV cache architecture** — partitions context into four zones for efficient memory management during multi-turn conversations.
- **Thread lifecycle management** — tracks conversation state across sessions with proper creation, continuation, and archival.
- **Context-aware `create_tool` gate** — only exposes tool-creation capabilities when the conversation context warrants it, reducing hallucinated tool calls.
- **Parse/lint error cap** — the harness aborts after 2 consecutive tool parse or lint failures, preventing runaway retry loops.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:24 PM EST.*
