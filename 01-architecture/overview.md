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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Key variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its detected status currently shows `unreachable` (drift: present). The `maynard-Z170N-Gaming-5` node shows zero drift — defined and detected states match.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

## Deployment & Wiring

Each inference tier runs `llama-server` as a systemd unit. The service map across the three GPU nodes:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server | 8085 | (router) |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | llama-server.service |
| `agx-orin` | llama-server | 8080 | llama-server.service |
| `agx-orin` | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` | qdrant | 6333 | qdrant.service |

The `ai-master` node (`192.168.1.20`) hosts no GPU services. It runs `lab-runner` which connects outward to all three tiers. The `inventory.json` file serves as the single source of truth for node metadata (hostname, IP, hardware specs, MAC, FQDN), and `profile_infra.yaml` references it via `${INVENTORY.<node>.<field>}` interpolation.

**Drift detection** is built into the profile system: each node tracks `defined` (operator intent), `detected` (machine-observed reality), and `future` (planned work). Drift is calculated as the delta between defined and detected states. The `agx-orin` currently shows drift because its detected status is `unreachable` despite being defined as `active`.

**Future roles** declared in `profile_infra.yaml` include `vision-inference` and `ml-offload` on `agx-orin`, and `code-scout` on `maynard-Z170N-Gaming-5`. A vision model service is planned on `agx-orin` (port/unit defined as future state).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip used to load model weights and run inference. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4 bits, trading slight accuracy for much smaller memory footprint. |
| **Tier-0 / Tier-1 / Tier-2** | Layers of the architecture: Tier-0 is the fastest/lightest (triage), Tier-2 is the deepest/heaviest (strategist). |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request. |
| **Capability gate** | A check that determines if a prompt is simple enough for Tier-0 or needs escalation. |
| **Router triage** | Classification logic that routes prompts to the correct inference backend. |
| **History budget** | A mechanism that allocates context window tokens across tiers to avoid overflow. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into the prompt. |
| **Qdrant** | An open-source vector database used to store embeddings for RAG retrieval. |
| **llama-server** | The HTTP server from llama.cpp that hosts a GGUF model and exposes an OpenAI-compatible API. |
| **Drift** | The difference between what the operator *defined* (intent) and what the machine *detected* (reality). |
| **Unified memory** | On Jetson devices, CPU and GPU share the same RAM pool — no separate VRAM. |
| **FQDN** |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:12 PM EST.*
