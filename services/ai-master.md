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
- **Code audit indexer** and hardware-agnostic `scan_source_directories` tools
- **Intelligent task routing**: heavy tasks routed to `agx-orin` with 65K context; audit/scan tasks routed to 65K context with capped tool output; policy questions skip tools entirely

### Key Python Dependencies

| Package | Purpose |
|---------|---------|
| `fastapi` 0.165 + `uvicorn` 0.55 | Async web framework & ASGI server |
| `openai` 3.61 | OpenAI-compatible client for LLM routing |
| `httpx2` 2.17 / `aiohttp` 3.14 | Async HTTP for downstream API calls |
| `pywebpush` 2.5 + `py-vapid` 1.9 | Web Push notification delivery |
| `pydantic` 2.14 | Request/response schema validation |
| `ddgs` 9.16 / `lxml` 6.2 | DuckDuckGo search & HTML parsing for tools |
| `requests` 2.34 | Synchronous HTTP for tool execution |
| `python-dotenv` 1.2 | Environment variable loading |
| `PyYAML` 6.0 | YAML config parsing |
| `cryptography` 51.0 | VAPID key handling for push |

## Deployment & Wiring

### Ansible Playbook: `deploy_ai_master.yml`

The entire control plane is provisioned via a single Ansible playbook targeting the `control` host group:

1. **System packages** — installs `python3-venv`, `python3-pip`, `git`, `ansible`, `openssh-client`
2. **Python venv** — creates `~/lab-runner/.venv` and installs pinned dependencies from `ai-master-requirements.txt`
3. **Systemd user unit** — deploys `raphael-web.service` to `~/.config/systemd/user/`
4. **State drop-in** — adds `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` via `state.conf`
5. **Linger** — enables `loginctl enable-linger` so the user service survives reboots without login
6. **Enable & start** — `systemctl --user enable raphael-web.service`

### Service Details

- **Unit**: `raphael-web.service` (user-scoped systemd)
- **ExecStart**: `~/lab-runner/.venv/bin/uvicorn web:app --host <loopback-ip> --port 8090`
- **Port**: `8090`
- **Restart policy**: `always` with 3-second delay
- **Environment**: `PYTHONUNBUFFERED=1`, `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json`

### Data Flow

```
Browser → :8090 (Uvicorn) → Raphael FastAPI
                                ├── Chat threads → /mnt/raphael-state/chat_threads.json
                                ├── LLM inference → z170n :8080 (llama.cpp, Qwen2.5-Coder-14B, 24K ctx)
                                ├── Heavy tasks → agx-orin (65K ctx)
                                ├── Tool execution → local subprocess / HTTP
                                └── Web Push → pywebpush → browser VAPID subscription
```

### Downstream Inference: `z170n`

The primary GPU worker runs **llama.cpp** on a GTX 1080 Ti:

- **Model**: `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (alias `qwen2.5-coder-14b`)
- **Port**: `8080`
- **Context size**: 24,576 tokens
- **CUDA arch**: 61 (Pascal)
- **Stack directory**: `/home/maynard/ai-stack/`

### Profile Registration

In `profile_infra.yaml`, `ai-master` is registered with:

- **Roles**: `control-plane`, `ansible-orchestrator`
- **Service**: `raphael-web` on port `8090`, state `enabled` and `running`
- **Accelerator**: `none` (confirms no local GPU inference)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:27 AM EST.*
