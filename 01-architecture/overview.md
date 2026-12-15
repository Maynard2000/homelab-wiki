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

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` JSON environment variable, enabling horizontal scaling without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which tracks each node's **defined roles**, **detected state**, and **future plans**. For example, `agx-orin` is defined as `tier-2-deep-strategist` and `edge-ai-worker`, with future roles for `vision-inference` and `ml-offload`. The profile also records **drift** — currently `agx-orin` shows drift because its defined status is `active` but detected status is `unreachable`.

## Deployment & Wiring

Each tier node runs a `llama-server` systemd unit serving an OpenAI-compatible API on port 8080. The full service map:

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

**Request flow:**

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates complexity — simple queries stay at Tier-0 (`orin-nano`).
3. `router_triage.py` classifies the task: coding tasks escalate to Tier-1 (`maynard-Z170N-Gaming-5`), deep reasoning escalates to Tier-2 (`agx-orin`).
4. `history_budget.py` trims conversation history to fit the target model's context window.
5. For knowledge-augmented responses, `raphael-rag` on `agx-orin` queries Qdrant (port 6333) and injects retrieved chunks into the prompt.

**Node hardware summary:**

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T | 15 GB | none |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `maynard-Z170N` (`192.168.1.40`) | i7-6700K | 15.1 GB | GTX 1080 Ti |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

All inference nodes run Ubuntu (22.04 or 26.04) with `systemd` init. The `ai-master` control plane also runs Docker for containerized tooling. SSH access uses a dedicated key (`SSH_KEY_PATH` in config) with user `ubuntu`.

The `profile_infra.yaml` file serves as the single source of truth for Ansible playbooks and drift detection. It references `inventory.json` for live node discovery and tracks three states per node: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work excluded from drift calculations).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip used to hold model weights during inference. |
| **GGUF** | A file format for llama.cpp models; stores quantized weights in a single (or sharded) file. |
| **llama-server** | The HTTP server built into llama.cpp that exposes an OpenAI-compatible chat/completions API. |
| **Qdrant** | An open-source vector database used for storing and querying embeddings

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:33 AM EST.*
