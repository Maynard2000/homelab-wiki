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

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory. Environment variables (loaded from `.env`) override defaults, making the system portable across environments.

### Model Identifiers

| Tier | Config Variable | Model Path / Identifier |
|------|----------------|------------------------|
| Tier-0 | `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| Tier-1 | `Z170N_MODEL` | `qwen2.5-coder-7b` |
| Tier-2 | `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

The Tier-2 model uses a **[UD-IQ4_XS](/glossary#ud-iq4-xs)** quantization split across two [GGUF](/glossary#gguf) shards — a format choice that fits the 35B-parameter model into the AGX Orin's 30 GB unified memory budget.

### Key Service URLs (from `config.py`)

| Service | URL | Host |
|---------|-----|------|
| Router (Tier-0) | `ROUTER_URL` | `orin-nano.home:8085` |
| Tier-2 LLM | `ORIN_LLM_URL` | `agx-orin.home:8080` |
| Tier-1 LLM | `Z170N_LLM_URL` | `z170n.home` |
| RAG API | `RAG_URL` | `agx-orin.home:8002` |
| Vision | `VISION_URL` | `agx-orin.home:8082` |
| STT | `STT_URL` | `orin-nano.home:8001` |
| TTS | `TTS_URL` | `orin-nano.home:8880` |
| Mapper | `MAPPER_URL` | `orin-nano.home:8003` |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference endpoints via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), enabling horizontal scaling without code changes.

### Infrastructure Profile

`profile_infra.yaml` declares each node's **defined** (operator-authored intent), **detected** (machine-observed reality), and **future** (planned) states. Drift is calculated by comparing defined vs. detected. All three GPU nodes currently show `drift: none`, meaning declared and actual states are in sync.

## Deployment & Wiring

### Ports & systemd Units

Each inference node runs `llama-server` as a systemd service. The infrastructure profile confirms all services are `enabled` and `running`:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N-Gaming-5` | llama-server | 8080 | (from inventory) |
| `orin-nano` | router | 8085 | (from config) |

### Node Hardware Summary

| Node | Hardware | RAM | GPU |
|------|----------|-----|-----|
| `ai-master` (`192.168.1.20`) | Intel i5-8500T | 15 GB | none |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | Intel i7-6700K | 15.1 GB | GTX 1080 Ti |
| `orin-nano` (`192.168.1.41`) | Jetson Orin NX | 15.3 GB | Orin (nvgpu) |
| `agx-orin` (`192.168.1.42`) | Jetson AGX Orin | 30 GB | Orin (nvgpu) |

### Request Flow

1. A request arrives at the control plane on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it alone.
3. If escalation is needed, `router_triage.py` classifies the prompt and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected tier doesn't exceed its memory budget.
5. For knowledge-augmented responses, `raphael-rag` queries Qdrant on `agx-orin:6333` and injects retrieved context into the prompt.
6. The inference backend (`llama-server`) generates the response, which flows back through the control plane.

### Playbooks & Automation

The `_wiki_planner.py` module defines watch lists that trigger re-indexing when key files change. For the architecture pages, watched files include `profile_infra.yaml`, `config.py`, `router_triage.py`, and `capability_gate.py`. This ensures documentation stays synchronized with infrastructure changes.

The `live_util_probe.py` utility queries GPU utilization and CPU load across nodes, feeding real-time telemetry into the control plane for load-aware routing decisions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video Random-Access Memory — dedicated memory on a GPU used to hold model

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:23 AM EST.*
