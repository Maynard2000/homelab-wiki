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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Key environment variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `maynard-Z170N-Gaming-5` node is defined as `tier-1-fast-tactician` with a `llama-server` service detected running `qwen2.5-coder-7b` on port 8080.

An `EXTRA_LLM_NODES` env var (JSON array) allows dynamic registration of additional inference endpoints at runtime, each requiring an `id` and `url` field.

## Deployment & Wiring

### Service Ports

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |

All GPU nodes run **systemd** services. The `agx-orin` and `orin-nano` nodes also have Docker enabled for containerized workloads. The `maynard-Z170N-Gaming-5` runs bare-metal inference without Docker.

### Drift & Status

`profile_infra.yaml` tracks drift between defined intent and detected reality. Currently `agx-orin` shows drift: it is defined as `active` but detected as `unreachable` (last seen offline 2026-12-11). The `maynard-Z170N-Gaming-5` and `orin-nano` nodes show no drift — defined and detected states match.

### Control Plane Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the appropriate `llama-server` endpoint via the URLs in `config.py`.
6. For knowledge-augmented responses, `raphael-rag` on `agx-orin` queries Qdrant for relevant embeddings before inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp-based servers. |
| **Q4_K_M / IQ4_XS** | Quantization schemes — compress model weights to 4-bit precision to fit in limited VRAM. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 is fast/lightweight triage, Tier-1 is mid-range coding, Tier-2 is deep reasoning. |
| **Control plane** | The orchestration layer (`lab-runner`) that routes requests without running inference itself. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents/context before generating a response. |
| **Qdrant** | An open-source vector database used to store and query embeddings for RAG. |
| **llama-server** | The HTTP server (from llama.cpp) that hosts a GGUF model and exposes an OpenAI-compatible API. |
| **Drift** | Mismatch between defined intent (YAML) and detected reality (live probes). |
| **Unified memory** | Shared RAM/GPU memory pool (as on Jetson devices) where CPU and GPU access the same memory. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — audio transcription

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:49 AM EST.*
