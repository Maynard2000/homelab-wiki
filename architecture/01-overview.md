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
| `appliance` (`192.168.1.167`) | Raspberry Pi 4B, no GPU | 7.6 GB | Edge Appliance |
| `worker-01` (`192.168.1.196`) | Raspberry Pi 4B, no GPU | 3.7 GB | Edge Worker |

---

## The Three Inference Tiers

### Tier-0 — Sensory & Memory (`orin-nano`)

The Orin Nano handles all **non-LLM I/O**: speech-to-text (STT), text-to-speech (TTS), the wiki mapper, and the router/triage layer. It runs a small 3B model (`Qwen2.5-3B-Instruct-Q4_K_M.gguf`) for lightweight routing decisions.

- **STT** — port `8001` (`/v1/audio/transcriptions`)
- **TTS** — port `8880` (`/v1/audio/speech`)
- **Router/Triage** — port `8085` (`/v1`)
- **Mapper** — port `8003`
- **Wiki** — hosted on this node

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

The GTX 1080 Ti runs `qwen2.5-coder-7b` on port `8080` for everyday coding tasks, quick edits, and tactical queries that need speed over depth. This is the default LLM endpoint for most routine interactions.

- **llama-server** — port `8080`, model: `qwen2.5-coder-7b`

### Tier-2 — Deep Strategist (`agx-orin`)

The AGX Orin's 30 GB unified memory hosts the large reasoning model `Qwen4-35B-A3B-UD-IQ4_XS` (a Mixture-of-Experts architecture) on port `8080`. This tier handles complex planning, multi-step reasoning, and architectural decisions. It also runs:

- **Qdrant** (vector DB) — port `6333`
- **Raphael-RAG** (retrieval-augmented generation API) — port `8002`
- **llama-server** — port `8080`, model: `Qwen4-35B-A3B-UD-IQ4_XS`
- **Vision** (future) — port `8082`

---

## Control Plane (`ai-master`)

The `ai-master` node runs **no GPU workloads**. It hosts the Raphael runner—a Python/FastAPI application that orchestrates all tiers. Key responsibilities:

- **4-Phase State Machine** — every request flows through `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`
- **Tool Registry** — discovers and dispatches to specialized tools
- **RAG Sync** — incremental sync of documents to Qdrant on every commit, including OtterWiki pages
- **Watchdog** — 2-stage stall abort with ticket dedup and secret redaction
- **PXE Boot** — HTTP server on port `8081` for network boot provisioning

---

## Data Flow & Wiring

1. **User request** arrives at `ai-master` (FastAPI web interface).
2. **Router triage** on `orin-nano:8085` classifies the request (simple vs. complex).
3. **Simple queries** route to `maynard-Z170N:8080` (fast 7B coder).
4. **Complex queries** escalate to `agx-orin:8080` (35B MoE reasoner).
5. **RAG lookups** hit `agx-orin:8002`, which queries Qdrant at `agx-orin:6333`.
6. **Voice input** transcribes via `orin-nano:8001`; **voice output** synthesizes via `orin-nano:8880`.
7. All service states are declared in `profile_infra.yaml` and provisioned via Ansible from `~/homelab-iac`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|:---|:---|:---|
| **IaC** | Infrastructure as Code | All node configs are declarative YAML/JSON in Git—no snowflake servers |
| **RAG** | Retrieval-Augmented Generation | Lets Raphael ground answers in local documents via Qdrant vector search |
| **STT** | Speech-to-Text | Converts voice input to text on `orin-nano:8001` |
| **TTS** | Text-to-Speech | Synthesizes voice responses on `orin-nano:8880` |
| **MoE** | Mixture of Experts | The 35B model activates only a subset of parameters per token, enabling large capacity in limited VRAM |
| **PXE** | Preboot Execution Environment | Network-boot protocol served from `ai-master:8081` for provisioning new nodes |
|

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:19 AM EST.*
