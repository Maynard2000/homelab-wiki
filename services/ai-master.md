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

No discrete GPU means all LLM inference is offloaded to worker nodes such as `maynard-Z170N-Gaming-5` (GTX 1080 Ti, Tier-1 Fast Tactician) or `agx-orin` (Tier-2 Deep Strategist).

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
- **RAG knowledge sync** (`sync_rag`) including OtterWiki and incremental deleted-document path tracking
- **Tool Safety Invariant** synced with `harness_policy.MUTATING_TOOLS`

### Key Python Dependencies (Pinned)

From `ai-master-requirements.txt`:

- **FastAPI 0.165.0** + **Uvicorn 0.55.0** — async web framework and ASGI server
- **OpenAI 3.61.0** — client library for LLM API calls
- **Pydantic 2.14.4** — data validation and settings
- **PyWebPush 2.5.0** + **Py-VAPID 1.9.6** — browser push notification delivery
- **HTTPX2 2.17.0** — async HTTP client for downstream node communication
- **DDGS 9.16.1** — DuckDuckGo search integration
- **Cryptography 51.0.1** — VAPID key handling and TLS
- **LXML 6.2.1** — HTML/XML parsing for web content extraction

## How It's Deployed & Wired Together

### Ansible Deployment (`deploy_ai_master.yml`)

The node is provisioned via an Ansible playbook targeting the `control` host group:

1. **Base packages** — installs `python3-venv`, `python3-pip`, `git`, `ansible`, `openssh-client`
2. **Virtual environment** — creates `~/lab-runner/.venv`
3. **Dependencies** — copies pinned `requirements.txt` and installs into the venv
4. **Systemd unit** — deploys a **user-level** systemd service (`raphael-web.service`)
5. **State drop-in** — adds `THREADS_STORE_PATH` environment variable and `TimeoutStopSec=3`
6. **Linger** — enables `loginctl enable-linger` so the user service survives reboots without login

### Service Configuration

| Setting | Value |
|---------|-------|
| Service unit | `raphael-web.service` (user scope) |
| ExecStart | `uvicorn web:app --host <loopback> --port 8090` |
| Working directory | `~/lab-runner` |
| Restart policy | `always`, 3-second delay |
| State path | `/mnt/raphael-state/chat_threads.json` |
| Port | **8090** |

### Data Flow Architecture

```
User Browser / API Client
        │
        ▼
  ai-master:8090 (Raphael / Uvicorn)
        │
        ├──► OpenAI-compatible routing ──► maynard-Z170N-Gaming-5:8080 (Tier-1, llama-server)
        │                              ──► agx-orin (Tier-2, llama-server)
        │
        ├──► RAG search ──► orin-nano (Qdrant + raphael-rag)
        │
        ├──► Web Push ──► Browser (VAPID-signed notifications)
        │
        └──► Tool execution ──► Cluster nodes (Ansible/SSH)
```

### Cluster Role Summary

| Node / Role | Hostname | Primary Responsibilities |
|-------------|----------|--------------------------|
| Control Plane | `ai-master` (`192.168.1.102`) | Raphael web app, Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Fast triage router, STT/TTS, Qdrant, OtterWiki, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (llama-server, port 8080) |
| Tier-2 Deep Strategist | `agx-orin` | High-context deep reasoning, Qdrant/RAG mirror |

### Recent Hardening & Refactors

- **4-phase state machine** extracted into the harness: PLAN → VALIDATE → EXECUTE → UPDATE_STATE
- **2-stage stall abort watchdog** prevents hung tool executions from blocking indefinitely
- **Ticket dedup + max-seq IDs** ensure the service ticket engine doesn't create duplicate alerts
- **Secret redaction** strips credentials from logs and ticket bodies
- **Tool Safety Invariant** synced with `harness_policy.MUTATING_TOOLS` to prevent unauthorized mutations
- **RAG sync** now includes OtterWiki and sends deleted document paths during incremental sync

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **API** | Application Programming Interface | Raphael exposes an OpenAI-compatible API so any client can route LLM requests through it |
| **ASGI** | Asynchronous Server Gateway Interface | Uvicorn serves Raphael as an ASGI app, enabling async request handling |
| **CPU** | Central Processing Unit | The i5-8500T handles orchestration only—no inference |
| **DDR4** | Double Data Rate 4 SDRAM | Memory type; 16 GB is sufficient for stateless orchestration |
| **GPU** | Graphics Processing Unit | Absent on this node; all GPU work is offloaded to workers |
| **HTTPX** | HTTP client (async extension of HTTP) | Used for non-blocking calls to downstream inference nodes |
| **IaC** | Infrastructure as Code | Ansible playbooks (`deploy_ai_master.yml`) define the entire node setup declaratively |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:51 AM EST.*
