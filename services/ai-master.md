# AI Master Node

## Overview

The **AI Master Node** (`ai-master` / `192.168.1.102`) is the **stateless control plane** for the homelab's AI stack. It hosts **Raphael**—a FastAPI/Uvicorn web application that orchestrates LLM inference, tool execution, and Web Push notifications across the cluster. It runs on a compact Lenovo ThinkCentre with an Intel i5-8500T (6 cores, no discrete GPU), delegating all heavy compute to dedicated GPU workers.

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

No discrete GPU means all LLM inference is offloaded to worker nodes such as `z170n` (GTX 1080 Ti, Tier-1 Fast Tactician) or `agx-orin` (Tier-2 Deep Strategist).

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
- **Secret redaction** in logs and ticket output
- **Tool Safety Invariant** synced with `harness_policy.MUTATING_TOOLS`

### Key Python Dependencies (Pinned)

| Package | Version | Purpose |
|---------|---------|---------|
| `fastapi` | 0.165.0 | Async web framework |
| `uvicorn` | 0.55.0 | ASGI server |
| `openai` | 3.61.0 | LLM API client |
| `httpx2` | 2.17.0 | HTTP client for inference calls |
| `pywebpush` | 2.5.0 | Web Push notifications |
| `py-vapid` | 1.9.6 | VAPID key management |
| `pydantic` | 2.14.4 | Data validation |
| `cryptography` | 51.0.1 | Encryption primitives |
| `ddgs` | 9.16.1 | DuckDuckGo search |
| `lxml` | 6.2.1 | HTML/XML parsing |

### RAG Integration

Raphael syncs knowledge into the cluster's **Qdrant** vector database via `sync_rag`, which runs on every commit. It includes **OtterWiki** as a source and sends deleted document paths during incremental sync to keep the vector store consistent.

## How It's Deployed & Wired Together

### Ansible Playbook: `deploy_ai_master.yml`

The node is provisioned via an Ansible playbook targeting the `control` host group. The deployment sequence:

1. **Install base packages** — `python3-venv`, `python3-pip`, `git`, `ansible`, `openssh-client`
2. **Create Python venv** at `~/lab-runner/.venv`
3. **Copy pinned `requirements.txt`** and install all dependencies into the venv
4. **Deploy systemd user unit** (`raphael-web.service`)
5. **Deploy state drop-in** (`raphael-web.service.d/state.conf`)
6. **Enable linger** so the user service survives reboots without login
7. **Reload & start** the service

### Systemd Unit: `raphael-web.service`

```ini
[Unit]
Description=Raphael Control Plane (FastAPI / Uvicorn)
After=network-online.target

[Service]
Type=simple
WorkingDirectory=~/lab-runner
ExecStart=~/lab-runner/.venv/bin/uvicorn web:app --host <node-ip> --port 8090
Restart=always
RestartSec=3
Environment=PYTHONUNBUFFERED=1
Environment=THREADS_STORE_PATH=/mnt/raphael-state/chat_threads.json
TimeoutStopSec=3
```

Key details:
- **Port 8090** — Raphael listens on this port for all inbound HTTP traffic
- **User-scoped systemd** — runs under the user account with `loginctl enable-linger`
- **Auto-restart** — `Restart=always` with 3-second backoff ensures resilience
- **State path** — chat threads persist to `/mnt/raphael-state/chat_threads.json`

### Data Flow Architecture

```
User Browser / API Client
        │
        ▼
  ai-master:8090 (Raphael / Uvicorn)
        │
        ├──► z170n:8080 (llama-server, Qwen2.5-Coder-14B, ctx=24576)
        ├──► agx-orin (llama-server, deep reasoning)
        ├──► orin-nano (Qdrant RAG, STT/TTS, raphael-router)
        └──► Web Push (pywebpush → browser)
```

- **Inference requests** are routed via the OpenAI-compatible client to GPU workers
- **RAG queries** hit `orin-nano`'s Qdrant instance for vector similarity search
- **Triage routing** is handled by `raphael-router` on `orin-nano` for fast classification
- **Notifications** are pushed directly to subscribed browsers via Web Push protocol

### Cluster Role Summary

| Node / Role | Hostname | Primary Responsibilities |
|-------------|----------|--------------------------|
| Control Plane | `ai-master` (`192.168.1.102`) | Raphael orchestration, Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Triage router, STT/TTS, Qdrant, OtterWiki, NFS |
| Tier-1 Fast Tactician | `z170n` | Bare-metal GPU inference (llama-server) |
| Tier-2 Deep Strategist | `agx-orin` | High-context deep reasoning, Qdrant mirror |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **API** | Application Programming Interface | Raphael exposes an OpenAI-compatible API so any client can query it |
| **ASGI** | Asynchronous Server Gateway Interface | The Python standard that Uvicorn implements for FastAPI |
| **CPU** | Central Processing Unit | The i5-8500T handles orchestration only—no heavy compute |
| **GPU** | Graphics Processing Unit | Absent on ai-master; all inference is offloaded to GPU workers |
| **HTTP** | HyperText Transfer Protocol | Transport layer for all API and inference traffic |
| **IaC** | Infrastructure as Code | Ansible playbooks (`deploy_ai_master.yml`) make the node reproducible

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:06 AM EST.*
