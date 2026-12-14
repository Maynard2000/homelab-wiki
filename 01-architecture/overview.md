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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which loads from a `.env` file via `python-dotenv`. Key environment variables and their defaults:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…` | Tier-2 GGUF path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 GGUF path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference API |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference API |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The config also supports a dynamic `EXTRA_LLM_NODES` variable (JSON array of `{id, url}` objects) for adding inference backends without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which defines each node's **roles** (e.g., `tier-2-deep-strategist`, `tier-1-fast-tactician`), **services** (name, port, systemd unit, state), and **drift status** comparing defined intent against detected reality. The `inventory.json` file provides the machine-observed truth — hostname, IP, hardware specs, OS, and online/offline status — refreshed by periodic discovery.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` (`192.168.1.20`) | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

## Deployment & Wiring

### Ports & Services

Each inference node runs `llama-server` as a systemd unit. The service map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | (detected running) |
| `orin-nano` | router | 8085 | (router endpoint) |
| `orin-nano` | STT | 8001 | (audio transcription) |
| `orin-nano` | TTS | 8880 | (audio synthesis) |
| `orin-nano` | mapper | 8003 | (network mapper) |

All services on `agx-orin` and `orin-nano` are managed via **systemd** and marked `enabled` in `profile_infra.yaml`. The `maynard-Z170N-Gaming-5` node runs bare-metal (no Docker) with `llama-server` detected as active on port 8080 serving `qwen2.5-coder-7b`.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates complexity — simple queries stay on Tier-0.
3. `router_triage.py` classifies the task and selects the target tier.
4. `history_budget.py` allocates context window space for the chosen model.
5. The request is dispatched to the appropriate `llama-server` endpoint via the URLs defined in `config.py`.
6. For knowledge-augmented responses, `raphael-rag` on `agx-orin:8002` queries Qdrant (`:6333`) and injects retrieved context.

### Drift & State Semantics

`profile_infra.yaml` tracks three state categories per node:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

Currently, `agx-orin` shows drift — defined as `active` but detected as `unreachable` (last seen offline on 2026-12-11). The other two inference nodes (`orin-nano`, `maynard-Z170N-Gaming-5`) show no drift.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip, used to

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:28 AM EST.*
