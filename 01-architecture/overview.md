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
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `get_extra_llm_nodes()` function in `config.py` supports dynamic node discovery via the `EXTRA_LLM_NODES` JSON environment variable, allowing additional inference backends to be registered at runtime without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which tracks each node's **defined roles**, **detected state**, and **future plans**. For example, `agx-orin` is defined as `tier-2-deep-strategist` and `edge-ai-worker`, with future roles of `vision-inference` and `ml-offload`. Drift detection compares defined vs. detected state — currently `agx-orin` shows drift (defined: active, detected: unreachable).

## Deployment & Wiring

### Service Ports

Each GPU node runs `llama-server` as a systemd unit. The full service map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8085 | `llama-server.service` |
| `orin-nano` | STT (speech-to-text) | 8001 | — |
| `orin-nano` | TTS (text-to-speech) | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | `llama-server.service` |
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `ai-master` | PXE HTTP | 8081 | — |

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates complexity. Simple queries stay on Tier-0 (`orin-nano:8085`).
3. `router_triage.py` classifies the prompt — coding tasks escalate to Tier-1 (`z170n.home:8080`), deep reasoning to Tier-2 (`agx-orin.home:8080`).
4. `history_budget.py` allocates context window tokens so multi-turn conversations don't overflow the target tier's memory.
5. Before dispatch, `raphael-rag` (port 8002) queries Qdrant (port 6333) for relevant documents, injecting retrieved context into the prompt.

### Node Hardware Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | Intel i5-8500T | 15 GB | None |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `maynard-Z170N` (`192.168.1.40`) | Intel i7-6700K | 15.1 GB | GTX 1080 Ti |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

All GPU nodes run Ubuntu (22.04 or 26.04) with systemd. The `ai-master` control plane also uses systemd and has Docker available for containerized tooling. `maynard-Z170N` runs bare-metal inference without Docker.

### Current Drift Status

Per `profile_infra.yaml`, `agx-orin` is currently **offline** (last seen 2026-12-11) with drift flagged: its defined state is `active` but detected state is `unreachable`. Tier-1 (`maynard-Z170N`) and Tier-0 (`orin-nano`) are both online with no drift.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The hard constraint that limits which model fits on which node. |
| **GGUF** | A file format for storing quant

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:20 PM EST.*
