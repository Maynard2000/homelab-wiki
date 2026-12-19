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
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its detected status is currently `unreachable` (drift: present). `maynard-Z170N-Gaming-5` is fully aligned — defined and detected both show `tier-1-fast-tactician` with `qwen2.5-coder-7b` loaded on port 8080.

The `inventory.json` file provides the machine-observed truth: hostname, IP, OS, hardware specs, GPU presence, Docker availability, and last-seen timestamps. It is the authoritative source referenced by `profile_infra.yaml` via `${INVENTORY.<node>.<field>}` interpolation.

## Deployment & Wiring

Each inference tier runs `llama-server` (llama.cpp's OpenAI-compatible HTTP server) as a **systemd service**:

| Node | Service | Port | Unit File |
|------|---------|------|-----------|
| `orin-nano` (`192.168.1.41`) | llama-server (Tier-0) | 8085 | `llama-server.service` |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | llama-server (Tier-1) | 8080 | `llama-server.service` |
| `agx-orin` (`192.168.1.42`) | llama-server (Tier-2) | 8080 | `llama-server.service` |

Supporting services on `agx-orin`:

| Service | Port | Unit File |
|---------|------|-----------|
| Qdrant (vector DB) | 6333 | `qdrant.service` |
| raphael-rag | 8002 | `raphael-rag.service` |

Additional services on `orin-nano` include STT (port 8001), TTS (port 8880), and the mapper service (port 8003), all referenced in `config.py`.

The `lab-runner` on `ai-master` has no GPU and acts purely as the orchestration brain. It reaches out to each tier's `/v1/chat/completions` endpoint via HTTP. The `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference backends (each with `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`.

All three GPU nodes run **systemd** as their init system. `orin-nano` and `agx-orin` run Ubuntu 22.04.5 LTS on aarch64 with Docker enabled. `maynard-Z170N-Gaming-5` runs Ubuntu 26.04.1 LTS on x86_64 without Docker (bare-metal inference). The `profile_infra.yaml` state semantics distinguish between **defined** (operator-authored intent), **detected** (machine-observed reality), and **future** (planned work excluded from drift calculations).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip used to hold model weights during inference. |
| **GGUF** | A file format for llama.cpp models; stores quantized weights in a single (or sharded) file. |
| **llama-server** | The HTTP server built into llama.cpp that exposes an OpenAI-compatible API for running GGUF models. |
| **Qdrant** | An open-source vector database used for storing and querying embeddings in the RAG pipeline. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents/context before generating a response. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 is fast/lightweight triage, Tier-1 is mid-range coding, Tier-2 is deep reasoning. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request. |
| **Drift** | A mismatch between the *defined* desired state and the *detected* actual state of a node. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **aarch64 / x86_

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:23 AM EST.*
