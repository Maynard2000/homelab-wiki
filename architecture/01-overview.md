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

The Orin Nano handles all **non-LLM I/O**: speech-to-text (STT), text-to-speech (TTS), semantic search routing, and wiki/mapper services. It runs a lightweight 3B model for quick classification tasks.

- **STT** — `http://192.168.1.116:8001/v1/audio/transcriptions`
- **TTS** — `http://192.168.1.116:8880/v1/audio/speech`
- **Router** — `http://192.168.1.116:8085/v1` (capability gate / triage)
- **Mapper** — `http://192.168.1.116:8003`
- **Model** — `Qwen2.5-3B-Instruct-Q4_K_M.gguf`

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

The GTX 1080 Ti node runs a **7B coding model** for everyday code generation, file edits, and tactical queries. It serves as the default LLM for most interactive work.

- **LLM** — `http://192.168.1.103:8080/v1`
- **Model** — `qwen2.5-coder-7b`
- **Systemd unit** — `llama-server.service`

### Tier-2 — Deep Strategist (`agx-orin`)

The AGX Orin's 30 GB unified memory hosts the **35B Mixture-of-Experts reasoning model** for complex planning, architectural decisions, and multi-step problem solving. It also runs the vector database and RAG pipeline.

- **LLM** — `http://192.168.1.128:8080/v1`
- **Model** — `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Qdrant** — `http://192.168.1.128:6333` (vector store)
- **RAG API** — `http://192.168.1.128:8002`
- **Systemd units** — `llama-server.service`, `qdrant.service`, `raphael-rag.service`

---

## Control Plane (`ai-master`)

The `ai-master` node runs **no model weights**. It hosts:

- **Raphael runner** — Python/FastAPI orchestrator with a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE)
- **Tool registry** — declarative tool definitions with safety invariants
- **Wiki planner** — automated documentation generation via `_wiki_planner.py`
- **RAG sync** — incremental `sync_rag` pushes document paths to Qdrant on every commit
- **Watchdog** — 2-stage stall abort with ticket dedup and secret redaction

---

## How It's Wired Together

1. **User request** hits the control plane on `ai-master`.
2. **Router triage** (`orin-nano:8085`) classifies the request and selects the appropriate tier.
3. **Tier-1** handles fast queries; **Tier-2** escalates for deep reasoning.
4. **RAG search** (`agx-orin:8002`) provides semantic context from Qdrant embeddings.
5. **Ansible playbooks** in `~/homelab-iac` provision all services declaratively; `profile_infra.yaml` tracks defined vs. detected state with drift detection.
6. **Tailscale** provides secure remote access without exposing ports to the internet.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|:---|:---|:---|
| **IaC** | Infrastructure as Code | All services are declared in Ansible YAML, not manually configured |
| **RAG** | Retrieval-Augmented Generation | Raphael searches Qdrant for relevant docs before answering |
| **STT** | Speech-to-Text | Voice input is transcribed locally on `orin-nano` |
| **TTS** | Text-to-Speech | Responses are spoken aloud via local synthesis |
| **LLM** | Large Language Model | The core AI models powering reasoning and code generation |
| **VRAM** | Video RAM | Dedicated GPU memory; isolation prevents contention between tiers |
| **MoE** | Mixture of Experts

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:37 PM EST.*
