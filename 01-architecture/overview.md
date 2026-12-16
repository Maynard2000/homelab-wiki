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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file at the project root via `python-dotenv`. Key environment variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` | Tier-2 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M` | Tier-0 GGUF path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `maynard-Z170N-Gaming-5` is defined as `tier-1-fast-tactician` with a single `llama-server` service on port 8080 running `qwen2.5-coder-7b`.

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference endpoints (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`.

## Deployment & Wiring

### Service Ports

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | `llama-server.service` |
| `agx-orin` (`192.168.1.42`) | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` (`192.168.1.42`) | qdrant | 6333 | `qdrant.service` |
| `orin-nano` (`192.168.1.41`) | router | 8085 | — |
| `orin-nano` (`192.168.1.41`) | STT | 8001 | — |
| `orin-nano` (`192.168.1.41`) | TTS | 8880 | — |
| `orin-nano` (`192.168.1.41`) | mapper | 8003 | — |
| `maynard-Z170N` (`192.168.1.40`) | llama-server | 8080 | — |

All three GPU nodes run **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml` and managed via standard `systemctl` units. The `agx-orin` node currently shows **drift**: defined as `active` but detected as `unreachable` (last seen 2026-12-11).

### Control Plane Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so multi-turn conversations don't overflow the target model's limits.
5. The RAG pipeline on `agx-orin` (port 8002) can inject retrieved context from Qdrant (port 6333) before inference.

### Infrastructure as Code

The `homelab-iac` repository maintains `profile_infra.yaml` with a three-state model per node:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

Drift is computed by comparing `defined` vs. `detected` states. The `inventory.json` file serves as the single source of truth for node IPs, hardware specs, and MAC addresses, referenced by `profile_infra.yaml` via `${INVENTORY.*}` variable interpolation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|------|---------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for quantized large language models designed for use with `llama.cpp` and compatible servers. |
| **Q4_K_M / IQ4_XS** | Quantization schemes — 4-bit weight compression variants that reduce VRAM usage at some quality cost. |
| **MoE (A3B)** | Mixture-of-Experts — a model architecture where only a subset of parameters activates per token; "A3B"

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:18 AM EST.*
