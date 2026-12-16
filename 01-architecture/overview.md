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

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its detected status is currently `unreachable` (drift: present). `maynard-Z170N-Gaming-5` is fully aligned — defined and detected roles match, with `qwen2.5-coder-7b` confirmed loaded on port 8080.

The `inventory.json` file is the machine-observed source of truth, refreshed by discovery. It records hostname, IP, OS, hardware specs, GPU presence, Docker availability, and last-seen timestamps for every node.

## Deployment & Wiring

### Service Ports

Each GPU node runs `llama-server` as a systemd unit. The RAG stack on `agx-orin` adds Qdrant and the `raphael-rag` API.

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8080 | `llama-server.service` |
| `orin-nano` | Router | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | `llama-server.service` |
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the task and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected model's context isn't truncated.
5. The request is dispatched to the appropriate `llama-server` endpoint via the URLs defined in `config.py`.
6. For knowledge-augmented responses, `raphael-rag` queries Qdrant on `agx-orin` and injects retrieved chunks into the prompt.

### Infrastructure as Code

The `homelab-iac` repository maintains `profile_infra.yaml` with a three-state model per node:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

Drift is computed by comparing defined vs. detected states. Currently `agx-orin` shows drift (defined: active, detected: unreachable), while `maynard-Z170N-Gaming-5` and `orin-nano` report no drift.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size; a model must fit entirely in VRAM (or unified memory) to run. |
| **GGUF** | A file format for storing quantized large language models, used by the `llama.cpp` ecosystem. Models are split into `.gguf` files that `llama-server` loads. |
| **llama-server** | The HTTP server component of `llama.cpp` that hosts a GGUF model and exposes an OpenAI-compatible API (e.g., `/v1/chat/completions`). |
| **Qdrant** | An open-source vector database used to store embeddings for retrieval-augmented generation. Runs on port 6333. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector store and injected into the prompt before inference, grounding the model's answer in real data. |
| **Tier-0 / Tier-1 / Tier-2** | The three levels of the asymmetric architecture. Tier-0 is the smallest, fastest model for triage. Tier-1 handles mid-com

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:03 AM EST.*
