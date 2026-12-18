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
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` GGUF | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference API |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference API |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `llama-server` (port 8080), `raphael-rag` (port 8002), and `qdrant` (port 6333). The `maynard-Z170N-Gaming-5` node is defined as `tier-1-fast-tactician` with a `llama-server` service running `qwen2.5-coder-7b` on port 8080.

The `inventory.json` file is the machine-observed source of truth — refreshed by discovery — containing hostname, IP, hardware specs, OS, and online/offline status for every node. The `profile_infra.yaml` references it via `${INVENTORY.<hostname>.<field>}` interpolation, keeping hardware facts in one place.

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
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | — |

All GPU nodes use **systemd** for service management. The `profile_infra.yaml` tracks each service's `state` (enabled/disabled) and compares it against `detected` state to surface **drift** — when defined intent diverges from running reality.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the task and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected model isn't overwhelmed.
5. The request is dispatched to the appropriate `llama-server` endpoint (port 8080 on the target node).
6. For knowledge-augmented responses, `raphael-rag` on `agx-orin:8002` queries Qdrant (`agx-orin:6333`) and injects retrieved context.

### Infrastructure as Code

The `homelab-iac` repository maintains:

- **`inventory.json`** — auto-discovered node facts (read-only, refreshed by discovery).
- **`profile_infra.yaml`** — operator-authored intent (authoritative for roles, services, and expected state).
- **`config.py` + `.env`** — runtime configuration for `lab-runner`, loaded at startup.

State semantics follow a three-way model: **defined** (operator intent), **detected** (machine reality), and **future** (planned work excluded from drift calculations). This lets the operator see exactly where the lab has drifted from intended configuration.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip. Models must fit entirely in VRAM (or unified memory) to run fast. |
| **GGUF** | A file format for storing quantized (compressed) language models, used by llama.cpp and llama-server. |
| **Q4_K_M / IQ4_XS** | Quantization schemes — methods to shrink model weights to ~4 bits per parameter, trading slight accuracy for much smaller memory footprint. |
| **Tier-0 / Tier-1 / Tier-2** | Layers of the architecture: Tier-0 is the smallest/fastest model for triage; Tier-2 is the largest/deepest model for complex reasoning. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request — analogous to a network control plane that decides packet routing. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:23 PM EST.*
