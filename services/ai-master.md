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
- **Listen address:** `0.0.0.0:8090` (bound to the node's loopback address via `web_host`)
- **State store:** `/mnt/raphael-state/chat_threads.json` (injected via `THREADS_STORE_PATH` environment variable)
- **Restart policy:** `Restart=always`, `RestartSec=3`
- **Linger:** Enabled via `loginctl enable-linger` so the user service survives reboots without an active login session

### Pinned Python Dependencies

The `ai-master-requirements.txt` file locks every dependency to an exact version. Key packages include:

- **FastAPI 0.165.0** + **Uvicorn 0.55.0** — async web framework and ASGI server
- **OpenAI 3.61.0** — client library for LLM API calls (used to reach worker nodes)
- **PyWebPush 2.5.0** + **Py-VAPID 1.9.6** — Web Push notification delivery
- **HTTPX2 2.17.0** — async HTTP client for inter-node communication
- **Cryptography 51.0.1** — VAPID key handling and encryption
- **Pydantic 2.14.4** — request/response schema validation
- **DDGS 9.16.1** — DuckDuckGo search integration for tool use
- **OpenTelemetry API 1.45.2** — observability/tracing hooks

### Recent Architectural Changes (from Git)

Recent commits reveal active hardening and refactoring:

- **4-Phase State Machine:** The harness was refactored into `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, giving Raphael a structured decision loop instead of ad-hoc tool dispatch.
- **Tool Safety Invariant:** A `TOOL SAFETY INVARIANT` was synced with `harness_policy.MUTATING_TOOLS`, ensuring destructive operations are gated.
- **Watchdog Hardening:** A 2-stage stall abort mechanism was added, along with ticket deduplication, max-sequence IDs, and secret redaction in logs.
- **RAG Sync:** `sync_rag` now includes OtterWiki and sends deleted document paths during incremental syncs, keeping the vector store consistent.

## How It's Deployed & Wired Together

### Deployment Flow

1. **Ansible playbook** (`deploy_ai_master.yml`) targets the `control` host group.
2. Installs base packages: `python3-venv`, `python3-pip`, `git`, `ansible`, `openssh-client`.
3. Creates a Python virtual environment at `~/lab-runner/.venv`.
4. Copies `ai-master-requirements.txt` and runs `pip install` with pinned versions.
5. Writes the `raphael-web.service` systemd unit to `~/.config/systemd/user/`.
6. Adds a drop-in override (`state.conf`) injecting `THREADS_STORE_PATH`.
7. Enables linger and starts the service.

### Data Flow

- **Inbound:** Users/devices hit `ai-master:8090` via HTTP (FastAPI routes).
- **LLM Inference:** Raphael forwards prompts to `maynard-Z170N-Gaming-5:8080` (Tier-1) or `agx-orin` (Tier-2) via the OpenAI-compatible API exposed by `llama-server`.
- **RAG Queries:** Raphael calls `orin-nano` for vector search against Qdrant, which indexes documentation and OtterWiki content.
- **Notifications:** Web Push payloads are sent to subscribed browsers using VAPID keys managed by the cryptography library.
- **State Persistence:** Chat threads are serialized to `/mnt/raphael-state/chat_threads.json` (NFS-mounted from `orin-nano`), keeping the control plane stateless across restarts.

### Systemd Unit Summary

| Field | Value |
|-------|-------|
| Unit name | `raphael-web.service` (user scope) |
| ExecStart | `.venv/bin/uvicorn web:app --host <ip> --port 8090` |
| WorkingDirectory | `~/lab-runner` |
| Environment | `PYTHONUNBUFFERED=1`, `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` |
| TimeoutStopSec | 3 |
| WantedBy | `default.target` |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | Raphael queries Qdrant on `orin-nano` to ground LLM responses in homelab documentation before generating answers. |
| **STT** | Speech-to-Text | Runs on `orin-nano`; converts voice input to text before Raphael processes it. |
| **TTS** | Text-to-Speech | Runs on `orin-nano`; converts Raphael's responses back to audio for voice interfaces. |
| **ASGI** | Asynchronous Server Gateway Interface | The Python spec that Uvic

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:55 PM EST.*
