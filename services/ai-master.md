# AI Master Node

## Overview

The **AI Master Node** (`ai-master` / `192.168.1.102`) is the **stateless control plane** for the homelab's AI stack. It hosts **Raphael**—a FastAPI/Uvicorn web application that orchestrates LLM inference, tool execution, and Web Push notifications across the cluster. It runs on a compact Lenovo ThinkCentre with an Intel i5-8500T (6 cores, no discrete GPU), delegating all heavy compute to dedicated GPU workers.

## Hardware Profile

| Component | Detail |
|-----------|--------|
| Node | `ai-master` (`192.168.1.102`) |
| Model | Lenovo ThinkCentre 10T8S2BC00 |
| CPU | Intel i5-8500T @ 2.10 GHz (6C/6T, max 3.5 GHz) |
| Memory | 16 GB DDR4-2666 (1 of 2 slots populated, SK Hynix) |
| Storage | 238.5 GB NVMe (Lenovo 2280S) |
| Network | eno1 @ 1000 Mb/s (Intel I219-V) |
| GPU | None (Intel UHD 630 iGPU only) |

No discrete GPU means all LLM inference is offloaded to worker nodes such as `maynard-Z170N-Gaming-5` (GTX 1080 Ti, Tier-1 Fast Tactician) or `agx-orin` (Tier-2 Deep Strategist).

## Cluster Role

Per `ARCHITECTURE.md`, the homelab assigns each node a role slot. The AI Master Node is the **Control Plane**:

| Node / Role | Hostname (`IP`) | Primary Responsibilities |
|-------------|------------------|--------------------------|
| Control Plane | `ai-master` (`192.168.1.102`) | Raphael web app, Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Fast triage router, STT/TTS, Qdrant + RAG, OtterWiki, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) |
| Tier-2 Deep Strategist | `agx-orin` | High-context deep reasoning, Qdrant/RAG mirror |

## What's Installed & Configured

### Raphael Control Plane (FastAPI Web App)

The core service is **Raphael**, a Python web application serving as the brain of the homelab. It is deployed via the `deploy_ai_master.yml` Ansible playbook and runs as a **user-level systemd service** (`raphael-web.service`).

**Key runtime details:**

- **App directory:** `~/lab-runner`
- **Python venv:** `~/lab-runner/.venv`
- **Listen address:** `0.0.0.0:8090` (bound to the node's loopback/primary IP)
- **State store:** `/mnt/raphael-state/chat_threads.json` (injected via `THREADS_STORE_PATH` environment variable through a systemd drop-in at `~/.config/systemd/user/raphael-web.service.d/state.conf`)
- **Restart policy:** `Restart=always`, `RestartSec=3`, `TimeoutStopSec=3`

### Pinned Python Dependencies

The `ai-master-requirements.txt` file locks every dependency to an exact version. Key packages include:

- **fastapi** (0.165.0) + **uvicorn** (0.55.0) — async web framework and ASGI server
- **openai** (3.61.0) — client library for LLM API calls (used to reach worker inference endpoints)
- **pywebpush** (2.5.0) + **py-vapid** (1.9.6) — Web Push notification delivery
- **httpx2** (2.17.0) / **aiohttp** (3.14.5) — async HTTP for tool calls and worker communication
- **pydantic** (2.14.4) — request/response schema validation
- **ddgs** (9.16.1) — DuckDuckGo search integration for tool use
- **cryptography** (51.0.1) — VAPID key handling for push notifications
- **opentelemetry-api** (1.45.2) — observability/tracing hooks

### Recent Architectural Changes (from Git)

Recent commits reveal an evolving harness architecture:

- **4-Phase State Machine:** The harness was refactored into `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, giving Raphael structured decision-making instead of monolithic prompt loops.
- **Tool Safety Invariant:** A `TOOL SAFETY INVARIANT` was synced with `harness_policy.MUTATING_TOOLS`, ensuring destructive tools are gated.
- **2-Stage Stall Abort + Ticket Dedup:** The watchdog now uses a two-stage abort mechanism, with ticket deduplication, max-sequence IDs, and secret redaction for safety.
- **RAG Sync:** `sync_rag` now includes OtterWiki, sends deleted document paths during incremental sync, and syncs Qdrant on every commit.

## How It's Deployed & Wired Together

### Deployment Flow (Ansible)

The `deploy_ai_master.yml` playbook executes these steps in order:

1. **Install base packages** — `python3-venv`, `python3-pip`, `git`, `ansible`, `openssh-client`
2. **Create Python venv** at `~/lab-runner/.venv`
3. **Copy pinned requirements** from the IaC repo to the app directory
4. **Install dependencies** into the venv via `pip`
5. **Deploy systemd unit** — writes `raphael-web.service` to `~/.config/systemd/user/`
6. **Deploy state drop-in** — injects `THREADS_STORE_PATH` and `TimeoutStopSec`
7. **Enable linger** — `loginctl enable-linger` so the user service survives reboots without a login session
8. **Reload & start** — `daemon_reload`, enable, and start the service

### Data Flow

```
User → Web Push / Browser → ai-master:8090 (Raphael)
                              │
                              ├─→ PLAN phase: triage via orin-nano router
                              ├─→ EXECUTE phase: tool calls (search, file ops)
                              ├─→ Inference: HTTP → maynard-Z170N:8080 (llama-server)
                              │                    or agx-orin (deep reasoning)
                              ├─→ RAG: query Qdrant on orin-nano
                              └─→ UPDATE_STATE: persist threads to /mnt/raphael-state/
```

### Port Summary

| Service | Port | Protocol |
|---------|------|----------|
| Raphael web (FastAPI) | 8090 | HTTP/WS |
| llama-server (remote, z170n) | 8080 | HTTP |

### Systemd Unit Details

The `raphael-web.service` runs as a **user unit** (not system-level), which means:

- It executes under the deploying user's UID
- `loginctl enable-linger` ensures it starts at boot without requiring login
- Working directory is `~/lab-runner`
- `PYTHONUNBUFFERED=1` ensures logs stream immediately to journald

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | Raphael queries Qdrant vector DB to ground LLM responses in homelab documentation before answering |
| **ASGI** | Async Server Gateway Interface | The Python spec that Uvicorn implements to serve FastAPI apps asynchronously |
| **VAPID** |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:08 PM EST.*
