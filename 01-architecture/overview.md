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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root. Key environment variables and their defaults:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` GGUF | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `config.py` also supports an `EXTRA_LLM_NODES` variable (JSON array) for adding additional inference backends at runtime without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which references `inventory.json` as the source of truth for node addresses, hardware specs, and service definitions. The profile tracks three state dimensions per node: **defined** (operator intent), **detected** (observed reality), and **future** (planned work), with drift calculated between defined and detected states.

## Deployment & Wiring

Each tier runs `llama-server` as a systemd service. The port map across the three GPU nodes:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8085 | `llama-server.service` |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | `llama-server.service` |
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |

All three GPU nodes use `systemd` for service management. The `orin-nano` and `agx-orin` run Ubuntu 22.04.5 LTS on aarch64; `maynard-Z170N-Gaming-5` runs Ubuntu 26.04.1 LTS on x86_64. Docker is enabled on both Jetsons but not on the Z170N desktop (bare-metal inference).

The `ai-master` control plane connects to each tier via the URLs defined in `config.py`. SSH access uses a configurable `SSH_USER` and key path. The `lab-runner` itself exposes a web interface (`web.py`) and a runner loop (`runner.py`) for processing requests.

**Current drift**: `agx-orin` is reported offline in `inventory.json` (last seen 2026-12-11) while `profile_infra.yaml` defines it as active — drift status is `present`. The Tier-2 node's loaded model is confirmed as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080. Tier-1 (`maynard-Z170N`) shows no drift: defined and detected states both report active with `qwen2.5-coder-7b` loaded.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|------|---------|
| **VRAM** | Video RAM — memory on a GPU chip, separate from system RAM. The primary constraint for model size. |
| **GGUF** | A file format for quantized large language models used by `llama.cpp` and `llama-server`. |
| **llama-server** | The HTTP server from `llama.cpp` that loads a GGUF model and exposes an OpenAI-compatible API. |
| **Qdrant** | An open-source vector database used for storing and querying embeddings in the RAG pipeline. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents/context before generating a response. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 is fastest/smallest (triage), Tier-2 is largest/deepest (strategist). |
| **Drift** | Mismatch between *defined* intent (what the operator wants) and *detected* reality (what's actually running). |
| **Unified memory** | On Jetson devices, CPU and GPU share the same physical RAM pool — no separate VRAM. |
| **STT / TTS** | Speech-to-Text and Text-to-Speech services running on `orin-nano`. |
| **aarch64 / x86_64** | CPU architectures: ARM 64-bit (Jetsons, Pi) vs. Intel/AMD

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:30 PM EST.*
