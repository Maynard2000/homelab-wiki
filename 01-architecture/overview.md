# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids VRAM contention and lets each node specialize.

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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`, which reads from a `.env` file and falls back to sensible defaults. Key configuration variables:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `…/Qwen4-35B-A3B-UD-IQ4_XS-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

Infrastructure intent is codified in `profile_infra.yaml`, which declares each node's **defined roles**, **services**, and **drift status**. The `inventory.json` file provides machine-observed reality (hardware specs, OS, last-seen timestamps) refreshed by discovery. The state semantics distinguish three layers:

- **Defined**: operator-authored intent; authoritative.
- **Detected**: machine-observed reality; read-only, refreshed by discovery.
- **Future**: planned work; excluded from drift calculations.

The wiki planner (`_wiki_planner.py`) watches key files (`config.py`, `profile_infra.yaml`, `router_triage.py`) and triggers RAG queries to keep documentation in sync with infrastructure changes.

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map across the architecture:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` (`192.168.1.41`) | Router (Tier-0) | 8085 | — |
| `orin-nano` (`192.168.1.41`) | STT | 8001 | — |
| `orin-nano` (`192.168.1.41`) | TTS | 8880 | — |
| `orin-nano` (`192.168.1.41`) | Mapper | 8003 | — |
| `maynard-Z170N` (`192.168.1.40`) | llama-server | 8080 | `llama-server.service` |
| `agx-orin` (`192.168.1.42`) | llama-server | 8080 | `llama-server.service` |
| `agx-orin` (`192.168.1.42`) | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` (`192.168.1.42`) | Qdrant | 6333 | `qdrant.service` |

All three GPU nodes use `systemd` for init. The `orin-nano` and `agx-orin` run Ubuntu 22.04.5 LTS on aarch64; `maynard-Z170N-Gaming-5` runs Ubuntu 26.04.1 LTS on x86_64. Docker is enabled on both Jetsons but not on the Z170N desktop (bare-metal inference).

### Drift & Status

Per `profile_infra.yaml`, drift is tracked per node:

- **`maynard-Z170N-Gaming-5`**: drift **none** — defined and detected states match.
- **`agx-orin`**: drift **present** — defined as active, detected as unreachable (last seen offline 2026-12-11).
- **`orin-nano`**: registered and online.

### Control Plane Flow

A request enters `lab-runner` on `ai-master`. The `capability_gate.py` evaluates complexity. Simple queries stay on Tier-0 (`orin-nano:8085`). Coding tasks escalate to Tier-1 (`z170n.home:8080`). Deep reasoning or multi-step planning routes to Tier-2 (`agx-orin.home:8080`). The `history_budget.py` module ensures context windows don't overflow the target tier's memory. RAG context is fetched from `raphael-rag` (port 8002) backed by Qdrant (port 6333) on `agx-orin`.

### Future Services

The `profile_infra.yaml` declares planned-but-not-yet-deployed services:

- **`agx-orin`**: `vision-inference`, `ml-offload` roles; a `vision-model` service (on-demand).
- **`maynard-Z170N-Gaming-5`**: `code-scout` future role.

These appear under the `future` state key and are excluded from drift calculations until activated.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **RAG** | Retrieval-Aug

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:52 AM EST.*
