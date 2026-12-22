# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson [AGX Orin](/glossary#agx-orin) (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

| Tier | Role | Model | Node |
|------|------|-------|------|
| Tier-0 | Fast triage & routing | Qwen2.5-3B-Instruct | `orin-nano` (`192.168.1.41`) |
| Tier-1 | Fast tactician | Qwen2.5-Coder-7B | `maynard-Z170N-Gaming-5` (`192.168.1.40`) |
| Tier-2 | Deep strategist | Qwen4-35B-A3B | `agx-orin` (`192.168.1.42`) |

The control plane — `lab-runner` — runs on `ai-master` (`192.168.1.20`, Intel i5-8500T, 15 GB RAM, no GPU) and orchestrates:

- **Capability gating** (`capability_gate.py`): determines whether a request needs escalation beyond Tier-0.
- **Router triage** (`router_triage.py`): classifies incoming prompts and dispatches to the correct inference backend.
- **History budget** (`history_budget.py`): manages context window allocation across tiers.
- **RAG pipeline** (`raphael-rag` on `agx-orin` port 8002): retrieves relevant context from a Qdrant vector store (port 6333 on `agx-orin`).

## Configuration & Components

All model paths, host addresses, and port assignments are centralized in `config.py` on `ai-master`, which reads from a `.env` file and falls back to sensible defaults. Key environment variables:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home:8080/v1` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

Infrastructure intent is declared in `profile_infra.yaml`, which tracks each node's **defined** (operator-authored) vs. **detected** (machine-observed) state, plus **future** planned roles excluded from drift calculations. The `inventory.json` file provides the live node registry with IP addresses, hardware specs, OS details, and online/offline status.

### Auxiliary Services

Beyond the three inference tiers, `orin-nano` hosts several supporting services:

- **[STT](/glossary#stt)** (Speech-to-Text) on port 8001 — audio transcription endpoint
- **[TTS](/glossary#tts)** (Text-to-Speech) on port 8880 — speech synthesis endpoint
- **Mapper** on port 8003 — network/service mapping utility

The `agx-orin` node also has a planned **vision model** service (future role: `vision-inference`) and an ML offload capability, both currently marked as on-demand.

## Deployment & Wiring

### Ports & Endpoints

| Service | Host | Port | Unit |
|---------|------|------|------|
| llama-server (Tier-2) | `agx-orin` | 8080 | `llama-server.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| Qdrant vector DB | `agx-orin` | 6333 | `qdrant.service` |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | 8080 | `llama-server.service` |
| Router (Tier-0) | `orin-nano` | 8085 | — |
| STT | `orin-nano` | 8001 | — |
| TTS | `orin-nano` | 8880 | — |
| Mapper | `orin-nano` | 8003 | — |

All three inference nodes run `llama-server` as a systemd unit (`llama-server.service`) in an **enabled** state. The `agx-orin` additionally runs `qdrant.service` and `raphael-rag.service`, both enabled and confirmed running.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `agx-orin` | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the appropriate `llama-server` endpoint (Tier-0 at `:8085`, Tier-1 at `:8080`, or Tier-2 at `:8080`).
6. For knowledge-augmented responses, `raphael-rag` queries Qdrant on `agx-orin` and injects retrieved context.

### Drift Monitoring

`profile_infra.yaml` maintains a three-state model per node: **defined** (what the operator intends), **detected** (what's actually running), and **future** (planned but not yet deployed). Drift is calculated by comparing defined vs. detected states. Currently all three GPU nodes report `drift: none`, meaning the running services match the declared intent exactly.

The `config.py` also supports dynamic node discovery via the `EXTRA_LLM_NODES` environment variable, which accepts a JSON array of `{id, url}` objects — useful for adding inference backends without modifying core configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU. The primary constraint for model size. |
| **RAG** | Retrieval-Augmented Generation

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:53 PM EST.*
