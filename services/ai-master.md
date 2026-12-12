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

The core service is **Raphael**, a Python web application serving as the brain of the homelab AI stack. It is deployed via the `deploy_ai_master.yml` Ansible playbook and runs as a **user-level systemd service** (`raphael-web.service`).

**Key deployment details:**

- **App directory:** `~/lab-runner`
- **Python venv:** `~/lab-runner/.venv`
- **Listen address:** `0.0.0.0:8090` (bound to the node's loopback/primary IP)
- **State store:** `/mnt/raphael-state/chat_threads.json` (injected via `THREADS_STORE_PATH` environment variable)
- **Restart policy:** `Restart=always`, `RestartSec=3`
- **Linger enabled:** `loginctl enable-linger` ensures the user systemd service survives reboots without an active login session

### Python Dependencies (Pinned)

The `ai-master-requirements.txt` pins all dependencies. Key packages include:

- **fastapi** (0.165.0) + **uvicorn** (0.55.0) — async web framework and ASGI server
- **openai** (3.61.0) — client library for LLM API calls to worker nodes
- **pywebpush** (2.5.0) + **py-vapid** (1.9.6) — Web Push notification delivery
- **httpx2** (2.17.0) — async HTTP client for inter-node communication
- **pydantic** (2.14.4) — data validation and settings management
- **cryptography** (51.0.1) — encryption for VAPID keys and secrets
- **ddgs** (9.16.1) — DuckDuckGo search integration for tool use
- **opentelemetry-api** (1.45.2) — observability/tracing hooks

### Recent Architectural Changes

Recent commits reveal significant evolution:

- **4-Phase State Machine:** The harness was refactored into `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, providing structured tool-use orchestration.
- **Tool Safety Invariant:** A `TOOL SAFETY INVARIANT` was synced with `harness_policy.MUTATING_TOOLS` to prevent destructive operations without confirmation.
- **Watchdog Hardening:** 2-stage stall abort, ticket deduplication, max-sequence IDs, and secret redaction were added for robustness.
- **RAG Sync:** `sync_rag` now includes OtterWiki and sends deleted document paths during incremental syncs, keeping the vector store current.

## How It's Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_ai_master.yml`) targets the `control` host group.
2. Installs base packages (`python3-venv`, `git`, `ansible`, `openssh-client`).
3. Creates a Python venv at `~/lab-runner/.venv`.
4. Copies pinned `requirements.txt` and installs dependencies.
5. Deploys `raphael-web.service` as a **user systemd unit** at `~/.config/systemd/user/`.
6. Adds a drop-in (`state.conf`) injecting `THREADS_STORE_PATH`.
7. Enables linger and starts the service.

### Network & Ports

- **Port 8090** — Raphael FastAPI/Uvicorn endpoint (inbound requests, health checks, tool dispatch)
- **Outbound** — HTTP calls to `llama-server` on worker nodes (e.g., port 8080 on `maynard-Z170N-Gaming-5`)
- **Outbound** — Qdrant vector DB queries on `orin-nano` for RAG retrieval

### Data Flow

```
User Request → ai-master:8090 (Raphael)
  → PLAN phase: decide tool/model
  → VALIDATE: safety checks, tool allowlist
  → EXECUTE: call llama-server on GPU worker OR run tool
  → UPDATE_STATE: persist thread, send Web Push
```

The control plane is **stateless** by design—chat threads are persisted to a JSON file on `/mnt/raphael-state/`, making the node easily reproducible from IaC.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **IaC** | Infrastructure as Code | The entire node is reproducible via Ansible playbooks in `homelab-iac` |
| **RAG** | Retrieval-Augmented Generation | Raphael queries Qdrant on `orin-nano` to ground LLM responses in homelab docs |
| **ASGI** | Asynchronous Server Gateway Interface | Uvicorn serves FastAPI using this async Python standard |
| **STT/TTS** | Speech-to-Text / Text-to-Speech | Services on `orin-nano` that Raphael can invoke for voice interactions |
| **VAPID** | Voluntary Application Server Identification | Keys used by `pywebpush` to authenticate push notifications to browsers |
| **NVMe** | Non-Volatile Memory Express | Fast storage protocol; the node's 238.5 GB SSD uses this for low-latency I/O |
| **LLM** | Large Language Model | The AI models (e.g., Qwen2.5-Coder-14B) that Raphael orchestrates on GPU workers |
| **KV-cache** | Key-Value Cache | GPU memory structure for transformer

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:03 PM EST.*
