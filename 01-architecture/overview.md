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
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its `loaded_models` field confirms `:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. The `maynard-Z170N-Gaming-5` node is detected running `qwen2.5-coder-7b` on port 8080 with zero drift.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference endpoints (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

## Deployment & Wiring

Each tier runs `llama-server` (from llama.cpp) as a systemd service. The service topology:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | (router service) |
| `orin-nano` | STT | 8001 | (speech-to-text) |
| `orin-nano` | TTS | 8880 | (text-to-speech) |
| `orin-nano` | mapper | 8003 | (network mapper) |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |

The `ai-master` control plane connects outbound to all three tiers. It does not expose an inference port itself — it is purely an orchestrator. The `lab-runner` Python package contains the routing logic, web interface (`web.py`), and runner loop (`runner.py`).

**Drift detection**: `profile_infra.yaml` tracks three states per node — `defined` (operator intent), `detected` (machine-observed reality), and `future` (planned work). When `detected` diverges from `defined`, drift is flagged. Currently `agx-orin` shows drift (`defined: active`, `detected: unreachable`), indicating the node is offline or unreachable from the control plane.

**Future expansions** declared in `profile_infra.yaml`:

- `agx-orin`: `vision-inference`, `ml-offload` roles; a `vision-model` service on-demand.
- `maynard-Z170N`: `code-scout` future role.

The `inventory.json` file serves as the single source of truth for node metadata (hostname, IP, hardware, OS, MAC address, Docker availability, last-seen timestamp). It is consumed by `profile_infra.yaml` via `${INVENTORY.<node>.<field>` variable interpolation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **TTLA / TLA** | Triple/Two Letter Acronym — shorthand abbreviations like VRAM or RAG. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt context before the LLM generates a response. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **llama-server** | The HTTP inference server bundled with llama.cpp that serves GGUF-format models via an OpenAI-compatible API. |
| **GGUF** | The file format used by llama.cpp to store quantized model weights in a single (or sharded) file. |
| **Drift** | A mismatch between the operator's declared intent (`defined`) and what is actually observed on the machine (`detected`). |
| **Control plane** | The orchestration layer (here, `lab-runner` on `ai-master`) that routes requests, gates capabilities, and manages context — without itself running inference. |
| **Capability gating** | A decision step that evaluates whether a prompt is simple enough for Tier-0 or must be escalated

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:12 AM EST.*
