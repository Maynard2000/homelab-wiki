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
| `pihole` (`192.168.1.2`) | RPi 4B, no GPU | 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | RPi 4B, no GPU | 3.7 GB | Experimentation |
| `appliance` (`192.168.1.167`) | RPi 4B, no GPU | 7.6 GB | Utility / Edge |
| `worker-01` (`192.168.1.196`) | RPi 4B, no GPU | 3.7 GB | General Worker |

---

## The Three Inference Tiers

### Tier-0 — Sensory & Memory (`orin-nano`)

The Jetson Orin NX acts as the **perception gateway**. It hosts lightweight, latency-sensitive services that feed structured data into the control plane:

- **Router/Triage** (`:8085`) — a fast 3B model (`Qwen2.5-3B-Instruct-Q4_K_M.gguf`) that classifies incoming requests and decides which tier should handle them.
- **STT** (`:8001`) — speech-to-text transcription endpoint (`/v1/audio/transcriptions`).
- **TTS** (`:8880`) — text-to-speech synthesis endpoint (`/v1/audio/speech`).
- **Mapper** (`:8003`) — context mapping and wiki integration service.

All services run as systemd units on Ubuntu 22.04.5 LTS with Docker enabled.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

The GTX 1080 Ti (11 GB discrete VRAM) runs a **coding-focused model** for rapid, tactical tasks:

- **llama-server** (`:8080`) — serves `qwen2.5-coder-7b` via an OpenAI-compatible API.
- Bare-metal deployment (no Docker) on Ubuntu 26.04.1 LTS for maximum VRAM utilization.
- Configured as `Z170N_LLM_URL` in `config.py`, reachable at `http://192.168.1.103:8080/v1`.

This tier handles code generation, file edits, and quick Q&A where speed matters more than depth.

### Tier-2 — Deep Strategist (`agx-orin`)

The Jetson AGX Orin (30 GB unified memory) hosts the **heavy reasoning model** and the vector database:

- **llama-server** (`:8080`) — serves `Qwen4-35B-A3B-UD-IQ4_XS` (a 35B Mixture-of-Experts model, ~20 GB on disk).
- **Qdrant** (`:6333`) — vector similarity database for semantic search.
- **Raphael-RAG** (`:8002`) — the RAG pipeline service that embeds queries, searches Qdrant, and returns relevant context chunks.

All three run as systemd units (`llama-server.service`, `qdrant.service`, `raphael-rag.service`) on Ubuntu 22.04.5 LTS.

---

## Control Plane (`ai-master`)

The `ai-master` node runs **no GPU and no model weights**. It hosts:

- **Raphael Runner** — the Python/FastAPI orchestrator (`runner.py`, `web.py`) that receives user requests, applies the 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE), and routes work to the appropriate tier.
- **Tool Registry** — declarative tool definitions with safety invariants (mutating tools are gated).
- **Wiki Planner** (`_wiki_planner.py`) — auto-discovers documentation subjects, queries RAG for context, and generates wiki pages.
- **Watchdog & Ticketing** — 2-stage stall abort, ticket deduplication, and secret redaction for operational monitoring.

The control plane reads `config.py` to resolve all downstream URLs and selects models via `router_triage.py`.

---

## Data Flow & Wiring

1. **User request** arrives at `ai-master` (FastAPI).
2. **Router triage** on `orin-nano:8085` classifies the request (simple vs. complex).
3. **Simple/coding** → forwarded to `maynard-Z170N:8080` (Tier-1, fast).
4. **Complex/planning** → forwarded to `agx-orin:8080` (Tier-2, deep).
5. **RAG augmentation** — before inference, the runner queries `agx-orin:8002` for relevant context chunks from Qdrant.
6. **Voice I/O** — STT/TTS on `orin-nano` handles audio in/out.
7. **IaC state** — `profile_infra.yaml` declares desired service states; Ansible playbooks in `~/homelab-iac` enforce them. Drift is detected by comparing `defined` vs. `detected` roles.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| IaC | Infrastructure as Code | All node configs are declarative YAML/JSON in Git, not manual SSH edits |
| RAG | Retrieval-Augmented Generation |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:52 PM EST.*
