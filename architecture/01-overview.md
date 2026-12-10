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

## Service & Port Map

### Tier-2 — Deep Strategist (`agx-orin`)

- **llama-server** on port `8080` — runs `Qwen4-35B-A3B-UD-IQ4_XS` (split GGUF). Handles complex multi-step reasoning, architecture planning, and long-context analysis.
- **Vision model** (future, on-demand) — planned for visual inference offload.
- **RAG endpoint** on port `8002` — semantic search and retrieval-augmented generation.

### Tier-1 — Fast Tactician (`maynard-Z170N-Gaming-5`)

- **llama-server** on port `8080` — runs `qwen2.5-coder-7b`. Executes fast code generation, tactical Q&A, and routine tool-call reasoning at high token rates on the GTX 1080 Ti's 11 GB VRAM.

### Tier-0 — Sensory & Memory (`orin-nano`)

- **Router LLM** on port `8085` — lightweight routing model that classifies incoming requests and decides which tier should handle them.
- **STT (Speech-to-Text)** on port `8001` — local voice transcription endpoint (`/v1/audio/transcriptions`).
- **TTS (Text-to-Speech)** on port `8880` — local speech synthesis endpoint (`/v1/audio/speech`).
- **Mapper** on port `8003` — entity/intent mapping service.

### Control Plane (`ai-master`)

- **Raphael orchestrator** — Python/FastAPI application. No model weights stored locally. Routes requests to the appropriate tier based on complexity, mode (Agent / Brainstorm / Raw), and available hardware.
- **PXE HTTP** on port `8081` — boot-image serving for node provisioning.

---

## How It's Wired Together

### Configuration Flow

All service endpoints are defined in `config.py` and resolved from environment variables (`.env` file). Key defaults:

- `ROUTER_URL` → `http://192.168.1.116:8085/v1` (orin-nano router)
- `ORIN_LLM_URL` → `http://192.168.1.128:8080/v1` (agx-orin deep model)
- `Z170N_LLM_URL` → `http://192.168.1.103:8080/v1` (maynard fast model)
- `STT_URL` → `http://192.168.1.116:8001/v1/audio/transcriptions`
- `TTS_URL` → `http://192.168.1.116:8880/v1/audio/speech`
- `RAG_URL` → `http://192.168.1.128:8002`
- `MAPPER_URL` → `http://192.168.1.116:8003`

Additional LLM nodes can be injected at runtime via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), enabling dynamic scaling without config changes.

### Request Lifecycle

1. **Inbound request** hits the orchestrator on `ai-master`.
2. **Router model** (orin-nano:8085) classifies complexity and selects a tier.
3. **Mode-aware routing** — Agent mode may chain tool calls across tiers; Brainstorm mode escalates to the 35B model; Raw mode uses the fastest available model.
4. **4-zone KV cache** (recent commit `350d283`) manages thread lifecycle and context windows across multi-turn conversations.
5. **Tool gate** — `create_tool` is context-aware; consecutive tool parse/lint errors are capped at 2 retries (commit `44e802c`) to prevent runaway loops.

### Infrastructure-as-Code

- **`inventory.json`** — machine-readable node registry with hardware specs, OS, Docker availability, and last-seen timestamps.
- **`profile_infra.yaml`** — declarative intent per node: defined roles, services, ports, and systemd units. Tracks drift between `defined` (operator intent) and `detected` (observed reality).
- **Ansible playbooks** in `~/homelab-iac` provision services. Each worker runs its `llama-server` as a systemd unit (`llama-server.service`), enabled at boot.
- **Wiki guard** (`_wiki_guard`) enforces linting rules including max 4-column mobile tables and centralized path/markdown validation (commits `c1c32d0`, `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:53 PM EST.*
