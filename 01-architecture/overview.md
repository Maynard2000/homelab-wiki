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

All model paths, host addresses, and service URLs are centralized in `config.py` within the `lab-runner` directory. Environment-specific overrides are loaded from a `.env` file via `python-dotenv`. Key configuration variables:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

Additional services on `orin-nano` include speech-to-text (port 8001), text-to-speech (port 8880), and a mapper service (port 8003). The `EXTRA_LLM_NODES` environment variable accepts a JSON array of additional inference backends, each with an `id` and `url`, allowing horizontal scaling without code changes.

The infrastructure profile (`profile_infra.yaml`) declares each node's roles, services, and expected state. It tracks three state dimensions per node:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

Drift is computed by comparing `defined` against `detected`. For example, `agx-orin` currently shows drift — its defined status is `active` but detected status is `unreachable` (last seen offline on 2026-12-11).

## Deployment & Wiring

### Ports & Services

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N-Gaming-5` | llama-server (Tier-1) | 8080 | — |

All three inference nodes run `llama-server` as a systemd unit. The Tier-2 model on `agx-orin` is a multi-part GGUF (`00001-of-00002`), stored under `/opt/models/UD-IQ4_XS/`. The Tier-0 model is a single-file quantized GGUF at `/opt/models/`.

### Request Flow

1. A request arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected tier doesn't exceed its memory budget.
5. The RAG pipeline on `agx-orin` (port 8002) may inject retrieved context before inference.
6. The response streams back through `lab-runner` to the caller.

### Node Registration

Nodes are registered in `inventory.json` with hostname, IP, hardware specs, and status. The `profile_infra.yaml` references inventory values via `${INVENTORY.<node>.<field>}` interpolation, keeping a single source of truth. SSH access uses a configurable `SSH_USER` and key path. All three GPU nodes run Ubuntu (22.04.5 LTS for Jetsons, 26.04.1 LTS for x86_64 machines) with systemd init.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary bottleneck for LLM inference size. |
| **GGUF** | A quantized model file format used by llama.cpp for efficient CPU/GPU inference. |
| **Q4_K_M / IQ4_XS** | Quantization schemes — 4-bit weight compression with different precision trade-offs. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 is fastest/smallest, Tier-2 is deepest/largest. |
| **Control plane** | The orchestration layer (`lab-runner`) that routes requests without running inference itself. |
| **Capability gate** | Logic that decides if a prompt can be handled by a lower tier or needs escalation. |
| **Router triage** | Classification step that selects the correct inference backend for a given prompt. |
| **History budget** | Context window management — ensures conversation history fits within a tier's memory. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:00 PM EST.*
