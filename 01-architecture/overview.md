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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory, with environment-specific overrides loaded from a `.env` file.

### Model Identifiers

| Tier | Config Variable | Model File |
|------|----------------|------------|
| Tier-0 | `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| Tier-1 | `Z170N_MODEL` | `qwen2.5-coder-7b` |
| Tier-2 | `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

### Service Endpoints

Each tier exposes an OpenAI-compatible API via `llama-server`. The control plane reaches them through these URLs:

| Service | URL | Node |
|---------|-----|------|
| Tier-0 Router | `http://orin-nano.home:8085/v1` | `orin-nano` |
| Tier-1 LLM | `http://z170n.home` (port 8080) | `maynard-Z170N-Gaming-5` |
| Tier-2 LLM | `http://agx-orin.home:8080/v1` | `agx-orin` |
| RAG API | `http://agx-orin.home:8002` | `agx-orin` |
| Vision | `http://agx-orin.home:8082/v1/chat/completions` | `agx-orin` |
| STT | `http://orin-nano.home:8001/v1/audio/transcriptions` | `orin-nano` |
| TTS | `http://orin-nano.home:8880/v1/audio/speech` | `orin-nano` |
| Mapper | `http://orin-nano.home:8003` | `orin-nano` |

The `config.py` also supports **extra LLM nodes** via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), allowing dynamic scaling without code changes.

### Infrastructure Profile

The `profile_infra.yaml` file in `homelab-iac` declares each node's roles, services, and expected state. It uses a three-state model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

All three [GPU](/glossary#gpu) nodes currently show **zero drift** — defined roles match detected roles exactly.

## Deployment & Wiring

### Ports & Services

Each node runs `llama-server` as a systemd unit. The full service map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | (inventory-defined) |
| `orin-nano` | llama-server | 8085 | (inventory-defined) |

All services on `agx-orin` are **enabled** (start on boot) and **running**. The `maynard-Z170N-Gaming-5` runs bare-metal (no Docker), while `agx-orin` and `orin-nano` have Docker available.

### Node Hardware Summary

| Node | CPU | RAM | GPU |
|------|-----|-----|-----|
| `ai-master` | i5-8500T @ 2.10 GHz | 15 GB | none |
| `maynard-Z170N-Gaming-5` | i7-6700K @ 4.00 GHz | 15.1 GB | GTX 1080 Ti |
| `orin-nano` | ARM (Orin NX) | 15.3 GB | Orin nvgpu |
| `agx-orin` | ARM (AGX Orin) | 30 GB | Orin nvgpu |

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is forwarded to the appropriate `llama-server` endpoint.
6. For knowledge-intensive prompts, `raphael-rag` queries Qdrant on `agx-orin` and injects retrieved context before inference.

### SSH & Access

The control plane connects to nodes via SSH using credentials from `SSH_USER` and `SSH_KEY_PATH` in `config.py`. Hostnames resolve via `.home` mDNS (e.g., `agx-orin.home`, `orin-nano.home`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary bottleneck for LLM inference size. |
| **AGX Orin** | NVIDIA Jetson AGX Orin — a compact ARM-based edge AI computer with 30 GB unified memory and integrated GPU. |
| **Orin NX** | NVIDIA Jetson Orin NX — a

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:40 PM EST.*
