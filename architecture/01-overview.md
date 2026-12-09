# Homelab Goals & 3-Tier Architecture — Deep Dive

## Overview

**Raphael** is a self-hosted, 3-tier AI homelab assistant and Infrastructure-as-Code orchestrator. Rather than running a single monolithic LLM on one machine, Raphael separates control-plane orchestration, sensory/memory I/O, fast tactical execution, and deep architectural reasoning across dedicated local hardware nodes. The entire stack runs 100% locally on the LAN and over Tailscale HTTPS—no cloud dependencies for inference, transcription, or semantic search.

The architecture promotes five core principles:

- **Zero memory & bandwidth contention** — heavy reasoning models, fast coding models, and real-time voice/embedding pipelines never compete for the same RAM or GPU memory.
- **Clean control plane** — the orchestrator runs only lightweight Python/FastAPI routing, tool registries, and state management; never heavy model weights or vector databases.
- **Reproducible IaC** — all worker services are provisioned declaratively via Ansible playbooks (`~/homelab-iac`) and inspected/committed to Git before execution.
- **Right-sized inference speed vs. depth** — everyday queries execute at high token rates on dedicated discrete VRAM, while complex planning escalates to a 35B reasoning model.
- **Local-first privacy & resilience** — voice transcription, speech synthesis, semantic RAG search, and LLM inference all remain on-premises.

---

## Node Roles & Hardware Topology

| Node | Hardware | Role |
|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | i5-8500T, 15 GB RAM | Control Plane |
| `orin-nano` (`192.168.1.116`) | Jetson Orin NX, 15.3 GB | Tier-0: Sensory & Memory |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K, GTX 1080 Ti | Tier-1: Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin, 30 GB | Tier-2: Deep Strategist |
| `pihole` (`192.168.1.2`) | RPi 4B, 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | RPi 4B, 3.7 GB | Experimentation |
| `appliance` (`192.168.1.167`) | RPi 4B, 7.6 GB | Utility / Edge |
| `pi4-worker-01` (`192.168.1.196`) | RPi 4B, 3.7 GB | Worker |

---

## Service Endpoints & Data Flow

All service URLs are wired in `config.py` and resolved via environment variables with LAN-IP defaults:

**Tier-0 — `orin-nano` (`192.168.1.116`)**
- **Router LLM** — `:8085/v1` — lightweight routing model (qwen2.5-3b-router)
- **STT** — `:8001/v1/audio/transcriptions` — voice-to-text
- **TTS** — `:8880/v1/audio/speech` — text-to-speech
- **Mapper** — `:8003` — context/embedding mapping

**Tier-1 — `maynard-Z170N-Gaming-5` (`192.168.1.103`)**
- **Fast Inference** — `:8080/v1` — llama.cpp serving `qwen2.5-coder-7b` (detected) / `Qwen2.5-Coder-14B-Instruct-Q4_K_M.gguf` (playbook target), 24K context, CUDA arch 61

**Tier-2 — `agx-orin` (`192.168.1.128`)**
- **Deep Reasoning** — `:8080/v1` — llama-server running `Qwen4-35B-A3B-UD-IQ4_XS` (multi-part GGUF)
- **Vision** — `:8082/v1/chat/completions` — vision model endpoint
- **RAG** — `:8002` — semantic retrieval / vector search

**Control Plane — `ai-master` (`192.168.1.102`)**
- **Orchestrator** — FastAPI app with 4-zone KV cache architecture, thread lifecycle management, and context-aware `create_tool` gate
- **PXE** — `:8081` — network boot provisioning

---

## Deployment & Wiring

### Ansible IaC (`~/homelab-iac`)

Each GPU node has a dedicated playbook. The `z170n.yml` playbook, for example:

- Installs build dependencies (`cmake`, `libcurl4-openssl-dev`, etc.)
- Creates `/home/maynard/ai-stack/` directory tree
- Builds llama.cpp with `CUDA_ARCH=61` (Pascal / GTX 1080 Ti)
- Downloads and registers the model GGUF from Hugging Face
- Exposes the server on port `8080` with a 24,576-token context window

### Infrastructure Profile (`profile_infra.yaml`)

A declarative state document tracks each node's **defined** (operator intent), **detected** (machine-observed), and **future** (planned) roles, services, and drift status. Currently all registered nodes show `drift: none`.

### Orchestrator Config (`config.py`)

The orchestrator resolves all downstream endpoints via environment variables with sensible LAN defaults. A single `.env` file on `ai-master` can override any URL without code changes. SSH access uses `~/.ssh/id_ed25519` with the `ubuntu` user by default.

### Recent Architecture Additions

- **4-zone KV cache** — the orchestrator now manages separate cache zones for routing, tactical, strategic, and tool contexts, preventing cross-contamination between model passes.
- **Thread lifecycle** — conversation threads are explicitly created, tracked, and torn down with context-aware tool gating.
- **Harness error cap** — consecutive tool parse/lint errors are capped at 2 retries before escalation, preventing infinite loops.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:30 AM EST.*
