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
- **Tool execution harness** (with retry logic capped at 2 consecutive parse/lint errors)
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

## Deployment Architecture

The node is provisioned via the `deploy_ai_master.yml` Ansible playbook targeting the `control` host group.

### Directory Layout

- **App root:** `~/lab-runner/`
- **Virtual environment:** `~/lab-runner/.venv/`
- **State store:** `/mnt/raphael-state/chat_threads.json`

### Systemd Service

The app runs as a **user-level systemd service** (`raphael-web.service`) with linger enabled so it survives reboots without a login session.

- **Unit file:** `~/.config/systemd/user/raphael-web.service`
- **Drop-in:** `~/.config/systemd/user/raphael-web.service.d/state.conf`
- **ExecStart:** `uvicorn web:app --host <node-ip> --port 8090`
- **Restart policy:** Always, with 3-second delay
- **Environment:** `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json`

### Port Summary

| Service | Port | Protocol |
|---------|------|----------|
| Raphael Web UI / API | 8090 | HTTP |

## Data Flow

1. **User → Raphael (port 8090):** Browser hits the FastAPI app for chat, tool invocations, or notification management.
2. **Raphael → Worker Nodes:** Inference requests are routed via OpenAI-compatible API calls to GPU nodes (e.g., `z170n` on port 8080 running llama.cpp with Qwen2.5-Coder-14B).
3. **Raphael → Web Push:** Notification state is managed via VAPID keys; the `pywebpush` library delivers push payloads to subscribed browsers.
4. **State Persistence:** Chat threads serialize to `/mnt/raphael-state/chat_threads.json`—a simple JSON file on local NVMe, keeping the control plane stateless in memory but durable on disk.

## Related Worker Nodes

| Node | Role |
|------|------|
| `z170n` | GPU inference (llama.cpp, GTX 1080 Ti, port 8080) |
| `thinkpad-p53` | TTS pipeline (Piper voice synthesis) |

The AI Master itself performs no GPU compute—it's purely orchestration, routing, and state management for the distributed AI stack.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:22 AM EST.*
