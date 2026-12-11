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

| Node / Role | Hostname | Primary Responsibilities |
|-------------|----------|--------------------------|
| Control Plane | `ai-master` (`192.168.1.102`) | Raphael web app, Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Fast triage router, STT/TTS, Qdrant + RAG, OtterWiki, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) |
| Tier-2 Deep Strategist | `agx-orin` | High-context deep reasoning, Qdrant/RAG mirror |

## What's Installed & Configured

### Raphael Control Plane (FastAPI Web App)

The core service is **Raphael**, a Python web application serving as the homelab's AI orchestration layer. It runs via **Uvicorn** (ASGI server) on **port 8090**, bound to the node's LAN address.

**Key Python dependencies** (from `ai-master-requirements.txt`):

- **FastAPI 0.165.0** + **Starlette 1.10.0** — async web framework and routing
- **Uvicorn 0.55.0** — ASGI server hosting the app
- **OpenAI 3.61.0** — client library for LLM inference calls to worker nodes
- **Pydantic 2.14.4** — data validation and settings management
- **PyWebPush 2.5.0** + **py-vapid 1.9.6** — Web Push notification delivery
- **httpx2 2.17.0** — async HTTP client for inter-node communication
- **ddgs 9.16.1** — DuckDuckGo search integration for tool use
- **cryptography 51.0.1** — encryption for VAPID keys and secure comms
- **OpenTelemetry API 1.45.2** — observability/tracing hooks
- **python-dotenv 1.2.4** — environment variable loading from `.env` files

### Recent Architectural Additions (from Git history)

- **4-Phase State Machine** — The harness was refactored into a `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` pipeline, making tool execution deterministic and auditable.
- **Tool Safety Invariant** — A policy layer (`harness_policy.MUTATING_TOOLS`) enforces which tools can mutate state, synced with prompt-level safety instructions.
- **2-Stage Stall Abort & Watchdog** — The watchdog system now uses a two-stage abort for stalled requests, with ticket deduplication, max-sequence IDs, and secret redaction in logs.
- **Incremental RAG Sync** — `sync_rag` now sends deleted document paths for incremental updates, includes OtterWiki in sync scope, and syncs Qdrant on every commit.

## Deployment & Wiring

### Ansible Playbook (`deploy_ai_master.yml`)

The node is provisioned via an Ansible playbook targeting the `control` host group. Here's the deployment flow:

1. **Base packages** — Installs `python3-venv`, `python3-pip`, `git`, `ansible`, and `openssh-client` via apt.
2. **Python venv** — Creates a virtual environment at `~/lab-runner/.venv`.
3. **Pinned dependencies** — Copies `ai-master-requirements.txt` into the app directory and installs all packages into the venv.
4. **Systemd user unit** — Deploys `raphael-web.service` to `~/.config/systemd/user/` with these settings:
   - **ExecStart**: `~/lab-runner/.venv/bin/uvicorn web:app --host <LAN_IP> --port 8090`
   - **Restart policy**: `always` with 3-second delay
   - **Environment**: `PYTHONUNBUFFERED=1`
5. **State drop-in** — A systemd drop-in (`state.conf`) sets `THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json` and `TimeoutStopSec=3`.
6. **Linger** — Enables `loginctl enable-linger` so the user systemd service survives reboots without an active login session.
7. **Enable & start** — Reloads user systemd daemon, enables and starts `raphael-web.service`.

### Data Flow Summary

- **Inbound**: HTTP requests arrive on port **8090** (FastAPI/Uvicorn).
- **Outbound to workers**: Raphael calls `llama-server` on `maynard-Z170N-Gaming-5` (port **8080**, model: `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf`, context: 24576 tokens) and `agx-orin` for inference.
- **RAG integration**: Raphael syncs with Qdrant vector database on `orin-nano` for retrieval-augmented generation, including OtterWiki content.
- **State persistence**: Chat threads stored at `/mnt/raphael-state/chat_threads.json` (NFS-mounted from `orin-nano`).
- **Notifications**: Web Push via VAPID keys for mobile/desktop alerts.

### Port Map

| Service | Port | Protocol |
|---------|------|----------|
| Raphael Web (Uvicorn) | 8090 | HTTP |
| llama-server (remote, z170n) | 8080 | HTTP |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **ASGI** | Asynchronous Server Gateway Interface | Python standard for async web servers; Uvicorn implements it to serve FastAPI apps efficiently |
| **CPU** | Central Processing Unit | The i5-8500T handles orchestration logic but lacks GPU power for inference |
| **GPU** | Graphics Processing Unit | Absent on this node; all LLM compute is delegated to GPU-equipped workers |
| **HTTP** | HyperText Transfer Protocol | The protocol Raphael uses to receive requests and call worker APIs |
| **IaC** | Infrastructure

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:25 PM EST.*
