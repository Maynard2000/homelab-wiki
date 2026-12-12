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

**Key runtime details:**

- **Framework:** FastAPI 0.165.0 served by Uvicorn 0..55.0
- **Port:** `8090` (bound to the node's loopback/primary IP)
- **Working directory:** `~/lab-runner`
- **Python venv:** `~/lab-runner/.venv`
- **State store:** `/mnt/raphael-state/chat_threads.json` (injected via `THREADS_STORE_PATH` environment variable)
- **Restart policy:** `Restart=always`, `RestartSec=3`
- **Linger:** Enabled via `loginctl enable-linger` so the user service survives reboots without an interactive login

### Pinned Dependencies

The `ai-master-requirements.txt` file locks every Python package to an exact version. Notable dependencies include:

- **openai** (3.61.0) — client library for LLM API calls to worker nodes
- **httpx2 / httpcore2** — async HTTP client for inter-node communication
- **pywebpush + py-vapid** — Web Push notification delivery (VAPID protocol)
- **ddgs** — DuckDuckGo search integration for web lookups
- **cryptography** — TLS and secret handling
- **pydantic** (2.14.4) — request/response schema validation
- **PyYAML** — config and inventory parsing
- **opentelemetry-api** — observability/tracing hooks

### Recent Architectural Changes

Per recent commits:

- **4-Phase State Machine:** The harness was refactored into `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, giving Raphael a structured decision loop instead of ad-hoc tool dispatch.
- **Tool Safety Invariant:** A `TOOL SAFETY INVARIANT` was synced with `harness_policy.MUTATING_TOOLS` to prevent unsafe tool execution.
- **Watchdog Hardening:** Two-stage stall abort, ticket deduplication, max-sequence IDs, and secret redaction were added to the watchdog and ticket system.
- **RAG Sync:** `sync_rag` now includes OtterWiki, sends deleted document paths during incremental sync, and syncs Qdrant on every commit.

## How It's Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_ai_master.yml`) targets the `control` host group.
2. Installs base packages: `python3-venv`, `python3-pip`, `git`, `ansible`, `openssh-client`.
3. Creates a Python virtual environment at `~/lab-runner/.venv`.
4. Copies `ai-master-requirements.txt` and installs all pinned dependencies.
5. Writes the `raphael-web.service` systemd unit to `~/.config/systemd/user/`.
6. Adds a drop-in (`state.conf`) injecting `THREADS_STORE_PATH` and `TimeoutStopSec=3`.
7. Enables linger and starts the service.

### Data Flow

- **Inbound:** Users/devices hit `ai-master:8090` (FastAPI endpoints).
- **LLM Inference:** Raphael forwards prompts to `maynard-Z170N-Gaming-5:8080` (Tier-1) or `agx-orin` (Tier-2) via the OpenAI-compatible API.
- **RAG:** Queries hit Qdrant on `orin-nano` for retrieval-augmented generation context.
- **Notifications:** Web Push (VAPID) sends browser/mobile push notifications back to users.
- **State:** Chat threads persist to `/mnt/raphael-state/chat_threads.json` (NFS-mounted from `orin-nano`).

### Systemd Unit Summary

| Unit | Scope | Trigger |
|------|-------|---------|
| `raphael-web.service` | User | `default.target` (boot) |
| Drop-in: `state.conf` | User | Injects env vars |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | Raphael queries Qdrant for relevant context before sending prompts to LLMs, improving answer accuracy |
| **STT** | Speech-to-Text | Runs on `orin-nano`; converts voice input to text for Raphael |
| **TTS** | Text-to-Speech | Runs on `orin-nano`; converts Raphael responses to audio |
| **VAPID** | Voluntary Application Server Identification | Protocol used by `pywebpush` to authenticate push notifications to browsers |
| **NVMe** | Non-Volatile Memory Express | Fast storage protocol on ai-master's 238.5 GB SSD |
| **iGPU** | Integrated Graphics Processor | ai-master's Intel UHD 630—too weak for LLM inference, hence worker offload |
| **NFS** | Network File System | Mount protocol used to share `/mnt/raphael-state` from `orin-nano` |
| **LLM** | Large Language Model | The AI models (e.g., Qwen2.5-Coder-14B) that Raphael orchestrates |
| **API** | Application Programming Interface | The OpenAI-compatible endpoint exposed by

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:23 AM EST.*
