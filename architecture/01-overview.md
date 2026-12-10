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
| `pihole` (`192.168.1.2`) | RPi 4B v1.1, no GPU | 3.7 GB | DNS / Ad-blocking |
| `sandbox` (`192.168.1.99`) | RPi 4B v1.5, no GPU | 3.7 GB | Experimentation |
| `appliance` (`192.168.1.167`) | RPi 4B v1.5, no GPU | 7.6 GB | Utility / Appliance |
| `pi4-worker-01` (`192.168.1.196`) | RPi 4B v1.1, no GPU | 3.7 GB | General Worker |

---

## Tier Breakdown & Service Map

### Tier-0 — Sensory & Memory (`orin-nano`)

The Jetson Orin NX handles all real-time I/O and lightweight routing:

- **Router LLM** — `qwen2.5-3b-router` on port **8085** (`ROUTER_URL`). Classifies incoming requests and selects the appropriate tier.
- **Speech-to-Text** — port **8001** (`STT_URL`). Local Whisper-class transcription.
- **Text-to-Speech** — port **8880** (`TTS_URL`). Local speech synthesis.
- **Mapper** — port **8003** (`MAPPER_URL`). Semantic mapping and embedding utilities.
- **Wiki Host** — serves the wiki frontend (`WIKI_HOST`).

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

The GTX 1080 Ti node runs fast, tactical inference:

- **LLM Server** — `llama-server.service` on port **8080** (`Z170N_LLM_URL`).
- **Loaded Model** — `qwen2.5-coder-7b` (detected). Config defaults reference `qwen2.5-coder-14b` as the primary coding model.
- **Role** — code generation, quick edits, tactical reasoning. No Docker; bare-metal inference for maximum throughput.

### Tier-2 — Deep Strategist (`agx-orin`)

The Jetson AGX Orin with 30 GB RAM handles heavyweight reasoning:

- **LLM Server** — `llama-server.service` on port **8080** (`ORIN_LLM_URL`).
- **Loaded Model** — `Qwen4-35B-A3B-UD-IQ4_XS` (detected, 2-part GGUF).
- **Vision** — port **8082** (`VISION_URL`) for vision-inference tasks.
- **RAG** — port **8002** (`RAG_URL`). Semantic search and retrieval-augmented generation.
- **Future roles** — `vision-inference`, `ml-offload` (planned, not yet active).

### Control Plane (`ai-master`)

The i5-8500T runs no GPU workloads. It hosts:

- **Raphael Orchestrator** — FastAPI app with tool registries, state management, and 4-zone KV cache architecture with thread lifecycle management.
- **PXE Boot Server** — HTTP on port **8081** (`PXE_HTTP_PORT`) for network boot provisioning.
- **IaC Repository** — `~/homelab-iac` containing Ansible playbooks, `inventory.json`, and `profile_infra.yaml`.

---

## Configuration & Wiring

All endpoints are defined in `config.py` and resolved via environment variables with sensible defaults:

- **Dynamic LLM Nodes** — `EXTRA_LLM_NODES` env var accepts a JSON array of `{id, url}` objects, enabling mode-aware auto-routing to additional inference endpoints without config changes.
- **SSH** — key-based auth via `~/.ssh/id_ed25519` as user `ubuntu` for cross-node orchestration.
- **State Semantics** — `profile_infra.yaml` tracks three states per node: *defined* (operator intent), *detected* (machine-observed reality), and *future* (planned work). Drift is calculated by comparing defined vs. detected.

---

## Deployment Pipeline

1. **Inventory** — `inventory.json` is the single source of truth for all 8 nodes (hostname, IP, OS, hardware, Docker status).
2. **Profile** — `profile_infra.yaml` maps each node to roles, services, ports, and systemd units, referencing inventory via `${INVENTORY.*}` variables.
3. **Ansible** — playbooks in `~/homelab-iac` provision services declaratively. Each LLM node runs `llama-server.service` as a systemd unit.
4. **Orchestrator** — `config.py` reads `.env`, resolves all URLs, and the FastAPI app routes requests to the correct tier based on the router's classification.
5. **Guard Rails** — `_wiki_guard` enforces max 4-column mobile tables and centralizes path/markdown linting. The harness caps consecutive tool parse/lint errors at 2 retries before escalating.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:37 PM EST.*
