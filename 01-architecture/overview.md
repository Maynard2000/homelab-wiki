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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root. Key environment variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its detected status currently shows `unreachable` (drift: present). `maynard-Z170N-Gaming-5` is fully aligned — defined and detected both show `tier-1-fast-tactician` with `qwen2.5-coder-7b` loaded on port 8080.

An `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference backends, each with an `id` and `url`, parsed by `get_extra_llm_nodes()` in `config.py`. This allows dynamic scaling without code changes.

## Deployment & Wiring

### Service Ports

Each GPU node runs `llama-server` as a systemd unit. The port map across the architecture:

| Node | Port | Service |
|------|------|---------|
| `orin-nano` | 8085 | Router (Tier-0 triage) |
| `orin-nano` | 8001 | STT (speech-to-text) |
| `orin-nano` | 8003 | Mapper |
| `orin-nano` | 8880 | TTS (text-to-speech) |
| `maynard-Z170N` | 8080 | llama-server (Tier-1) |
| `agx-orin` | 8080 | llama-server (Tier-2) |
| `agx-orin` | 6333 | Qdrant vector DB |
| `agx-orin` | 8002 | raphael-rag |

### Systemd Units

From `profile_infra.yaml`, the defined systemd services are:

- **`llama-server.service`** — runs on all three GPU nodes, serving the tier-appropriate GGUF model.
- **`qdrant.service`** — runs on `agx-orin`, providing the vector store for RAG.
- **`raphael-rag.service`** — runs on `agx-orin`, exposing the retrieval-augmented generation API on port 8002.

All three services are declared `state: enabled` in the IaC profile, meaning they start on boot.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` assesses complexity — simple queries stay at Tier-0.
3. `router_triage.py` classifies the prompt and selects the target tier.
4. `history_budget.py` allocates context window space so the selected model's context isn't exceeded.
5. The request is dispatched to the appropriate `llama-server` endpoint.
6. For knowledge-heavy prompts, `raphael-rag` queries Qdrant and injects retrieved context before inference.

### Drift & Health

The `profile_infra.yaml` tracks **defined vs. detected** state per node. Currently `agx-orin` shows drift (defined: active, detected: unreachable), meaning the Tier-2 node is offline. The `inventory.json` confirms its last seen timestamp is two days stale. The wiki planner tooling (`_wiki_planner.py`) monitors these files and triggers RAG queries when changes are detected, keeping documentation in sync with infrastructure reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp. |
| **Q4_K_M / IQ4_XS** | Quantization schemes — methods to compress model weights into fewer bits, trading slight accuracy for memory savings. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt before inference. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **llama-server** | The HTTP server from llama.cpp that hosts a GGUF model and exposes an OpenAI-compatible API. |
| **Tier-0 / Tier-1 / Tier-2** | Layers of the architecture ordered by model size and capability — Tier-0 is smallest/fastest, Tier-2 is largest/deepest. |
| **Control plane** | The orchestration layer (`lab-runner`) that

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:32 AM EST.*
