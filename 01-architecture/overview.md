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

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (split GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference URL |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference URL |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The config also exposes `STT_URL` (speech-to-text on `orin-nano:8001`), `TTS_URL` (text-to-speech on `orin-nano:8880`), `VISION_URL` (vision inference on `agx-orin:8082`), and `MAPPER_URL` (network mapper on `orin-nano:8003`). An `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference backends, each with an `id` and `url`, allowing dynamic scaling without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which references `inventory.json` as its source of truth. The profile defines **roles** per node (e.g., `tier-2-deep-strategist`, `tier-1-fast-tactician`), **services** with ports and systemd units, and tracks **drift** between defined intent and detected reality. For example, `agx-orin` currently shows drift: its defined status is `active` but detected status is `unreachable`.

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` (`192.168.1.41`) | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` (`192.168.1.40`) | llama-server (Tier-1) | 8080 | `llama-server.service` |
| `agx-orin` (`192.168.1.42`) | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Vision | 8082 | — |

### Systemd & State Management

All GPU nodes use **systemd** as their init system. The `profile_infra.yaml` declares each service with a `state: enabled` flag, meaning the unit is configured to start on boot. The `llama-server.service` on `maynard-Z170N` is confirmed running with model `qwen2.5-coder-7b` loaded on port 8080. On `agx-orin`, the loaded model is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (a split GGUF requiring both shards).

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 suffices.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is dispatched to the appropriate `llama-server` endpoint via the URLs defined in `config.py`.
6. For knowledge-augmented responses, `raphael-rag` on `agx-orin:8002` queries Qdrant (`:6333`) and injects retrieved context.

### Infrastructure as Code

The `homelab-iac` repository maintains `inventory.json` (machine-discovered node state) and `profile_infra.yaml` (operator-authored intent). The wiki planner (`_wiki_planner.py`) watches key files like `config.py`, `profile_infra.yaml`, and `profile_user.yaml` for changes, triggering RAG-indexed documentation updates. Playbooks reference these profiles to detect drift — for instance, `agx-orin` is currently flagged with `drift: present` because it is offline despite being defined as active.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **GGUF** | A quantized model file format used by llama.cpp for efficient CPU/GPU inference. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:07 PM EST.*
