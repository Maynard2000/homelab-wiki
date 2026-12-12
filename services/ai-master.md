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
- **State store:** `/mnt/raphael-state/chat_threads.json` (injected via `THREADS_STORE_PATH` environment variable)
- **Restart policy:** `Restart=always`, `RestartSec=3`
- **Linger:** Enabled via `loginctl enable-linger` so the user service survives reboots without an active login session

### Python Dependencies (Pinned)

The `ai-master-requirements.txt` file pins all dependencies. Key packages include:

- **FastAPI 0.165.0** + **Uvicorn 0.55.0** — async web framework and ASGI server
- **OpenAI 3.61.0** — client library for LLM API calls (used to reach worker inference endpoints)
- **PyWebPush 2.5.0** + **py-vapid 1.9.6** — Web Push notification delivery
- **httpx2 / httpcore2** — async HTTP client for inter-node communication
- **Pydantic 2.14.4** — data validation and settings management
- **ddgs 9.16.1** — DuckDuckGo search integration for tool use
- **cryptography 51.0.1** — encryption primitives (Web Push VAPID keys, secrets)
- **lxml 6.2.1** — XML/HTML parsing for web scraping tools

### Recent Architectural Changes

Recent commits reveal significant evolution:

- **4-Phase State Machine:** The harness was refactored into `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, enforcing structured tool-use discipline.
- **Tool Safety Invariant:** A `TOOL SAFETY INVARIANT` was synced with `harness_policy.MUTATING_TOOLS` to prevent destructive operations without confirmation.
- **Watchdog Hardening:** Two-stage stall abort, ticket deduplication, max-sequence IDs, and secret redaction were added to the watchdog/ticket system.
- **RAG Sync:** `sync_rag` now includes OtterWiki, sends deleted document paths during incremental sync, and keeps `rag_search` inline when verified lessons match.

## How It's Deployed & Wired Together

### Deployment Flow (Ansible)

The `deploy_ai_master.yml` playbook executes these steps in order:

1. **Install base packages** — `python3-venv`, `python3-pip`, `git`, `ansible`, `openssh-client`
2. **Create Python venv** at `~/lab-runner/.venv`
3. **Copy pinned requirements** and install all dependencies into the venv
4. **Deploy systemd unit** to `~/.config/systemd/user/raphael-web.service`
5. **Deploy state drop-in** (`state.conf`) setting `THREADS_STORE_PATH` and `TimeoutStopSec=3`
6. **Enable linger** so the service persists across reboots
7. **Reload + enable + start** the service

### Data Flow Architecture

```
User Browser ──(HTTPS)──▶ ai-master:8090 (Raphael/FastAPI)
                              │
                              ├──▶ maynard-Z170N-Gaming-5:8080 (llama-server, Tier-1)
                              ├──▶ agx-orin (llama-server, Tier-2)
                              ├──▶ orin-nano (Qdrant/RAG, STT/TTS)
                              └──▶ Web Push (browser notifications)
```

- **Inbound:** User requests hit port 8090 on `ai-master`. FastAPI routes them through the 4-phase state machine.
- **Outbound (inference):** Raphael calls worker nodes' `llama-server` endpoints (e.g., port 8080 on `maynard-Z170N-Gaming-5` with 24576-token context).
- **Outbound (RAG):** Queries are sent to `orin-nano`'s Qdrant vector database for retrieval-augmented generation.
- **Outbound (notifications):** PyWebPush delivers browser push notifications using VAPID keys.
- **State:** Chat threads persist to `/mnt/raphael-state/chat_threads.json` (NFS-mounted from `orin-nano`).

### Systemd Unit Details

The `raphael-web.service` runs as a **user service** (not system-level), which means:

- It executes under the logged-in user's UID
- `loginctl enable-linger` ensures it starts at boot without requiring login
- The unit depends on `network-online.target` to avoid race conditions at startup
- `PYTHONUNBUFFERED=1` ensures logs appear immediately in journalctl

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | Raphael queries Qdrant on `orin-nano` to ground LLM responses in homelab documentation before generating answers |
| **STT** | Speech-to

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:38 AM EST.*
