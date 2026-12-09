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

### Tier-2 Deep Strategist — `agx-orin` (`192.168.1.128`)

- **llama-server** — port `8080`, systemd unit `llama-server.service`
  - Model: `Qwen4-35B-A3B-UD-IQ4_XS` (2-shard GGUF)
  - Handles complex multi-step planning and architectural reasoning
- **RAG endpoint** — port `8002` (semantic search / vector retrieval)
- **Vision endpoint** — port `8082` (future: vision-inference, ml-offload)

### Tier-1 Fast Tactician — `maynard-Z170N-Gaming-5` (`192.168.1.103`)

- **llama-server** — port `8080`, systemd unit `llama-server.service`
  - Model: `qwen2.5-coder-7b`
  - Fast code generation, tactical execution, and tool-call reasoning

### Tier-0 Sensory & Memory — `orin-nano` (`192.168.1.116`)

- **Router LLM** — port `8085` (`qwen2.5-3b-router`)
  - Lightweight intent classification and request routing
- **STT (Speech-to-Text)** — port `8001` (`/v1/audio/transcriptions`)
- **TTS (Text-to-Speech)** — port `8880` (`/v1/audio/speech`)
- **Mapper** — port `8003` (entity/relationship mapping)
- **Wiki host** — serves the knowledge wiki

### Control Plane — `ai-master` (`192.168.1.102`)

- **Orchestrator** — FastAPI application (Python)
  - Routes requests to the correct tier based on task complexity
  - Manages tool registries, session state, and a 4-zone KV cache architecture
  - Caps consecutive tool parse/lint errors at 2 retries before escalation
  - No model weights loaded locally; all inference is delegated

---

## How It's Wired Together

### Configuration Flow

All service endpoints are defined in `config.py` and resolved via environment variables (`.env`). The orchestrator on `ai-master` reads these at startup:

| Variable | Default Target |
|:---|:---|
| `ROUTER_URL` | `orin-nano:8085` |
| `ORIN_LLM_URL` | `agx-orin:8080` |
| `Z170N_LLM_URL` | `maynard:103:8080` |
| `STT_URL` | `orin-nano:8001` |
| `TTS_URL` | `orin-nano:8880` |
| `RAG_URL` | `agx-orin:8002` |
| `VISION_URL` | `agx-orin:8082` |

### Request Lifecycle

1. **User input** arrives (voice, text, or API call) and hits the orchestrator on `ai-master`.
2. **Router** (`orin-nano:8085`) classifies intent — simple queries go to Tier-1, complex planning escalates to Tier-2.
3. **Tier-1** (`maynard:8080`) executes fast tactical tasks (code gen, tool calls).
4. **Tier-2** (`agx-orin:8080`) handles deep reasoning with the 35B model.
5. **RAG** (`agx-orin:8002`) provides semantic context retrieval.
6. **Voice I/O** — STT/TTS on `orin-nano` handles real-time audio transcription and synthesis.

### Deployment & IaC

- **Ansible playbooks** in `~/homelab-iac` provision all worker nodes declaratively.
- **`inventory.json`** is the single source of truth for node addresses, hardware specs, and status.
- **`profile_infra.yaml`** defines desired state (roles, services, drift detection) per node, with `defined` vs. `detected` vs. `future` semantics.
- **systemd units** manage long-running services (`llama-server.service` on inference nodes).
- **Docker** is available on `ai-master`, `orin-nano`, `agx-orin`, `pihole`, and `sandbox` for containerized workloads.
- **SSH** uses `~/.ssh/id_ed25519` keys for cross-node orchestration and Ansible execution.

### Recent Architectural Additions

- **4-zone KV cache** — the orchestrator now maintains separate cache zones for system

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:21 PM EST.*
