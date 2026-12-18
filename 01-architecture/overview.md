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

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `maynard-Z170N-Gaming-5` is defined as `tier-1-fast-tactician` with a bare-metal `llama-server` on port 8080 running `qwen2.5-coder-7b`.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

## Deployment & Wiring

### Ports & Services

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | (router endpoint) |
| `orin-nano` | STT | 8001 | (audio transcription) |
| `orin-nano` | TTS | 8880 | (audio synthesis) |
| `orin-nano` | mapper | 8003 | (network mapper) |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |

All GPU nodes use **systemd** for service management. The Jetson nodes run Ubuntu 22.04.5 LTS; the GTX 1080 Ti desktop runs Ubuntu 26.04.1 LTS. The control plane on `ai-master` also uses systemd and Ubuntu 26.04.1 LTS.

### Drift Detection

`profile_infra.yaml` tracks three states per node: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Drift is flagged when `defined` and `detected` diverge. Currently, `agx-orin` shows drift (`defined: active`, `detected: unreachable`), while `maynard-Z170N-Gaming-5` and `orin-nano` show no drift.

### Infrastructure as Code

The `homelab-iac` repository holds `inventory.json` (auto-discovered node metadata) and `profile_infra.yaml` (operator-defined intent). The `lab-runner` consumes both via `config.py` and the wiki planner tooling (`_wiki_planner.py`), which maps subjects to source files and RAG queries for automated documentation generation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip, separate from system RAM. Determines how large a model can run. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp and llama-server. |
| **llama-server** | The HTTP server from llama.cpp that hosts a GGUF model and exposes an OpenAI-compatible API. |
| **Qdrant** | An open-source vector database used for storing and retrieving embeddings for RAG. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents/context before generating a response. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 is fast/cheap triage, Tier-1 is mid-range coding, Tier-2 is deep reasoning. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request. |
| **Drift** | Mismatch between declared configuration (`defined`) and observed reality (`detected`). |
| **Unified memory** | A shared memory pool used by Jetson SoCs where CPU and GPU access the same RAM. |
| **Quantization** | Reducing model precision (e.g., Q4_K_M, IQ4_XS) to fit larger models in less memory. |
| **STT / TTS** | Speech-to-Text

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:28 AM EST.*
