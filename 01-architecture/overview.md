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
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `…/Qwen4-35B-A3B-UD-IQ4_XS-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its status currently shows `drift: present` (last seen offline on 2026-12-11). `maynard-Z170N-Gaming-5` shows `drift: none` with `qwen2.5-coder-7b` loaded and running on port 8080.

An `EXTRA_LLM_NODES` env var (JSON array) allows dynamic registration of additional inference backends without code changes — each entry requires an `id` and `url` key.

## Deployment & Wiring

### Ports & Services

Each GPU node runs `llama-server` (or equivalent) as a systemd unit. The service map:

| Node | Service | Port | Unit Name |
|------|---------|------|-----------|
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |

All services on `agx-orin` are declared `enabled` in `profile_infra.yaml`. The Tier-1 node runs bare-metal (no Docker), while `orin-nano` and `agx-orin` both have Docker available.

### Systemd & Init

All three GPU nodes use **systemd** as their init system. The `llama-server.service` unit on `maynard-Z170N-Gaming-5` is confirmed running with model `qwen2.5-coder-7b` loaded on port 8080. On `agx-orin`, the loaded model is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (a multi-part GGUF split across two shards).

### Control Plane Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` trims context to fit the target model's window.
5. For knowledge-augmented prompts, `raphael-rag` on `agx-orin:8002` queries Qdrant (`:6333`) and injects retrieved chunks into the prompt.
6. The final request is dispatched to the selected node's `/v1/chat/completions` endpoint.

### Drift & Reconciliation

`profile_infra.yaml` tracks three states per node: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Drift is computed by comparing defined vs. detected. Currently `agx-orin` shows drift (unreachable), while `maynard-Z170N-Gaming-5` and `orin-nano` are in sync. The `lab-runner` discovery process refreshes detected state from `inventory.json`, which is updated via periodic probing (`live_util_probe.py`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|------|---------|
| **VRAM** | Video RAM — memory on a GPU chip, separate from system RAM. The primary constraint for model size. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp and llama-server. |
| **Q4_K_M / IQ4_XS** | Quantization schemes — methods to compress model weights into fewer bits, trading slight accuracy for much smaller memory footprint. |
| **RAG** | Retrieval-Augmented Generation — a technique where relevant documents are fetched from a vector

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:38 AM EST.*
