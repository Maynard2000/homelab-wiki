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
|----------|----------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `maynard-Z170N-Gaming-5` node is defined with role `tier-1-fast-tactician` and `bare-metal-inference`, running `llama-server` on port 8080 with model `qwen2.5-coder-7b`.

An `EXTRA_LLM_NODES` environment variable allows adding additional inference backends as a JSON array of `{id, url}` objects, parsed by `get_extra_llm_nodes()` in `config.py`.

## Deployment & Wiring

### Service Ports

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | — |

All GPU nodes use **systemd** for service management. The `profile_infra.yaml` tracks each service's `state` (enabled/disabled) and detects drift between defined intent and observed reality.

### Node Inventory

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T, x86_64 | 15 GB | none |
| `maynard-Z170N` (`192.168.1.40`) | i7-6700K, x86_64 | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX, aarch64 | 15.3 GB | Orin nvgpu |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin, aarch64 | 30 GB | Orin nvgpu |

The `ai-master` node has no GPU and serves exclusively as the control plane. The three GPU nodes each run `llama-server` (or equivalent) as a systemd unit, exposing an OpenAI-compatible `/v1` API.

### Drift & Future Roles

`profile_infra.yaml` maintains a three-state model per node: **defined** (operator intent), **detected** (observed reality), and **future** (planned work). Currently, `agx-orin` shows drift — it is defined as active but detected as unreachable. Future roles include `vision-inference` and `ml-offload` on `agx-orin`, and `code-scout` on `maynard-Z170N`.

The `inventory.json` file is the authoritative source for node metadata (hostname, IP, MAC, hardware specs, Docker availability, last-seen timestamps) and is consumed by `profile_infra.yaml` via `${INVENTORY.*}` variable interpolation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **GGUF** | A binary file format for llama.cpp models, storing quantized weights and metadata. |
| **Q4_K_M / IQ4_XS** | Quantization schemes — 4-bit weight compression with varying quality/size tradeoffs. |
| **llama-server** | The HTTP server built into llama.cpp that exposes an OpenAI-compatible chat API. |
| **RAG

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:01 AM EST.*
