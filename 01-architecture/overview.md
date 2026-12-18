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
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `maynard-Z170N-Gaming-5` node is defined with role `tier-1-fast-tactician` and `bare-metal-inference`, running `llama-server` on port 8080 with model `qwen2.5-coder-7b`.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

## Deployment & Wiring

### Ports & Service Map

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8085 | systemd |
| `orin-nano` | STT (speech-to-text) | 8001 | systemd |
| `orin-nano` | TTS (text-to-speech) | 8880 | systemd |
| `orin-nano` | mapper | 8003 | systemd |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | systemd |
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |

All inference backends use **llama-server** (the HTTP server from llama.cpp), exposing an OpenAI-compatible `/v1/chat/completions` API. The Tier-2 model is split across two GGUF shards (`00001-of-00002`), loaded from `/opt/models/UD-IQ4_XS/`.

### Systemd & Drift Detection

Each node runs `systemd` (except Alpine-based nodes using `openrc`). Services are declared `enabled` in `profile_infra.yaml`. The IaC profile tracks **drift** by comparing `defined` state against `detected` state — for example, `agx-orin` currently shows drift (`defined: active`, `detected: unreachable`), meaning the node is offline but should be running. The `maynard-Z170N-Gaming-5` node shows `drift: none`, confirming its defined and observed states match.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates complexity — simple queries stay on Tier-0 (`orin-nano`).
3. `router_triage.py` classifies the task and selects the target tier.
4. `history_budget.py` allocates context window space to avoid overflow.
5. The request is dispatched to the appropriate `llama-server` endpoint.
6. For knowledge-intensive tasks, `raphael-rag` on `agx-orin` queries Qdrant and injects retrieved context before inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **GGUF** | A binary file format for llama.cpp models. Quantized weights stored on disk. |
| **llama-server** | The HTTP inference server bundled with llama.cpp, exposing an OpenAI-compatible API. |
| **Qdrant** | An open-source vector database used for semantic search in the RAG pipeline. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generation to ground responses. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 is fast triage (smallest model), Tier-2 is deep reasoning (largest model). |
| **Drift** | Mismatch between *defined* (intended) state and *detected* (observed) state in IaC. |
| **Ia

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:13 AM EST.*
