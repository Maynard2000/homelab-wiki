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

The core service is **Raphael**, a Python web application serving as the homelab's AI orchestration layer. It is deployed via the `deploy_ai_master.yml` Ansible playbook and runs as a **user-level systemd service** (`raphael-web.service`).

**Key runtime details:**

- **App directory:** `~/lab-runner`
- **Python venv:** `~/lab-runner/.venv`
- **Listen address:** `0.0.0.0:8090` (bound to the loopback IPv4 address)
- **State store:** `/mnt/raphael-state/chat_threads.json` (thread persistence)
- **Restart policy:** `Restart=always`, `RestartSec=3`
- **Linger enabled:** user systemd survives reboot without login

### Pinned Python Dependencies

The `ai-master-requirements.txt` file locks every dependency. Key packages include:

- **FastAPI 0.165.0** + **Uvicorn 0.55.0** — async web framework and ASGI server
- **OpenAI 3.61.0** — client library for LLM API calls
- **Pydantic 2.14.4** — data validation and settings management
- **PyWebPush 2.5.0** + **Py-VAPID 1.9.6** — Web Push notification delivery
- **HTTPX2 2.17.0** — async HTTP client for inter-node communication
- **DDGS 9.16.1** — DuckDuckGo search integration for tool use
- **Cryptography 51.0.1** — encryption for VAPID keys and secrets
- **OpenTelemetry API 1.45.2** — observability/tracing hooks

### Deployment Playbook (`deploy_ai_master.yml`)

The playbook targets the `control` host group and performs these steps in order:

1. **Install base packages** — `python3-venv`, `python3-pip`, `git`, `ansible`, `openssh-client`
2. **Create Python venv** at `~/lab-runner/.venv`
3. **Copy pinned requirements** and install all dependencies
4. **Deploy systemd unit** to `~/.config/systemd/user/raphael-web.service`
5. **Deploy state drop-in** (`state.conf`) setting `THREADS_STORE_PATH` and `TimeoutStopSec=3`
6. **Enable linger** so the user service starts on boot
7. **Reload and start** `raphael-web.service`

### Recent Architectural Changes

Recent commits reveal active hardening and refactoring:

- **4-Phase State Machine** — The harness was refactored into `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, providing structured tool-use safety
- **Tool Safety Invariant** — Synced with `harness_policy.MUTATING_TOOLS` to prevent unauthorized mutations
- **2-Stage Stall Abort** — Watchdog and ticket system hardened with deduplication, max-sequence IDs, and secret redaction
- **RAG Sync** — `sync_rag` now includes OtterWiki and sends deleted document paths during incremental syncs to Qdrant

## How It's Wired Together

```
[User / Browser]
       │
       ▼  :8090
┌──────────────────┐
│   ai-master      │  ← raphael-web.service (Uvicorn)
│   192.168.1.102  │
└────────┬─────────┘
         │ HTTP (OpenAI-compatible API)
         ├──────────────────────────┐
         ▼                          ▼
┌─────────────────┐      ┌──────────────────┐
│ orin-nano       │      │ maynard-Z170N    │
│ (RAG, STT/TTS)  │      │ (llama-server    │
│                 │      │  :8080, 1080 Ti) │
└─────────────────┘      └──────────────────┘
         │
         ▼
┌─────────────────┐
│ agx-orin        │
│ (deep reasoning │
│  llama-server)  │
└─────────────────┘
```

Raphael on `ai-master` receives user requests on port **8090**, routes them through its 4-phase state machine, and dispatches inference to GPU workers. The Tier-1 node (`maynard-Z170N-Gaming-5`) runs `llama-server` on port **8080** with a 24,576-token context window serving `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf`. RAG retrieval queries hit Qdrant on `orin-nano`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **API** | Application Programming Interface | Raphael exposes an OpenAI-compatible API so any client can interact with the cluster |
| **ASGI** | Asynchronous Server Gateway Interface | The Python standard Uvicorn implements, enabling async request handling |
| **CPU** | Central Processing Unit | The i5-8500T handles orchestration only—no inference |
| **GPU** | Graphics Processing Unit | Absent on ai-master; all LLM compute is offloaded to worker nodes |
| **HTTP** | HyperText Transfer Protocol | Communication protocol between Raphael and worker

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:11 PM EST.*
