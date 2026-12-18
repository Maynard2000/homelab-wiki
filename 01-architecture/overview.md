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
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `maynard-Z170N-Gaming-5` node is defined as `tier-1-fast-tactician` with a `llama-server` on port 8080 running `qwen2.5-coder-7b`.

The `inventory.json` file provides the machine-observed reality — hostname, IP, hardware specs, OS, and online/offline status — refreshed by discovery. The state semantics distinguish three layers: **defined** (operator-authored intent, authoritative), **detected** (machine-observed, read-only), and **future** (planned work, excluded from drift calculations).

## Deployment & Wiring

### Service Ports

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |
| `orin-nano` | router | 8085 | (router service) |
| `orin-nano` | STT | 8001 | (speech-to-text) |
| `orin-nano` | TTS | 8880 | (text-to-speech) |
| `orin-nano` | mapper | 8003 | (network mapper) |

All inference nodes run **systemd** services. The `agx-orin` node currently shows drift: its defined status is `active` but detected status is `unreachable` (last seen offline 2026-12-11). The `maynard-Z170N-Gaming-5` node shows no drift — defined and detected states both report `active` with `qwen2.5-coder-7b` loaded on port 8080.

### Control Plane Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the prompt and dispatches to Tier-1 (`z170n.home`) or Tier-2 (`agx-orin.home:8080`).
4. `history_budget.py` manages context window allocation so that multi-turn conversations don't exceed a tier's memory.
5. RAG context is fetched from `raphael-rag` (`agx-orin:8002`), which queries Qdrant (`agx-orin:6333`).

### Infrastructure as Code

The `homelab-iac` repository maintains `profile_infra.yaml` as the authoritative intent file. It references `inventory.json` for live node data and uses variable interpolation (e.g., `${INVENTORY.agx-orin.ip}`) to avoid hardcoding addresses. Future planned services — such as `vision-inference` and `ml-offload` on `agx-orin` — are declared under the `future` key and excluded from drift calculations until activated.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip. The bottleneck that limits which model size fits on a given node. |
| **GGUF** | A file format for quantized (compressed) language models used by llama.cpp and llama-server. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt so the model has up-to-date context. |
| **Qdrant** | An open-source vector database that stores embeddings and performs similarity search; runs on `agx-orin` port 6333. |
| **llama-server** | The HTTP server from llama.cpp that loads a GGUF model and exposes an OpenAI-compatible API. |
| **Tier-0 / Tier-1

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:58 AM EST.*
