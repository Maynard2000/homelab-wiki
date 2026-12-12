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
- **Linger enabled:** `loginctl enable-linger` ensures the user systemd service survives reboots without an active login session

### Pinned Python Dependencies

The `ai-master-requirements.txt` file locks every dependency to an exact version. Key packages include:

- **FastAPI 0.165.0** + **Uvicorn 0.55.0** — async web framework and ASGI server
- **OpenAI 3.61.0** — client library for LLM API calls (used to reach worker nodes)
- **PyWebPush 2.5.0** + **py-vapid 1.9.6** — Web Push notification delivery
- **httpx2 2.17.0** — async HTTP client for inter-node communication
- **Pydantic 2.14.4** — data validation and serialization
- **ddgs 9.16.1** — DuckDuckGo search integration
- **cryptography 51.0.1** — encryption primitives
- **python-dotenv 1.2.4** — environment variable loading from `.env` files

### Recent Architectural Changes (from Git)

Recent commits reveal active hardening and refactoring:

- **4-Phase State Machine:** The harness was refactored into a `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` state machine, making tool execution deterministic and auditable.
- **Tool Safety Invariant:** A `TOOL SAFETY INVARIANT` was synced with `harness_policy.MUTATING_TOOLS` to prevent unsafe operations.
- **Watchdog Hardening:** A 2-stage stall abort mechanism was added, along with ticket deduplication, max-sequence IDs, and secret redaction.
- **RAG Sync:** `sync_rag` now includes OtterWiki, sends deleted document paths during incremental sync, and syncs Qdrant on every commit.

## How It's Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_ai_master.yml`) targets the `control` host group.
2. Installs base packages: `python3-venv`, `python3-pip`, `git`, `ansible`, `openssh-client`.
3. Creates a Python virtual environment at `~/lab-runner/.venv`.
4. Copies pinned `requirements.txt` and installs all dependencies via `pip`.
5. Deploys `raphael-web.service` as a **user systemd unit** at `~/.config/systemd/user/`.
6. Adds a **drop-in override** (`state.conf`) that sets `THREADS_STORE_PATH` and `TimeoutStopSec=3`.
7. Enables **linger** so the service starts at boot without login.
8. Reloads systemd and starts the service.

### Data Flow

- **Inbound:** Users hit `ai-master:8090` (FastAPI endpoints).
- **Outbound to workers:** Raphael uses the OpenAI-compatible client to send inference requests to `llama-server` instances on GPU nodes (e.g., port 8080 on `maynard-Z170N-Gaming-5`).
- **RAG queries:** Raphael calls `orin-nano` for vector search via Qdrant, incorporating OtterWiki and synced documents.
- **Notifications:** Web Push messages are delivered to subscribed browsers via PyWebPush.
- **State persistence:** Chat threads are written to `/mnt/raphael-state/chat_threads.json` (NFS-mounted from `orin-nano`), keeping the control plane stateless across redeploys.

### Port Summary

| Service | Port | Protocol |
|---------|------|----------|
| Raphael Web (FastAPI) | 8090 | HTTP/HTTPS |
| llama-server (remote) | 8080 | HTTP (OpenAI-compat) |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | Raphael queries Qdrant on `orin-nano` to ground LLM responses in homelab documentation before generating answers. |
| **ASGI** | Asynchronous Server Gateway Interface | The Python standard Uvicorn implements; allows FastAPI to handle many concurrent requests without blocking. |
| **NVMe** | Non-Volatile Memory Express | The fast SSD protocol in ai-master's storage; ensures quick app startup and state reads. |
| **STT/TTS** | Speech-to-Text / Text-to-Speech | Services on `orin-nano` that handle voice input/output; Raphael orchestrates them as part of the sensory pipeline. |
| **NFS** | Network File System | Protocol used to mount `/mnt/raphael-state` from `orin-nano`, keeping chat

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:48 AM EST.*
