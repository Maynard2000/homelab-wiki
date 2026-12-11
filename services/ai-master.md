# AI Master Node

## Overview

The **AI Master Node** (`ai-master` / `192.168.1.102`) is the **stateless control plane** for the homelab's AI stack. It hosts **Raphael**—a FastAPI/Uvicorn web application that orchestrates LLM inference, tool execution, and Web Push notifications across the cluster. It runs on a compact Lenovo ThinkCentre with an Intel i5-8500T (6 cores, no discrete GPU), delegating all heavy compute to dedicated GPU workers.

## Hardware Profile

| Component | Detail |
|-----------|--------|
| Node | `ai-master` (`192.168.1.102`) |
| Model | Lenovo ThinkCentre 10T8S2BC00 |
| CPU | Intel i5-8500T @ 2.10 GHz (6C/6T) |
| Memory | 16 GB DDR4-2666 (1 of 2 slots populated) |
| Storage | 238.5 GB NVMe (Lenovo 2280S) |
| Network | eno1 @ 1000 Mb/s (Intel I219-V) |
| GPU | None (Intel UHD 630 iGPU only) |

No discrete GPU means all LLM inference is offloaded to worker nodes such as `maynard-Z170N-Gaming-5` (GTX 1080 Ti, Tier-1 Fast Tactician) or `agx-orin` (Tier-2 Deep Strategist).

## Cluster Role

Per `ARCHITECTURE.md`, the homelab assigns each node a role slot. The AI Master Node is the **Control Plane**:

| Node / Role | Hostname | Primary Responsibilities |
|-------------|----------|--------------------------|
| Control Plane | `ai-master` (`192.168.1.102`) | Raphael web app, Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Fast triage router, STT/TTS, Qdrant + RAG, OtterWiki, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) |
| Tier-2 Deep Strategist | `agx-orin` | High-context deep reasoning, Qdrant/RAG mirror |

## What's Installed & Configured

### Raphael Control Plane (FastAPI Web App)

The core service is **Raphael**, a Python web application serving as the homelab's AI orchestration layer. It provides:

- **Chat interface** with persistent thread storage (`/mnt/raphael-state/chat_threads.json`)
- **Tool execution harness** with a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE)
- **Retry logic** capped at 2 consecutive tool parse/lint errors before aborting
- **Web Push notifications** via `pywebpush` + `py-vapid`
- **OpenAI-compatible API routing** to downstream inference nodes
- **Dynamic LLM node routing** with mode-aware Auto routing
- **Autonomous root-cause service ticket engine** with ticket dedup and max-seq IDs
- **2-stage stall abort watchdog** for hung tool executions
- **Tool Safety Invariant** synced with `harness_policy.MUTATING_TOOLS` to prevent unauthorized mutations
- **Incremental RAG sync** that sends deleted document paths and includes OtterWiki content

### Key Python Dependencies

From `ai-master-requirements.txt` (pinned versions):

| Package | Purpose |
|---------|---------|
| `fastapi` + `uvicorn` | Web framework + ASGI server |
| `openai` | OpenAI-compatible client for routing to GPU workers |
| `pywebpush` + `py-vapid` | Browser push notification delivery |
| `httpx2` / `aiohttp` | Async HTTP for inter-node communication |
| `pydantic` | Request/response schema validation |
| `ddgs` | DuckDuckGo search integration |
| `lxml` | HTML parsing for web scraping tools |
| `opentelemetry-api` | Observability / distributed tracing hooks |
| `cryptography` | Encryption primitives (VAPID keys, etc.) |

## Deployment & Wiring

### Ansible Playbook: `deploy_ai_master.yml`

The entire control plane is provisioned via a single Ansible playbook targeting the `control` host group. Here's the deployment flow:

1. **Install base packages** — `python3-venv`, `python3-pip`, `git`, `ansible`, `openssh-client`
2. **Create Python venv** at `~/lab-runner/.venv`
3. **Copy pinned `requirements.txt`** and install all dependencies into the venv
4. **Deploy systemd user unit** (`raphael-web.service`) that runs:
   ```
   uvicorn web:app --host <loopback-ip> --port 8090
   ```
5. **Deploy state drop-in** (`state.conf`) setting `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` and `TimeoutStopSec=3`
6. **Enable linger** (`loginctl enable-linger`) so the user systemd service survives reboots without an active login session
7. **Reload + enable** the service

### Service Details

| Setting | Value |
|---------|-------|
| Unit name | `raphael-web.service` (user scope) |
| Listen address | Loopback IP, port `8090` |
| Working directory | `~/lab-runner` |
| Restart policy | `always`, 3-second delay |
| State file | `/mnt/raphael-state/chat_threads.json` |

### Data Flow

```
User Browser
    │
    ▼
ai-master:8090 (Raphael / Uvicorn)
    │
    ├──► orin-nano (RAG search, STT/TTS, triage routing)
    ├──► maynard-Z170N:8080 (Tier-1 inference, Qwen2.5-Coder-14B)
    └──► agx-orin (Tier-2 deep reasoning)
```

Raphael receives user requests, decides which inference tier to route to based on task complexity, dispatches tool calls through its 4-phase state machine, and pushes results back via HTTP responses or Web Push notifications.

### RAG Integration

Recent commits show the RAG pipeline is actively maintained:

- `sync_rag` now sends **deleted document paths** during incremental syncs (preventing stale knowledge)
- **OtterWiki** content is included in `sync_rag` and synced to Qdrant on every commit
- `rag_search` stays inline when verified lessons match (avoiding unnecessary round-trips)

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | Raphael queries a vector DB (Qdrant) to ground LLM responses in homelab-specific knowledge before generating answers. |
| **API** | Application Programming Interface | Raphael exposes an OpenAI-compatible API so any client can use the cluster's inference power. |
| **ASGI** | Asynchronous Server Gateway Interface | The Python standard that lets Uvicorn serve FastAPI apps with async/await concurrency. |
| **VAPID** | Voluntary Application Server Identification | Keys used to authenticate Web Push notifications sent from Raphael to browsers. |
| **NVMe** | Non-Volatile Memory Express | Fast SSD protocol; the AI Master's 238 GB NVMe drive ensures quick I/O for state and logs. |
| **iGPU** | Integrated Graphics Processing Unit | The Intel UHD 630 built into the CPU—useless for LLM inference, hence the need for GPU workers. |
| **STT** | Speech-to-Text | Hosted on `orin-nano`; converts voice input to text for Raphael's

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:35 AM EST.*
