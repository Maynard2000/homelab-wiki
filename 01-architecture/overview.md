# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** designed to deliver AI capabilities across heterogeneous hardware — from NVIDIA Jetson modules to a discrete-GPU desktop. The core design principle is **VRAM isolation**: each tier runs a model sized to its hardware's memory envelope, and a **control plane** (the `lab-runner`) routes requests to the appropriate tier based on task complexity.

| Tier | Role | Model | Hardware |
|------|------|-------|----------|
| Tier-0 | Fast triage | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.116`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.103`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.128`) |

The architecture is **asymmetric** because no single node can serve all workloads. The Jetson AGX Orin (30 GB unified memory) handles the largest model, the GTX 1080 Ti desktop handles mid-range coding tasks, and the Jetson Orin NX handles lightweight triage and routing. This avoids VRAM contention and lets each node specialize.

The control plane — `lab-runner` — sits logically on `ai-master` (`192.168.1.102`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333, also on `agx-orin`).

## Configuration & Components

### Inference Backends

Each tier runs a `llama-server` instance serving a GGUF-quantized model via an OpenAI-compatible API on port **8080**:

| Node | Model File | Port |
|------|-----------|------|
| `orin-nano` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | 8080 |
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | 8080 |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-shard) | 8080 |

Model paths and host addresses are defined in `config.py` via environment variables (`ORIN_NANO_MODEL`, `Z170N_MODEL`, `ORIN_MODEL`). The Tier-2 model uses **Unsloth Dynamic IQ4_XS quantization** split across two shards (`00001-of-00002.gguf`), loaded into the AGX Orin's 30 GB unified memory pool.

### Control Plane URLs

The `lab-runner` resolves backends through these key endpoints (all from `config.py`):

| Variable | Target |
|----------|--------|
| `ROUTER_URL` | `orin-nano:8085/v1` |
| `Z170N_LLM_URL` | `maynard:103:8080/v1` |
| `ORIN_LLM_URL` | `agx-orin:8080/v1` |
| `RAG_URL` | `agx-orin:8002` |

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional `{id, url}` nodes, parsed by `get_extra_llm_nodes()` for dynamic scaling.

### Supporting Services

Beyond inference, the architecture includes:

- **Speech-to-Text** (`STT_URL`): `orin-nano:8001/v1/audio/transcriptions`
- **Text-to-Speech** (`TTS_URL`): `orin-nano:8003/v1/audio/speech`
- **Vision** (`VISION_URL`): `agx-orin:8082/v1/chat/completions` (planned on-demand)
- **Mapper** (`MAPPER_URL`): `orin-nano:8003` — wiki/knowledge mapping service

## Deployment & Wiring

### Ports & systemd Units

All inference and RAG services run as **systemd units** (all nodes use `systemd` init). From `profile_infra.yaml`:

| Service | Node | Port | Unit Name |
|---------|------|------|-----------|
| `llama-server` | `agx-orin` | 8080 | `llama-server.service` |
| `qdrant` | `agx-orin` | 6333 | `qdrant.service` |
| `raphael-rag` | `agx-orin` | 8002 | `raphael-rag.service` |
| `llama-server` | `maynard` | 8080 | (defined via inventory) |

All services are marked `state: enabled` in the defined profile and `state: running` in the detected profile — **zero drift** across all three AI nodes.

### Infrastructure-as-Code

The homelab uses a **defined vs. detected** state model:

- **Defined**: operator-authored intent in `profile_infra.yaml` (authoritative).
- **Detected**: machine-observed reality, refreshed by discovery probes.
- **Future**: planned work (e.g., `vision-inference`, `ml-offload` on `agx-orin`), excluded from drift calculations.

The `inventory.json` file (updated `2026-12-11`) is the source of truth for node IPs, hardware specs, and Docker availability. `profile_infra.yaml` references it via `${INVENTORY.<node>.<field>}` interpolation.

### Node Summary

| Node | OS | RAM | GPU |
|------|----|-----|-----|
| `ai-master` (`192.168.1.102`) | Ubuntu 26.04 | 15 GB | none |
| `maynard` (`192.168.1.103`) | Ubuntu 26.04 | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.116`) | Ubuntu 22.04 | 15.3 GB | Orin nvgpu |
| `agx-orin` (`192.168.1.128`) | Ubuntu 22.04 | 30 GB | Orin nvgpu |

All four nodes are `status: online`. The `ai-master` acts as the control plane host with no GPU — it runs the `lab-runner` Python orchestration layer and routes to the three inference tiers over the LAN.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU. In Jetson devices, CPU and GPU share a unified memory pool. |
| **GGUF** | A model file format optimized for `llama.cpp` inference, supporting quantization and memory-mapped loading. |
| **Q4_K_M** | A quantization scheme: 4-bit weights with K-quant mixed precision. Balances quality vs. memory. |
| **IQ4_XS** | Unsloth's

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:08 PM EST.*
