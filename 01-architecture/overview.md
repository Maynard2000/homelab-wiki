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
| `ORIN_NANO_MODEL` | Qwen2.5-3B-Instruct-Q4_K_M.gguf | Tier-0 model path |
| `Z170N_MODEL` | qwen2.5-coder-7b | Tier-1 model ID |
| `ORIN_MODEL` | Qwen4-35B-A3B-UD-IQ4_XS (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `config.py` also supports `EXTRA_LLM_NODES` — a JSON-encoded list of additional inference backends, each with an `id` and `url`, parsed by `get_extra_llm_nodes()`. This allows dynamic scaling without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which tracks each node's **defined roles**, **detected state**, and **future plans**. For example, `agx-orin` is defined as `tier-2-deep-strategist` and `edge-ai-worker`, with future roles for `vision-inference` and `ml-offload`. The profile also records **drift** — currently `agx-orin` shows drift because its defined status is `active` but detected status is `unreachable` (last seen offline 2026-12-11).

## Deployment & Wiring

Each tier runs `llama-server` as a systemd unit. The service map across the three GPU nodes:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8085 | llama-server.service |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | llama-server.service |
| `agx-orin` | llama-server (Tier-2) | 8080 | llama-server.service |
| `agx-orin` | raphael-rag | 8002 | raphael-rag.service |
| `agx-orin` | Qdrant | 6333 | qdrant.service |

All three GPU nodes run Ubuntu (22.04.5 LTS for the Jets, 26.04.1 LTS for the Z170N) with `systemd` init. The `ai-master` control plane also runs Ubuntu 26.04.1 with Docker enabled.

**Request flow:**

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the task and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected tier doesn't overflow its VRAM.
5. For knowledge-augmented responses, `raphael-rag` on `agx-orin` queries Qdrant (port 6333) and returns relevant chunks.
6. The inference server (`llama-server`) generates the response, which flows back through the control plane.

**Node hardware summary:**

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` | i5-8500T @ 2.10 GHz | 15 GB | none |
| `orin-nano` | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `maynard-Z170N` | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `agx-orin` | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

The Tier-2 model (`Qwen4-35B-A3B`) is split across two GGUF shards (`00001-of-00002`), stored under `/opt/models/UD-IQ4_XS/` on `agx-orin`. The Tier-0 model uses a Q4_K_M quantization at `/opt/models/`. Tier-1 runs `qwen2.5-coder-7b` directly by model name, with the server resolving the path internally.

The `profile_infra.yaml` state semantics distinguish three categories: **defined** (operator-authored intent, authoritative), **detected** (machine-observed reality, read-only), and **future** (planned work, excluded from drift calculations). This three-state model lets the homelab track what *should* be running versus what *is* running, making drift visible at a glance.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:37 AM EST.*
