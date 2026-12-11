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
- **Mapper** — `http://192.168.1.116:8003`
- **Router/Triage** — `http://192.168.1.116:8085/v1`
- **Model** — `Qwen2.5-3B-Instruct-Q4_K_M.gguf`

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

The GTX 1080 Ti node runs a fast coding model for everyday queries, code generation, and tactical execution. It serves `qwen2.5-coder-7b` on port 8080.

- **LLM** — `http://192.168.1.103:8080/v1`
- **Model** — `qwen2.5-coder-7b`
- **Unit** — `llama-server.service` (systemd, enabled)

### Tier-2 — Deep Strategist (`agx-orin`)

The AGX Orin's 30 GB unified memory hosts the large reasoning model for complex planning, architectural decisions, and multi-step problem solving. It also runs the **Qdrant** vector database and the **Raphael RAG** service.

- **LLM** — `http://192.168.1.128:8080/v1`
- **Model** — `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Qdrant** — `http://192.168.1.128:6333` (vector store)
- **RAG** — `http://192.168.1.128:8002` (retrieval-augmented generation API)
- **Vision** — `http://192.168.1.128:8082/v1/chat/completions` (future)

---

## Control Plane (`ai-master`)

The `ai-master` node runs **no model weights**. It hosts the Raphael runner—a Python/FastAPI application that orchestrates tool calls, routes requests to the correct inference tier, manages conversation state, and executes the 4-phase state machine:

> **PLAN → VALIDATE → EXECUTE → UPDATE_STATE**

Key configuration lives in `config.py` and `.env`, with all service URLs resolved from environment variables. The runner communicates with every tier over HTTP on the LAN.

---

## Data Flow & Wiring

1. **User request** arrives at the control plane (web UI or API).
2. **Router triage** on `orin-nano` classifies intent and selects the appropriate tier.
3. **Tier-1** handles fast queries; **Tier-2** handles deep reasoning.
4. **RAG search** queries Qdrant on `agx-orin` for relevant context before inference.
5. **STT/TTS** on `orin-nano` handles voice input/output transparently.
6. **sync_rag** keeps Qdrant embeddings current by syncing on every Git commit, including OtterWiki pages and deleted document paths.

All services are managed via **systemd units** on each node and provisioned through **Ansible playbooks** in `~/homelab-iac`. The `profile_infra.yaml` file declares desired state (defined roles, services, ports) and is reconciled against detected reality—drift is tracked and reported.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| **IaC** | Infrastructure as Code | All node provisioning is declarative via Ansible; no manual SSH config |
| **RAG** | Retrieval-Augmented Generation | Qdrant + embed pipeline gives Raphael grounded, up-to-date knowledge |
| **STT** | Speech-to-Text | Voice input transcribed locally on Orin Nano—no cloud |
| **TTS** | Text-to-Speech | Sp

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:52 PM EST.*
