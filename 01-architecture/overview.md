# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson [AGX Orin](/glossary#agx-orin) (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

| Tier | Role | Model | Node |
|------|------|-------|------|
| Tier-0 | Fast triage & routing | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.41`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.40`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.42`) |

The control plane — `lab-runner` — runs on `ai-master` (`192.168.1.20`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333 on `agx-orin`).

## Configuration & Components

All model paths, host addresses, and port assignments are centralized in `config.py` with environment variable overrides via `.env`. The key configuration variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF model path |
| `ROUTER_URL` | `orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `z170n.home:8080/v1` | Tier-1 inference endpoint |
| `RAG_URL` | `agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined** roles, services, and hardware specs alongside **detected** runtime state. Drift is tracked as the delta between defined intent and detected reality. All three GPU nodes currently show `drift: none`, meaning declared and running states are in sync.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | ARM (Orin NX) | 15.3 GB | Orin nvgpu |
| `agx-orin` (`192.168.1.42`) | ARM (AGX Orin) | 30 GB | Orin nvgpu |

### Auxiliary Services on `orin-nano`

Beyond Tier-0 inference, `orin-nano` hosts several supporting services:

- **[STT](/glossary#stt)** (speech-to-text) on port 8001
- **[TTS](/glossary#tts)** (text-to-speech) on port 8880
- **Mapper** (network topology) on port 8003
- **Router** endpoint on port 8085

## Deployment & Wiring

### Ports & Endpoints

Each inference node runs `llama-server` as a systemd unit on port **8080**. The control plane reaches them via mDNS hostnames (`*.home`) resolved through the local network.

| Service | Host | Port | Unit |
|---------|------|------|------|
| llama-server (Tier-2) | `agx-orin` | 8080 | `llama-server.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| qdrant | `agx-orin` | 6333 | `qdrant.service` |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | 8080 | `llama-server.service` |
| llama-server (Tier-0) | `orin-nano` | 8085 | (router) |

### Systemd & State Management

All three GPU nodes run **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml`, meaning they start on boot. The `lab-runner` on `ai-master` does not run inference itself — it acts as an orchestrator, calling out to the three tiers via HTTP.

### Playbooks & IaC

The `homelab-iac` repository contains:

- **`inventory.json`**: machine-readable node registry with IP, OS, hardware, and status.
- **`profile_infra.yaml`**: declarative intent for each node's roles, services, and expected state.
- **`config.py`** (in `lab-runner`): runtime configuration consumed by the control plane.

The wiki planner (`_wiki_planner.py`) watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers RAG-backed documentation updates when changes are detected, keeping this wiki in sync with infrastructure reality.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` assesses whether Tier-0 suffices.
3. `router_triage.py` classifies the task and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is forwarded to the appropriate `llama-server` endpoint.
6. For knowledge-heavy prompts, `raphael-rag` queries Qdrant and injects retrieved context before inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp. |
| **llama-server** | The HTTP server from llama.cpp that loads a GGUF model and exposes an OpenAI-compatible API. |
| **RAG** | Retrieval-Augmented

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:02 PM EST.*
