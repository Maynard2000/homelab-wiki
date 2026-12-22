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

All model paths, host addresses, and port assignments are centralized in `config.py` (with a `.env` file for secrets and overrides). Key environment variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | Tier-0 model path |
| `Z170N_MODEL` | qwen2.5-coder-7b | Tier-1 model ID |
| `ORIN_MODEL` | Qwen4-35B-A3B-UD-IQ4_XS GGUF | Tier-2 model path |
| `ROUTER_URL` | `orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `z170n.home:8080/v1` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined** roles, services, and hardware specs alongside **detected** runtime state. Drift is tracked by comparing defined vs. detected — currently all three GPU nodes report `drift: none`.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | ARM (Orin NX) | 15.3 GB | Orin nvgpu |
| `agx-orin` (`192.168.1.42`) | ARM (AGX Orin) | 30 GB | Orin nvgpu |

## Deployment & Wiring

### Ports & Services

Each inference node runs `llama-server` as a systemd unit. The control plane on `ai-master` reaches them over the LAN.

| Service | Host | Port | Unit |
|---------|------|------|------|
| llama-server (Tier-0) | `orin-nano` | 8085 | llama-server.service |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | 8080 | llama-server.service |
| llama-server (Tier-2) | `agx-orin` | 8080 | llama-server.service |
| raphael-rag | `agx-orin` | 8002 | raphael-rag.service |
| Qdrant | `agx-orin` | 6333 | qdrant.service |
| STT (speech-to-text) | `orin-nano` | 8001 | — |
| TTS (text-to-speech) | `orin-nano` | 8880 | — |
| Mapper | `orin-nano` | 8003 | — |

### Systemd & Playbooks

All three GPU nodes use **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml`, meaning they start on boot. The `homelab-iac` repository contains Ansible playbooks that provision and configure each node — the `profile_infra.yaml` acts as the single source of truth for what should be running.

The `lab-runner` on `ai-master` does not expose an inference endpoint itself. It consumes the three tiers via their OpenAI-compatible `/v1/chat/completions` APIs. The `web.py` and `runner.py` modules in `lab-runner` handle request orchestration, tool loops, and wiki curation triggers.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 suffices.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` trims context to fit the target's window.
5. The request is forwarded to the chosen `llama-server` endpoint.
6. If RAG context is needed, `raphael-rag` on `agx-orin:8002` queries Qdrant (`agx-orin:6333`) and injects retrieved chunks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for quantized large language models designed for use with llama.cpp. |
| **Q4_K_M / UD-IQ4_XS** | Quantization schemes that compress model weights to reduce memory usage at some quality cost. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt context. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG. |
| **llama-server** | The HTTP server from llama.cpp that exposes an OpenAI-compatible API for running GGUF models. |
| **Tier-0 / Tier-1 / Tier

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:47 PM EST.*
