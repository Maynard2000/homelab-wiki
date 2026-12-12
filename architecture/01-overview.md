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
| `sandbox` (`192.168.1.99`) | Raspberry Pi 4B, no GPU | 3.7 GB | Isolated Testing |
| `appliance` (`192.168.1.167`) | Raspberry Pi 4B, no GPU | 7.6 GB | Utility / Edge |
| `worker-01` (`192.168.1.196`) | Raspberry Pi 4B, no GPU | 3.7 GB | Edge Worker |

---

## The 3-Tier Inference Architecture

Each tier runs a dedicated `llama-server` instance serving a specific model class. The control plane on `ai-master` routes requests via `router_triage.py` based on query complexity.

### Tier-0 — Sensory & Memory (`orin-nano`)

- **Router/Triage model** — `Qwen2.5-3B-Instruct-Q4_K_M.gguf` on port **8085**. A small, fast model that classifies incoming queries and decides which tier should handle them.
- **STT (Speech-to-Text)** — Whisper-based transcription service on port **8001**.
- **TTS (Text-to-Speech)** — Speech synthesis service on port **8880**.
- **Mapper** — Knowledge-mapping service on port **8003** for wiki/graph construction.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

- **Model**: `qwen2.5-coder-7b` served via `llama-server` on port **8080**.
- **Hardware**: GTX 1080 Ti with dedicated VRAM (11 GB), running bare-metal (no Docker).
- **Purpose**: High-speed code generation, routine queries, and tactical execution. The discrete GPU provides fast token throughput without competing with system RAM.

### Tier-2 — Deep Strategist (`agx-orin`)

- **Model**: `Qwen4-35B-A3B-UD-IQ4_XS` (a 35B Mixture-of-Experts model, quantized to IQ4_XS) served via `llama-server` on port **8080**.
- **Qdrant** vector database on port **6333** — stores embeddings for semantic search.
- **Raphael-RAG** service on port **8002** — the retrieval-augmented generation pipeline that queries Qdrant and injects relevant context into prompts.
- **Hardware**: Jetson AGX Orin with 30 GB unified memory, accommodating the large 35B model.

---

## Control Plane (`ai-master`)

The `ai-master` node runs the **Raphael runner** — a Python/FastAPI application that:

1. **Receives requests** via a web interface or API.
2. **Routes** through `router_triage.py` to the appropriate tier.
3. **Manages state** with a 4-phase state machine: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`.
4. **Enforces tool safety** via `harness_policy.MUTATING_TOOLS` — a tool-safety invariant that gates destructive operations.
5. **Syncs RAG** — `sync_rag` pushes document changes to Qdrant on every commit, including deleted document paths for incremental updates.

Key config values from `config.py`:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1` (Tier-0 triage)
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1` (Tier-1 fast)
- `ORIN_LLM_URL` → `http://192.168.1.128:8080/v1` (Tier-2 deep)
- `RAG_URL` → `http://192.168.1.128:8002` (RAG pipeline)
- `STT_URL` → `http://192.168.1.116:8001/v1/audio/transcriptions`
- `TTS_URL` → `http://192.168.1.116:8880/v1/audio/speech`

---

## IaC & Deployment

All services are declared in `~/homelab-iac/profile_infra.yaml` with a three-state model:

- **Defined** — operator-authored intent (authoritative).
- **Detected** — machine-observed reality (read-only, refreshed by discovery).
- **Future** — planned work (excluded from drift calculations).

Each node's services list both `defined` and `detected` states. Drift is computed as the diff between defined and detected. Currently all nodes report **drift: none**.

Services are managed as **systemd units** (e.g., `qdrant.service`, `llama-server.service`, `raphael-rag.service`) on Ubuntu/Jetson nodes, or **openrc** on Alpine-based Raspberry Pi nodes.

---

## Data Flow Summary

1. **User query** arrives at `ai-master` control plane.
2. **Triage** (`orin-nano:8085`) classifies complexity

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:51 AM EST.*
