# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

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

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory, with environment overrides via a `.env` file. The canonical infrastructure state lives in `profile_infra.yaml`, which declares each node's roles, services, and expected drift status.

### Model Identifiers

Each tier's model is pinned by path or identifier:

| Tier | Config Var | Model Identifier |
|------|-----------|-----------------|
| Tier-0 | `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| Tier-1 | `Z170N_MODEL` | `qwen2.5-coder-7b` |
| Tier-2 | `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-shard GGUF) |

The Tier-2 model uses a UD-IQ4_XS quantization split across two shards (`00001-of-00002.gguf`), loaded by `llama-server` on `agx-orin`.

### Service Endpoints

`config.py` defines the full service mesh:

| Service | URL Pattern | Host |
|---------|------------|------|
| Tier-0 Router | `ROUTER_URL` | `orin-nano.home:8085` |
| Tier-1 LLM | `Z170N_LLM_URL` | `z170n.home:8080` |
| Tier-2 LLM | `ORIN_LLM_URL` | `agx-orin.home:8080` |
| RAG API | `RAG_URL` | `agx-orin.home:8002` |
| Vision | `VISION_URL` | `agx-orin.home:8082` |
| STT | `STT_URL` | `orin-nano.home:8001` |
| TTS | `TTS_URL` | `orin-nano.home:8880` |
| Mapper | `MAPPER_URL` | `orin-nano.home:8003` |

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints, allowing dynamic scaling without config changes.

## Deployment & Wiring

### Ports & systemd Units

Each GPU node runs `llama-server` as a systemd service. The `profile_infra.yaml` declares the expected state:

| Node | Service | Port | Unit; State |
| ------ | --------- | ------ | ------ |
| `agx-orin` | llama-server | 8080 | `llama-server.service`; enabled |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service`; enabled |
| `agx-orin` | qdrant | 6333 | `qdrant.service`; enabled |
| `maynard-Z170N` | llama-server | 8080 | (inventory ref); enabled |
| `orin-nano` | router | 8085 | (inventory ref); enabled |

All three nodes report `drift: none` — defined intent matches detected reality.

### Node Hardware Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | Intel i5-8500T | 15 GB | none |
| `maynard-Z170N` (`192.168.1.40`) | Intel i7-6700K | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin nvgpu |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin nvgpu |

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it alone.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected model's context isn't truncated.
5. The RAG pipeline (`raphael-rag` → Qdrant) injects relevant documents before inference.
6. The response streams back through the control plane to the caller.

### Infrastructure as Code

The `homelab-iac` repository maintains `inventory.json` (machine-observed reality, refreshed by discovery) and `profile_infra.yaml` (operator-authored intent). The wiki planner (`_wiki_planner.py`) watches key files — `config.py`, `profile_infra.yaml`, `router_triage.py` — and triggers documentation updates when architecture-relevant changes land.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|-----------|
| **VRAM** | Video Random-Access Memory — dedicated memory on a GPU. In Jetson devices, CPU and GPU share a unified pool. |
| **GGUF** | A model file format optimized for `llama.cpp` inference; supports quantization and memory-mapped loading. |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense, 4-bit, Extra-Small) that compresses model weights significantly while preserving quality. |
| **Qdrant** | An open-source vector database used for storing and querying embeddings in the RAG pipeline. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:38 PM EST.*
