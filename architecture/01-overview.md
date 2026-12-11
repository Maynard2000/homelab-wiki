# Homelab Goals & 3-Tier Architecture — Deep Dive

## Overview

**Raphael** is a self-hosted, asymmetric, 3-tier AI homelab assistant and Infrastructure-as-Code orchestrator. Rather than running a single monolithic LLM on one machine, Raphael separates **control-plane orchestration**, **sensory/memory I/O**, **fast tactical execution**, and **deep architectural reasoning** across dedicated local hardware nodes. The entire stack runs 100% locally on the LAN and over Tailscale HTTPS—no cloud dependencies for inference, transcription, or semantic search.

The architecture promotes five core principles:

- **Zero memory & bandwidth contention** — heavy reasoning models, fast coding models, and real-time voice/embedding pipelines never compete for the same RAM or GPU memory.
- **Clean control plane** — the orchestrator runs only lightweight Python/FastAPI routing, tool registries, and state management; never heavy model weights or vector databases.
- **Reproducible IaC** — all worker services are provisioned declaratively via Ansible playbooks (`~/homelab-iac`) and inspected/committed to Git before execution.
- **Right-sized inference speed vs. depth** — everyday queries execute at high token rates on dedicated discrete VRAM, while complex planning escalates to a 35B reasoning model.
- **Local-first privacy & resilience** — voice transcription, speech synthesis, semantic RAG search, and LLM inference all remain on-premises.

---

## Node Roles & Hardware Topology

| Node (`hostname` (`IP`)) | Hardware | RAM | Role |
|:---|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | i5-8500T, no GPU | 15 GB | Control Plane |
| `orin-nano` (`192.168.1.116`) | Jetson Orin NX, Orin GPU | 15.3 GB | Tier-0: Sensory & Memory |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K, GTX 1080 Ti | 15.1 GB | Tier-1: Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin, Orin GPU | 30 GB | Tier-2: Deep Strategist |
| `pihole` (`192.168.1.2`) | Raspberry Pi 4B, no GPU | 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | Raspberry Pi 4B, no GPU | 3.7 GB | Experimentation |
| `appliance` (`192.168.1.167`) | Raspberry Pi 4B, no GPU | 7.6 GB | Utility / Edge |
| `worker-01` (`192.168.1.196`) | Raspberry Pi 4B, no GPU | 3.7 GB | Edge Worker |

---

## The Three Inference Tiers

### Tier-0 — Sensory & Memory (`orin-nano`)

The Orin Nano handles all **non-LLM I/O**: speech-to-text (STT), text-to-speech (TTS), semantic search (RAG), wiki serving, and the router triage model. It runs a small 3B-parameter model (`Qwen2.5-3B-Instruct-Q4_K_M.gguf`) for fast routing decisions.

**Services on `orin-nano` (`192.168.1.116`):**

- **STT** — port `8001` (`/v1/audio/transcriptions`)
- **TTS** — port `8880` (`/v1/audio/speech`)
- **Router/Triage** — port `8085` (`/v1`)
- **Mapper** — port `8003`
- **Wiki** — served from this host

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

The GTX 1080 Ti node runs a dedicated `llama-server` on port `8080` with `qwen2.5-coder-7b`. This tier handles everyday coding tasks, quick edits, and tactical queries that need speed over depth. It runs bare-metal (no Docker) for maximum GPU throughput.

### Tier-2 — Deep Strategist (`agx-orin`)

The AGX Orin with 30 GB unified memory runs the heavyweight reasoning model `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080`. This is the "think hard" tier—escalated to for complex planning, multi-step reasoning, and architectural decisions. It also hosts:

- **Qdrant** vector DB — port `6333` (`qdrant.service`)
- **Raphael-RAG** — port `8002` (`raphael-rag.service`)
- **llama-server** — port `8080` (`llama-server.service`)

---

## Control Plane (`ai-master`)

The `ai-master` (`192.168.1.102`) runs **no model weights**. It hosts the Raphael runner—a Python/FastAPI application that:

1. Receives user requests (web UI, CLI, or voice).
2. Routes through a **4-phase state machine**: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`.
3. Dispatches inference to the appropriate tier via `router_triage.py`.
4. Manages tool registries, ticket deduplication, and secret redaction.
5. Syncs RAG indexes (`sync_rag`) on every commit, including OtterWiki content.

Key configuration lives in `config.py`, which reads environment variables and `.env` to resolve all endpoint URLs. The runner references `inventory.json` and `profile_infra.yaml` for node discovery and drift detection.

---

## How It's Wired Together

### Data Flow

1. **User input** arrives at `ai-master` (web or voice).
2. **Router triage** on `orin-nano:8085` classifies the request (simple vs. complex).
3. **Simple queries** → `maynard-Z170N:8080` (fast coder model).
4. **Complex queries** → `agx-orin:8080` (35B reasoning model).
5. **RAG context** is fetched from `agx-orin:8002` (Qdrant + raphael-rag).
6. **Voice I/O** transcribes/synthesizes on `orin-nano` (ports 8001/8880).

### Deployment & IaC

- All services are declared in `profile_infra.yaml` with `defined` (intent), `detected` (observed), and `future` (planned) states.
- Ansible playbooks in `~/homelab-iac` provision systemd units (`qdrant.service`, `llama-server.service`, `raphael-rag.service`).
- `inventory.json` is the machine-observed source of truth, refreshed by discovery.
- Drift is calculated as the diff between `defined` and `detected` states.

### Recent Hardening (from commits)

- **2-stage stall abort** in the watchdog prevents runaway inference loops.
- **Ticket dedup + max-seq IDs** ensure idempotent task tracking.
- **Secret redaction** strips credentials from logs and wiki output.
- **Incremental `sync_rag`** sends deleted document paths to keep Qdrant in sync.
- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| T

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:34 AM EST.*
