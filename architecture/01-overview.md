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
| `worker-01` (`192.168.1.196`) | Raspberry Pi 4B, no GPU | 3.7 GB | General Worker |

---

## The Three Inference Tiers

### Tier-0 — Sensory & Memory (`orin-nano`)

The Orin Nano handles all **non-LLM I/O**: speech-to-text (STT), text-to-speech (TTS), the wiki mapper, and the router triage endpoint. It runs a lightweight 3B model for quick classification tasks.

- **STT** — `http://192.168.1.116:8001/v1/audio/transcriptions`
- **TTS** — `http://192.168.1.116:8880/v1/audio/speech`
- **Router/Triage** — `http://192.168.1.116:8085/v1`
- **Wiki Mapper** — `http://192.168.1.116:8003`
- **Model** — `Qwen2.5-3B-Instruct-Q4_K_M.gguf`

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

The GTX 1080 Ti runs a fast coding model for everyday queries, code generation, and tactical execution. This is the workhorse for high-frequency, low-latency tasks.

- **LLM** — `http://192.168.1.103:8080/v1`
- **Model** — `qwen2.5-coder-7b`
- **Service** — `llama-server` (systemd unit, port 8080)

### Tier-2 — Deep Strategist (`agx-orin`)

The AGX Orin's 30 GB unified memory hosts the large 35B Mixture-of-Experts reasoning model for complex planning, architecture decisions, and multi-step problem solving. It also runs the vector database and RAG pipeline.

- **LLM** — `http://192.168.1.128:8080/v1`
- **Model** — `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Qdrant** — `http://192.168.1.128:6333` (vector DB)
- **RAG Service** — `http://192.168.1.128:8002`
- **Vision** — `http://192.168.1.128:8082/v1/chat/completions` (future)

---

## Control Plane (`ai-master`)

The `ai-master` node runs **no GPU-heavy workloads**. It hosts:

- The **Raphael runner** — a Python/FastAPI application that orchestrates tool calls, manages conversation state, and routes requests to the appropriate inference tier.
- The **4-phase state machine** — every interaction flows through `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, ensuring tool safety and deterministic execution.
- The **harness policy** — enforces a tool safety invariant synced with `harness_policy.MUTATING_TOOLS`, preventing unauthorized mutations.
- The **watchdog & ticket system** — 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction for reliable automation.

---

## Data Flow & Wiring

```
User Voice/Text
       │
       ▼
  ai-master (Control Plane)
       │
       ├─► orin-nano:8001 (STT)
       ├─► orin-nano:8085 (Router/Triage)
       │         │
       │         ├─► maynard:8080 (Tier-1 fast)
       │         └─► agx-orin:8080 (Tier-2 deep)
       │
       ├─► agx-orin:8002 (RAG search)
       ├─► agx-orin:6333 (Qdrant vectors)
       └─► orin-nano:8880 (TTS output)
```

All services are managed via **systemd units** on their respective nodes. Infrastructure state is declared in `profile_infra.yaml` and reconciled against `inventory.json` by Ansible playbooks in `~/homelab-iac`. The `sync_rag` pipeline (triggered on every commit) keeps Qdrant embeddings current by syncing OtterWiki and sending deleted document paths for incremental updates.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| IaC | Infrastructure as

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:22 PM EST.*
