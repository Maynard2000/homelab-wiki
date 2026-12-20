# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids VRAM contention and lets each node specialize.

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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory. Environment-specific overrides are loaded from a `.env` file via `python-dotenv`. Key configuration variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-shard GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

Additional services on `orin-nano` include speech-to-text (port 8001), text-to-speech (port 8880), and a mapper service (port 8003). The `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference backends, each with an `id` and `url`, allowing dynamic scaling without config changes.

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **loaded models** as operator-authored intent. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its status block tracks drift between defined and detected state.

## Deployment & Wiring

### Ports & Services

| Host | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` (`192.168.1.41`) | llama-server (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | llama-server (Tier-1) | 8080 | — |
| `agx-orin` (`192.168.1.42`) | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |

All three inference nodes run **systemd** units. On `agx-orin`, `llama-server.service`, `qdrant.service`, and `raphael-rag.service` are all defined as `enabled`. The Tier-2 model is a multi-shard GGUF (`Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`), loaded at `:8080`.

### Node Roles (Defined vs. Detected)

`profile_infra.yaml` tracks three states per node:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work, excluded from drift calculations.

Currently, `maynard-Z170N-Gaming-5` shows **no drift** — its detected state matches defined state (Tier-1, llama-server running `qwen2.5-coder-7b` on port 8080). `agx-orin` shows **drift present** — it is defined as active but detected as unreachable (last seen offline on 2026-12-11). Future roles for `agx-orin` include `vision-inference` and `ml-offload`.

### Control Plane Files

The `lab-runner` directory on `ai-master` contains the orchestration scripts:

- `config.py` — centralized configuration
- `capability_gate.py` — escalation logic
- `router_triage.py` — prompt classification and dispatch
- `history_budget.py` — context window management
- `runner.py` / `web.py` — main execution and web interface
- `inventory.json` — live node inventory with hardware specs, status, and last-seen timestamps

The `_wiki_planner.py` tool watches these files for changes and triggers wiki regeneration when any watched file is modified, keeping documentation in sync with infrastructure state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip. The bottleneck that limits which AI models can run on a given device. |
| **GGUF** | A file format for storing large language models, optimized for CPU/GPU inference with the `llama.cpp` ecosystem. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG (retrieval-augmented generation). |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:57 PM EST.*
