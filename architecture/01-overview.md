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

| Node (`hostname` / `IP`) | Hardware | RAM | Role |
|:---|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | i5-8500T, no GPU | 15 GB | Control Plane |
| `orin-nano` (`192.168.1.116`) | Jetson Orin NX, Orin GPU | 15.3 GB | Tier-0: Sensory & Memory |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K, GTX 1080 Ti | 15.1 GB | Tier-1: Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin, Orin GPU | 30 GB | Tier-2: Deep Strategist |
| `pihole` (`192.168.1.2`) | RPi 4B v1.1, no GPU | 3.7 GB | DNS / Pi-hole |
| `sandbox` (`192.168.1.99`) | RPi 4B v1.5, no GPU | 3.7 GB | Immutable Sandbox |
| `appliance` (`192.168.1.167`) | RPi 4B v1.5, no GPU | 7.6 GB | Appliance Node |
| `worker-01` (`192.168.1.196`) | RPi 4B v1.1, no GPU | 3.7 GB | Edge Worker |

---

## What Each Tier Does

### Control Plane — `ai-master` (`192.168.1.102`)

- **OS:** Ubuntu 26.04.1 LTS · **Init:** systemd · **Docker:** yes
- Runs the Raphael orchestrator: Python/FastAPI routing, tool registries, state management, and ticket engine.
- Hosts PXE boot services on port `8081`.
- No model weights or vector DBs live here—pure orchestration.

### Tier-0: Sensory & Memory — `orin-nano` (`192.168.1.116`)

- **OS:** Ubuntu 22.04.5 LTS · **Init:** systemd · **Docker:** yes
- **Router** on port `8085` — request dispatch and model routing.
- **STT (Speech-to-Text)** on port `8001` — voice transcription endpoint (`/v1/audio/transcriptions`).
- **TTS (Text-to-Speech)** on port `8880` — speech synthesis endpoint (`/v1/audio/speech`).
- **Mapper** on port `8003` — semantic mapping and entity resolution.
- **Wiki host** — serves the knowledge wiki by default.

### Tier-1: Fast Tactician — `maynard-Z170N-Gaming-5` (`192.168.1.103`)

- **OS:** Ubuntu 26.04.1 LTS · **Init:** systemd · **Docker:** no (bare-metal)
- Runs `llama-server` on port `8080` with model **qwen2.5-coder-7b**.
- Handles everyday queries, tool loops, and fast code generation at high token rates on the GTX 1080 Ti's discrete VRAM.

### Tier-2: Deep Strategist — `agx-orin` (`192.168.1.128`)

- **OS:** Ubuntu 22.04.5 LTS · **Init:** systemd · **Docker:** yes
- **llama-server** on port `8080` — model **Qwen4-35B-A3B-UD-IQ4_XS** (multi-part GGUF).
- **Qdrant** vector DB on port `6333` (`qdrant.service`).
- **Raphael-RAG** on port `8002` (`raphael-rag.service`) — semantic retrieval-augmented generation API.
- Future: vision-inference and ML-offload roles planned.

---

## How It's Wired Together

### Service Endpoints (from `config.py`)

| Service | Endpoint |
|:---|:---|
| Tier-1 LLM (fast) | `http://192.168.1.103:8080/v1` |
| Tier-2 LLM (deep) | `http://192.168.1.128:8080/v1` |
| Router | `http://192.168.1.116:8085/v1` |
| STT | `http://192.168.1.116:8001/v1/audio/transcriptions` |
| TTS | `http://192.168.1.116:8880/v1/audio/speech` |
| RAG | `http://192.168.1.128:8002` |
| Vision | `http://192.168.1.128:8082/v1/chat/completions` |
| Mapper | `http://192.168.1.116:8003` |

### Data Flow

1. **User request** hits the orchestrator on `ai-master`.
2. The orchestrator consults the **router** (`orin-nano:8085`) to select the right model tier.
3. Simple queries route to **Tier-1** (`maynard:8080`) for fast inference; complex planning escalates to **Tier-2** (`agx-orin:8080`).
4. Voice input flows through **STT** (`orin-nano:8001`); responses can be spoken via **TTS** (`orin-nano:8880`).
5. Knowledge retrieval hits **RAG** (`agx-orin:8002`), which queries **Qdrant** (`agx-orin:6333`) for semantic search.
6. All infrastructure is

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:27 AM EST.*
