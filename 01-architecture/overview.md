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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory. Environment variables are loaded from a `.env` file at the project root. Key configuration variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` GGUF | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The infrastructure profile (`profile_infra.yaml`) declares each node's roles, services, and hardware specs using a three-state model: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Drift is calculated by comparing defined vs. detected states.

Each inference node runs `llama-server` as a systemd unit. The AGX Orin serves the Qwen4-35B-A3B model in a two-part GGUF split (`00001-of-00002`). The Z170N desktop runs bare-metal (no Docker) with the 7B coder model. The Orin NX runs Docker-enabled Ubuntu 22.04 and hosts the 3B model plus auxiliary services.

Additional services on `orin-nano` include:

- **[STT](/glossary#stt)** (speech-to-text) on port 8001
- **[TTS](/glossary#tts)** (text-to-speech) on port 8880
- **Mapper** on port 8003
- **Wiki** hosted on `orin-nano`

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` environment variable (JSON array of objects with `id` and `url` keys).

## Deployment & Wiring

### Port Map

| Host | Port | Service |
|------|------|---------|
| `agx-orin` | 8080 | llama-server (Tier-2) |
| `agx-orin` | 8002 | raphael-rag |
| `agx-orin` | 6333 | Qdrant vector DB |
| `maynard-Z170N` | 8080 | llama-server (Tier-1) |
| `orin-nano` | 8085 | Router (Tier-0) |
| `orin-nano` | 8001 | STT |
| `orin-nano` | 8880 | TTS |
| `orin-nano` | 8003 | Mapper |

### Systemd Units

All inference and [RAG](/06-learning/how-rag-works) services run as [systemd](/glossary#systemd) units on their respective nodes:

- `llama-server.service` — present on all three GPU nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`)
- `raphael-rag.service` — on `agx-orin`
- `qdrant.service` — on `agx-orin`

All units are declared `enabled` in `profile_infra.yaml` and confirmed `running` in detected state with zero drift.

### Control Plane Wiring

The `lab-runner` on `ai-master` connects to all tiers via HTTP. SSH access uses a configurable `SSH_USER` and `SSH_KEY_PATH`. The PXE boot service (port 8081 on localhost) supports node provisioning. The `inventory.json` file (updated 2026-12-21) serves as the authoritative node registry, consumed by `profile_infra.yaml` via `${INVENTORY.*}` variable interpolation.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` | i5-8500T | 15 GB | none |
| `maynard-Z170N` | i7-6700K | 15.1 GB | GTX 1080 Ti |
| `orin-nano` | ARM (Orin NX) | 15.3 GB | Orin nvgpu |
| `agx-orin` | ARM (AGX Orin) | 30 GB | Orin nvgpu |

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video Random-Access Memory — dedicated memory on a GPU. Limited capacity means model size must fit within it. |
| **GGUF** | A file format for storing quantized large language models, optimized for use with `llama.cpp` and `llama-server`. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt context before inference. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **Tier-0 / Tier-1 / Tier-2** | Layers of the architecture ordered

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:29 PM EST.*
