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
- **Autonomous root-cause service ticket engine** and homepage Mailbox tab
- **Agent mutation confirmation gate** with Brainstorm profile context
- **180-second background hang-watchdog** wired into task heartbeats and the ticket engine
- **Verified `reset_sandbox` tool** for immutable overlayroot resets, gated behind the mutation confirmation fence

### Key Python Dependencies (Pinned)

| Package | Version | Purpose |
|---------|---------|---------|
| fastapi | 0.165.0 | Web framework |
| uvicorn | 0.55.0 | ASGI server |
| openai | 3.61.0 | LLM API client |
| pywebpush | 2.5.0 | Web Push delivery |
| py-vapid | 1.9.6 | VAPID key management |
| httpx2 | 2.17.0 | Async HTTP client |
| pydantic | 2.14.4 | Data validation |
| ddgs | 9.16.1 | DuckDuckGo search |
| lxml | 6.2.1 | HTML/XML parsing |
| cryptography | 51.0.1 | Crypto primitives |

Full pinned list lives in `ai-master-requirements.txt`.

## How It's Deployed & Wired Together

### Deployment via Ansible

The playbook `deploy_ai_master.yml` bootstraps the node from scratch:

1. **System packages** — installs `python3-venv`, `python3-pip`, `git`, `ansible`, `openssh-client` via apt.
2. **Python venv** — creates a virtual environment at `~/lab-runner/.venv`.
3. **Dependencies** — copies `ai-master-requirements.txt` into the app directory and installs all pinned packages into the venv.
4. **Systemd unit** — deploys a **user-level** systemd service (`raphael-web.service`) that runs:
   ```
   uvicorn web:app --host <node-ip> --port 8090
   ```
5. **State drop-in** — a `state.conf` override injects `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` and sets `TimeoutStopSec=3`.
6. **Linger** — enables `loginctl enable-linger` so the user service survives reboots without an active login session.
7. **Enable & start** — reloads user systemd, enables `raphael-web.service`, and starts it immediately.

### Service Details

| Setting | Value |
|---------|-------|
| Unit name | `raphael-web.service` (user scope) |
| Listen address | `192.168.1.102:8090` |
| Working directory | `~/lab-runner` |
| Restart policy | `always` (3s delay) |
| State file | `/mnt/raphael-state/chat_threads.json` |

### Data Flow

- **Inbound**: Browser clients hit port **8090** for the chat UI and API endpoints.
- **Outbound (LLM)**: Raphael routes inference requests via the OpenAI-compatible client to GPU workers—e.g., `z170n` on port **8080** running llama.cpp with Qwen2.5-Coder-14B (24K context).
- **Outbound (TTS)**: Text-to-speech requests go to a Piper TTS server deployed on `thinkpad-p53` via `deploy_raphael_tts_ubuntu.yml` (voice model: `en_US-amy-medium`).
- **Notifications**: Web Push payloads are sent to subscribed browsers using VAPID-signed messages.
- **Tool execution**: The harness can invoke shell commands, create files, and reset sandboxes—all gated behind the mutation confirmation fence with syntax-retry hardening.

### Recent Changes (from Git)

- `reset_sandbox` added to the mutating-tools confirmation gate and now verifies boot timestamp changes against the `homelab-iac` inventory.
- `create_tool` fence/think stripping and syntax retry logic hardened.
- `pi4-worker-01` renamed to `worker-01` across telemetry, triage, and inventory.
- 180-second hang-watchdog wired into task heartbeats and the ticket engine.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:30 AM EST.*
