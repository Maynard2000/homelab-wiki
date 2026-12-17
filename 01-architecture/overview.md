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

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `inventory.json` provides machine-observed reality — hardware specs, OS, IP, and last-seen timestamps — refreshed by discovery.

Additional services on `orin-nano` include STT (port 8001), TTS (port 8880), and the mapper (port 8003). A vision endpoint is planned on `agx-orin` port 8082.

## Deployment & Wiring

Each inference node runs `llama-server` as a **systemd** unit. The service names and ports from `profile_infra.yaml`:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | `llama-server.service` |
| `orin-nano` | router | 8085 | (router service) |

All three GPU nodes use `systemd` as their init system. The `ai-master` control plane also runs under `systemd` with Docker available.

The `config.py` exposes an `EXTRA_LLM_NODES` environment variable (JSON array) for adding additional inference backends without code changes — each entry requires an `id` and `url` field.

**Drift detection**: `profile_infra.yaml` tracks three states per node — `defined` (operator intent), `detected` (observed reality), and `future` (planned work). Currently `agx-orin` shows drift: it is defined as `active` but detected as `unreachable` (last seen 2026-12-11). The `maynard-Z170N-Gaming-5` shows no drift — defined and detected states match.

**Request flow**: A prompt arrives at `lab-runner` on `ai-master`. The capability gate evaluates complexity. Simple queries hit Tier-0 (`orin-nano` port 8085). Coding tasks escalate to Tier-1 (`z170n.home` port 8080). Deep reasoning or multi-step planning routes to Tier-2 (`agx-orin.home` port 8080). The RAG pipeline on `agx-orin` port 8002 can augment any tier with retrieved context from Qdrant.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip. The bottleneck that limits which model size a node can run. |
| **GGUF** | A file format for quantized (compressed) large language models, used by `llama-server`. |
| **Q4_K_M / IQ4_XS** | Quantization schemes — 4-bit compression variants that shrink model files to fit in limited VRAM. |
| **Tier-0 / Tier-1 / Tier-2** | Layers of the architecture: Tier-0 is fastest/lightest (triage), Tier-2 is slowest/deepest (strategist). |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request. |
| **Capability gate** | A classifier that determines if a prompt is simple enough for Tier-0 or needs escalation. |
| **Router triage** | The logic that classifies prompt type (coding, reasoning, chat) and picks the right backend. |
| **History budget** | A mechanism that allocates context window tokens across tiers so long conversations don't overflow. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt. |
| **Qdrant** | An open-source vector database that stores embeddings for RAG retrieval. |
| **llama-server** | A lightweight HTTP server (from llama.cpp)

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:30 AM EST.*
