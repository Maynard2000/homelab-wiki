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
|----------|----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its drift is currently `present` (status: unreachable). `maynard-Z170N-Gaming-5` shows drift `none` — fully aligned with its defined state.

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference backends, each requiring `id` and `url` keys, allowing dynamic scaling without code changes.

## Deployment & Wiring

### Ports & Services

Each GPU node runs `llama-server` as a systemd unit. The RAG stack on `agx-orin` adds two more services:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (router) | 8085 | llama-server.service |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | llama-server.service |
| `agx-orin` | llama-server | 8080 | llama-server.service |
| `agx-orin` | Qdrant | 6333 | qdrant.service |
| `agx-orin` | raphael-rag | 8002 | raphael-rag.service |

All Jetson nodes run Ubuntu 22.04.5 LTS with systemd init. `maynard-Z170N-Gaming-5` runs Ubuntu 26.04.1 LTS. The `ai-master` control plane also runs Ubuntu 26.04.1 LTS with Docker enabled.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates complexity — simple queries stay on Tier-0 (`orin-nano:8085`).
3. `router_triage.py` classifies the prompt; coding tasks escalate to Tier-1 (`z170n.home:8080`), deep reasoning to Tier-2 (`agx-orin.home:8080`).
4. `history_budget.py` trims context to fit the target tier's window.
5. For knowledge-augmented responses, `raphael-rag` on `agx-orin:8002` queries Qdrant (`:6333`) and injects retrieved chunks into the prompt.

### Infrastructure as Code

The `homelab-iac` repo maintains `inventory.json` (auto-discovered node state) and `profile_infra.yaml` (operator-defined intent). Drift detection compares defined vs. detected states. Future roles like `vision-inference` and `ml-offload` are declared on `agx-orin` but not yet active.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp and llama-server. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4 bits, reducing VRAM usage at some quality cost. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 is lightweight triage, Tier-1 handles mid-complexity coding, Tier-2 performs deep strategic reasoning. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request — it does not run inference itself. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt to ground the model's response. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **llama-server** | The HTTP server from llama.cpp that hosts a GGUF model and exposes an OpenAI-compatible API. |
| **Drift** | The difference between an operator's defined intent (`profile_infra.yaml`) and a node's detected actual state. |
| **Unified memory** | On Jetson devices, CPU

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:10 PM EST.*
