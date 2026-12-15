# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage and routing. This avoids VRAM contention and lets each node specialize.

| Tier | Role | Model | Node |
|------|------|-------|------|
| Tier-0 | Fast triage | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.41`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.40`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.42`) |

The control plane — `lab-runner` — runs on `ai-master` (`192.168.1.20`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333 on `agx-orin`).

## Configuration & Components

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root via `python-dotenv`. Key environment variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | Tier-0 model path |
| `Z170N_MODEL` | qwen2.5-coder-7b | Tier-1 model ID |
| `ORIN_MODEL` | Qwen4-35B-A3B-UD-IQ4_XS (2-shard GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The config also supports `EXTRA_LLM_NODES` — a JSON-encoded list of additional inference backends, each requiring an `id` and `url` key. This allows hot-plugging new GPU nodes without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which references `inventory.json` as the source of truth for node addresses, hardware specs, and service definitions. The profile tracks three state layers per node: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Drift is computed by comparing defined vs. detected.

## Deployment & Wiring

Each tier runs `llama-server` as a systemd unit. The service topology:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8085 | llama-server.service |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | llama-server.service |
| `agx-orin` | llama-server (Tier-2) | 8080 | llama-server.service |
| `agx-orin` | Qdrant | 6333 | qdrant.service |
| `agx-orin` | raphael-rag | 8002 | raphael-rag.service |

All three GPU nodes run Ubuntu (22.04 for Jetsons, 26.04 for x86) with `systemd` init. The `ai-master` control plane also uses systemd but runs no GPU workloads — it's purely orchestration.

The Tier-2 model (`Qwen4-35B-A3B`) is split across two GGUF shards (`00001-of-00002`), loaded from `/opt/models/UD-IQ4_XS/`. The Tier-0 model is a single quantized file at `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf`.

SSH access between nodes uses a shared `SSH_USER` and key path configured in `.env`. The `lab-runner` reaches each node via FQDN (`orin-nano.home`, `z170n.home`, `agx-orin.home`) resolved through Pi-hole DNS at `192.168.1.2`.

**Current drift note**: `agx-orin` is reported **offline** in inventory (last seen 2026-12-11) and `profile_infra.yaml` confirms drift is present — defined state is `active` but detected state is `unreachable`. Tier-2 inference is currently unavailable until this node comes back online.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized language models, optimized for the `llama.cpp` inference engine. |
| **Q4_K_M / IQ4_XS** | Quantization schemes — methods to compress model weights into fewer bits, trading slight accuracy loss for much smaller memory footprint. |
| **llama-server** | The HTTP server component of `llama.cpp` that exposes an OpenAI-compatible API for running GGUF models. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt context before inference. |
| **Qdrant** | An open-source vector database used to store and search document embeddings for the RAG pipeline. |
| **Triage** | Quickly classifying a request's complexity to decide which tier (and thus which model) should handle it. |
| **Control plane** | The orchestration layer (here, `lab-runner` on `ai-master`) that routes requests, manages context budgets, and coordinates across tiers. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`) in the infrastructure profile. |
| **Unified memory** | On Jetson devices, CPU and GPU share the same physical RAM pool — so "30 GB" means total available to both, not dedicated VRAM. |
| **STT / TTS** | Speech-to-Text and Text-to-Speech — voice interface

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:04 AM EST.*
