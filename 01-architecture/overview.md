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
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS-…gguf` | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its services include `qdrant` (port 6333), `raphael-rag` (port 8002), and `llama-server` (port 8080). The `maynard-Z170N-Gaming-5` is defined as `tier-1-fast-tactician` with a bare-metal `llama-server` on port 8080 running `qwen2.5-coder-7b`.

An `inventory.json` file provides machine-observed reality — hostname, IP, OS, hardware specs, GPU presence, Docker availability, and last-seen timestamps. The IaC layer uses `${INVENTORY.*}` variable interpolation to keep `profile_infra.yaml` in sync with discovered state.

## Deployment & Wiring

### Ports & Services

Each inference node runs `llama-server` (the llama.cpp HTTP server) on port **8080** by default. The Tier-0 node additionally exposes a **router** on port **8085** and auxiliary services:

| Service | Host | Port | Unit |
|---------|------|------|------|
| llama-server (Tier-2) | `agx-orin` | 8080 | `llama-server.service` |
| raphael-rag | `agx-orin` | 8002 | `raphael-rag.service` |
| Qdrant | `agx-orin` | 6333 | `qdrant.service` |
| llama-server (Tier-1) | `maynard-Z170N-Gaming-5` | 8080 | `llama-server.service` |
| Router (Tier-0) | `orin-nano` | 8085 | — |
| STT | `orin-nano` | 8001 | — |
| TTS | `orin-nano` | 8880 | — |
| Mapper | `orin-nano` | 8003 | — |

### Systemd Units

All three GPU nodes use **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml`, meaning they start on boot. The `agx-orin` node currently shows **drift**: its defined status is `active` but detected status is `unreachable` (last seen offline on 2026-12-11). The `maynard-Z170N-Gaming-5` shows **no drift** — defined and detected states match.

### Playbooks & IaC

The `homelab-iac` repository uses `profile_infra.yaml` as the authoritative intent document. The `lab-runner` tools (including `_wiki_planner.py`) reference this profile alongside `inventory.json` and `config.py` for automated discovery and wiki generation. The wiki planner tracks specific RAG queries per subject slug — for example, `"3-tier asymmetric inference architecture goals VRAM isolation control plane"` for the overview page, and `"llama-server Qwen2.5-3B Qwen2.5-Coder-14B Qwen4-35B-A3B ports VRAM unified memory"` for the inference-servers deep-dive.

### Request Flow

1. A prompt arrives at the `lab-runner` control plane on `ai-master`.
2. `capability_gate.py` assesses whether Tier-0 can handle the request.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the appropriate `llama-server` endpoint (or the Tier-0 router on `orin-nano:8085`).
6. For knowledge-augmented responses, `raphael-rag` on `agx-orin:8002` queries Qdrant (`agx-orin:6333`) and injects retrieved context.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip used to hold model weights during inference. |
| **IaC** | Infrastructure as Code — declaring server configs in version-controlled files rather than manual setup. |
| **RAG** |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:55 AM EST.*
