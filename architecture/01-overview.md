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

| Node | Hardware | RAM | Role |
|:---|:---|:---|:---|
| `ai-master` (`192.168.1.102`) | i5-8500T, no GPU | 15 GB | Control Plane |
| `orin-nano` (`192.168.1.116`) | Jetson Orin NX, Orin GPU | 15.3 GB | Tier-0: Sensory & Memory |
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | i7-6700K, GTX 1080 Ti | 15.1 GB | Tier-1: Fast Tactician |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin, Orin GPU | 30 GB | Tier-2: Deep Strategist |
| `pihole` (`192.168.1.2`) | Raspberry Pi 4B v1.1 | 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | Raspberry Pi 4B v1.5 | 3.7 GB | Experimentation |
| `appliance` (`192.168.1.167`) | Raspberry Pi 4B v1.5 | 7.6 GB | Utility / Appliance |
| `pi4-worker-01` (`192.168.1.196`) | Raspberry Pi 4B v1.1 | 3.7 GB | Edge Worker |

---

## Service & Port Map

### Tier-2 — Deep Strategist (`agx-orin`)

- **llama-server** on port `8080` — runs `Qwen4-35B-A3B-UD-IQ4_XS` (2-shard GGUF). Managed by `llama-server.service` (systemd, enabled).
- **RAG endpoint** on port `8002` — semantic search / retrieval-augmented generation.
- **Vision endpoint** on port `8082` — `/v1/chat/completions` for image+text tasks (planned: vision-model on-demand).

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

- **llama-server** on port `8080` — runs `qwen2.5-coder-7b`. Bare-metal inference (no Docker), systemd-managed.

### Tier-0 — Sensory & Memory (`orin-nano`)

- **Router LLM** on port `8085` — lightweight routing/classification model (`qwen2.5-3b-router`).
- **STT** on port `8001` — `/v1/audio/transcriptions` (Whisper-class speech-to-text).
- **TTS** on port `8880` — `/v1/audio/speech` (text-to-speech synthesis).
- **Mapper** on port `8003` — node/service topology mapper.
- **Wiki host** — serves the knowledge wiki.

### Control Plane (`ai-master`)

- **Orchestrator** — Python/FastAPI application. Reads `config.py` + `.env` for all endpoint URLs. No GPU; routes requests to the appropriate tier.
- **PXE HTTP** on port `8081` — boot-image serving for node provisioning.
- **Docker** available for containerized tooling.

---

## How It's Wired Together

### Configuration Flow

1. **`inventory.json`** — machine-discovered node registry (hostname, IP, OS, hardware, Docker status, last-seen timestamp). Refreshed by periodic discovery scans.
2. **`profile_infra.yaml`** — operator-authored intent layer. Defines each node's roles, services, ports, and systemd units. Tracks three states: *defined* (intent), *detected* (reality), and *future* (planned). Drift is computed by comparing defined vs. detected.
3. **`config.py`** — runtime configuration for the orchestrator. Loads environment variables from `.env`, defaults to LAN IPs. Key URLs:

| Service | Endpoint |
|:---|:---|
| Router LLM | `http://192.168.1.116:8085/v1` |
| Tier-2 LLM | `http://192.168.1.128:8080/v1` |
| Tier-1 LLM | `http://192.168.1.103:8080/v1` |
| STT | `http://192.168.1.116:8001` |
| TTS | `http://192.168.1.116:8880` |
| RAG | `http://192.168.1.128:8002` |
| Vision | `http://192.168.1.128:8082` |

### Request Routing

The orchestrator on `ai-master` receives user queries and routes them based on task type:

- **Simple queries / routing decisions** → `orin-nano:8085` (3B router model, fast classification).
- **Code generation / tactical tasks** → `maynard-Z170N:8080` (7B coder model on GTX 1080 Ti).
- **Complex planning / architecture** → `agx-orin:8080` (35B reasoning model, 30 GB RAM).
- **Voice input** → `orin-nano:8001` (STT) → orchestrator → response → `orin-nano:8880` (TTS).
- **Knowledge retrieval** → `agx-orin:8002` (RAG semantic search).

### Deployment & IaC

All worker services are provisioned via **Ansible playbooks** in `~/homelab-iac`. The `profile_infra.yaml` serves as the single source of truth for desired state. Recent commits show active development on:

- **4-zone KV cache architecture** with thread lifecycle and context-aware tool gating (orchestrator).
- **Tool parse/lint error capping** at 2 retries (harness resilience).
-

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:27 PM EST.*
