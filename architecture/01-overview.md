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
| `pihole` (`192.168.1.2`) | Raspberry Pi 4B, no GPU | 3.7 GB | DNS / Ad-block |
| `sandbox` (`192.168.1.99`) | Raspberry Pi 4B, no GPU | 3.7 GB | Isolated Testing |
| `appliance` (`192.168.1.167`) | Raspberry Pi 4B, no GPU | 7.6 GB | Utility / Edge |
| `worker-01` (`192.168.1.196`) | Raspberry Pi 4B, no GPU | 3.7 GB | General Worker |

All nodes are **online** as of the latest inventory snapshot (2026-12-11). The four AI-tier nodes run Ubuntu or Jetson-packaged Ubuntu; the Raspberry Pis run Debian Trixie or Alpine Linux.

---

## The Three Inference Tiers

### Tier-0 — Sensory & Memory (`orin-nano`)

The Orin Nano is the always-on sensory hub. It hosts lightweight models and real-time I/O services that never block or contend with heavier inference:

- **Router/Triage LLM** — port `8085`, model `Qwen2.5-3B-Instruct-Q4_K_M.gguf`. A fast, small model that classifies incoming requests and decides which tier should handle them.
- **STT (Speech-to-Text)** — port `8001`, Whisper-based transcription endpoint at `/v1/audio/transcriptions`.
- **TTS (Text-to-Speech)** — port `8880`, speech synthesis endpoint at `/v1/audio/speech`.
- **Mapper** — port `8003`, a knowledge-mapping service that helps structure and index homelab documentation.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

The GTX 1080 Ti provides dedicated discrete VRAM for rapid, everyday coding and tactical queries:

- **llama-server** — port `8080`, serving `qwen2.5-coder-7b` on bare metal (no Docker). This is the workhorse for code generation, file edits, and quick Q&A where latency matters more than depth.

### Tier-2 — Deep Strategist (`agx-orin`)

The AGX Orin's 30 GB unified memory accommodates the largest model in the fleet:

- **llama-server** — port `8080`, serving `Qwen4-35B-A3B-UD-IQ4_XS` (a 35B-parameter Mixture-of-Experts model quantized to IQ4_XS). Used for complex planning, architectural reasoning, and multi-step problem solving.
- **Qdrant** — port `6333`, the vector database powering semantic search and RAG retrieval.
- **Raphael-RAG** — port `8002`, the RAG orchestration service that embeds queries, searches Qdrant, and assembles context for the LLM.

---

## Control Plane (`ai-master`)

The `ai-master` node runs **no model weights**. It hosts the Raphael runner—a Python/FastAPI application that:

1. Receives user requests (via web UI or API).
2. Calls the Tier-0 router (`orin-nano:8085`) for triage.
3. Routes to the appropriate inference tier based on complexity.
4. Manages tool registries, state machines (PLAN → VALIDATE → EXECUTE → UPDATE_STATE), and session history.
5. Coordinates `sync_rag` to keep Qdrant embeddings current with wiki and document changes.

Configuration lives in `config.py` and `.env`, with all service URLs resolved from environment variables pointing to the correct node IPs.

---

## Data Flow Summary

- **Voice input** → `orin-nano:8001` (STT) → `ai-master` (runner) → triage → Tier-1 or Tier-2 inference → response → `orin-nano:8880` (TTS) → audio output.
- **Text input** → `ai-master` (runner) → triage → Tier-1 (fast) or Tier-2 (deep) → response.
- **RAG retrieval** → `ai-master` calls `agx-orin:8002` (Raphael-RAG) → Qdrant vector search → context injected into LLM prompt.
- **Wiki sync** → commits trigger `sync_rag`, which embeds changed documents and upserts into Qdrant on `agx-orin:6333`.

---

## Deployment & IaC

All services are declared in `~/homelab-iac/profile_infra.yaml` with a three-state model:

- **Defined** — operator-authored intent (authoritative).
- **Detected** — machine-observed reality (read-only, refreshed by discovery).
- **Future** — planned work excluded from drift calculations.

Ansible playbooks provision systemd units (`llama-server.service`, `qdrant.service`, `raphael-rag.service`, etc.) on each node. The inventory (`inventory.json`) is the single source of truth for node addresses, hardware specs, and Docker availability.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|:---|:---|:---|
| IaC | Infrastructure as Code | All node provisioning is declarative via Ansible YAML—no manual SSH setup

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:03 AM EST.*
