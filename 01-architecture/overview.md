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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root. Key configuration variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 triage model |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 coding model |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 strategist model |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `config.py` also supports `EXTRA_LLM_NODES` — a JSON-encoded environment variable for adding additional inference backends at runtime without code changes. Each entry requires an `id` and `url` field.

Infrastructure intent is declared in `profile_infra.yaml`, which tracks each node's **defined roles**, **detected state**, and **future plans**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, with future plans for `vision-inference` and `ml-offload`. The profile also tracks **drift** — the gap between defined intent and detected reality. Currently `agx-orin` shows drift: it is defined as `active` but detected as `unreachable`.

## Deployment & Wiring

### Service Ports

Each GPU node runs a `llama-server` systemd unit serving an OpenAI-compatible API:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | (router endpoint) |
| `orin-nano` | STT | 8001 | (speech-to-text) |
| `orin-nano` | TTS | 8880 | (text-to-speech) |
| `orin-nano` | mapper | 8003 | (network mapper) |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |

All three GPU nodes use systemd for service management. The `agx-orin` and `orin-nano` nodes also run Docker for containerized workloads.

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If not, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected model's context isn't wasted.
5. For knowledge-heavy prompts, the RAG pipeline at `agx-orin:8002` retrieves relevant chunks from Qdrant (`agx-orin:6333`) before inference.
6. The response is returned through the control plane.

### Node Status

Per `inventory.json` (last updated 2026-12-13):

| Node | IP | Status | Last Seen |
|------|----|--------|-----------|
| `ai-master` | `192.168.1.20` | online | 2026-12-13 |
| `maynard-Z170N` | `192.168.1.40` | online | 2026-12-13 |
| `orin-nano` | `192.168.1.41` | online | 2026-12-13 |
| `agx-orin` | `192.168.1.42` | **offline** | 2026-12-11 |

`agx-orin` is currently offline (last seen 2026-12-11), which means Tier-2 inference and the RAG pipeline are unavailable until it comes back online.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp. |
| **Q4_K_M / UD-IQ4_XS** | Quantization schemes — methods to compress model weights into fewer bits, trading slight accuracy for memory savings. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 is fast/cheap triage, Tier-2 is deep/slow reasoning. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request. |
| **RAG** | Retrieval-Aug

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:33 AM EST.*
