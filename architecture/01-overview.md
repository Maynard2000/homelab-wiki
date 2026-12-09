# Homelab Goals & 3-Tier Architecture — Deep Dive

## Overview

**Raphael** is a self-hosted, multi-tier AI homelab assistant and Infrastructure-as-Code orchestrator. Rather than running a single monolithic LLM on one machine, Raphael separates control-plane orchestration, sensory/memory I/O, fast tactical execution, and deep architectural reasoning across dedicated local hardware nodes. The entire stack runs 100% locally on the LAN and over Tailscale HTTPS—no cloud dependencies for inference, transcription, or semantic search.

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
| `pihole` (`192.168.1.2`) | Pi 4B, 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | Pi 4B, 3.7 GB | Experimentation |
| `appliance` (`192.168.1.167`) | Pi 4B, 7.6 GB | Utility / Edge |
| `pi4-worker-01` (`192.168.1.196`) | Pi 4B, 3.7 GB | Worker |

---

## Service & Port Map

| Node | Service | Port |
|:---|:---|:---|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | llama-server | 8080 |
| `agx-orin` (`192.168.1.128`) | llama-server | 8080 |
| `agx-orin` (`192.168.1.128`) | Vision endpoint | 8082 |
| `agx-orin` (`192.168.1.128`) | RAG server | 8002 |
| `orin-nano` (`192.168.1.116`) | Router LLM | 8085 |
| `orin-nano` (`192.168.1.116`) | STT (Whisper) | 8001 |
| `orin-nano` (`192.168.1.116`) | TTS | 8880 |
| `orin-nano` (`192.168.1.116`) | Mapper | 8003 |

---

## What Each Tier Does

### Control Plane — `ai-master`

The orchestrator runs on `ai-master` (Ubuntu 26.04.1, Docker-enabled). It hosts the Python/FastAPI harness that routes user requests to the appropriate inference tier. It does **not** run any model weights locally. The harness implements a **4-zone KV cache architecture** with thread lifecycle management and a context-aware `create_tool` gate, plus a retry cap of 2 consecutive tool parse/lint errors to prevent runaway loops.

### Tier-0: Sensory & Memory — `orin-nano`

The Jetson Orin NX handles all I/O-adjacent AI services:

- **Router LLM** (`:8085`) — a lightweight model (`qwen2.5-3b-router`) that classifies incoming requests and decides which tier should handle them.
- **STT** (`:8001`) — speech-to-text transcription endpoint.
- **TTS** (`:8880`) — text-to-speech synthesis endpoint.
- **Mapper** (`:8003`) — semantic mapping / embedding service.

### Tier-1: Fast Tactician — `maynard-Z170N-Gaming-5`

A bare-metal x86_64 node with a GTX 1080 Ti (11 GB VRAM). Runs **llama.cpp** compiled for CUDA compute capability 6.1, serving `qwen2.5-coder-7b` on port **8080** with a 24,576-token context window. This is the everyday workhorse for coding tasks, file edits, and tactical reasoning. Provisioned via the Ansible playbook `z170n.yml` under user `maynard`, with models stored at `/home/maynard/ai-stack/models`.

### Tier-2: Deep Strategist — `agx-orin`

The Jetson AGX Orin (30 GB unified memory) runs the heaviest model: `Qwen4-35B-A3B-UD-IQ4_XS` (split across two GGUF shards) on port **8080** via `llama-server.service`. It also hosts:

- **Vision endpoint** (`:8082`) — image/multimodal inference.
- **RAG server** (`:8002`) — semantic retrieval-augmented generation for document search.

---

## How It's Wired Together

1. **Configuration** — `config.py` reads environment variables (`.env`) to resolve all endpoint URLs. The orchestrator on `ai-master` knows every worker by its LAN IP and port.
2. **Request Flow** — User input hits the harness → router on `orin-nano:8085` classifies intent → harness dispatches to the appropriate tier (Z170N for code, AGX Orin for deep reasoning, or orin-nano for voice/embedding tasks).
3. **Provisioning** — Ansible playbooks in `~/homelab-iac` (e.g., `z170n.yml`) install dependencies, build llama.cpp, download models, and configure systemd units. The `profile_infra.yaml` file tracks defined vs. detected state for drift detection.
4. **State Tracking** — `inventory.json` is the authoritative node registry, refreshed by periodic discovery. Each node's status, hardware specs, and loaded models are recorded with UTC timestamps.

All inference remains on-premises. No cloud API calls are made for model execution, transcription, or search.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:57 AM EST.*
