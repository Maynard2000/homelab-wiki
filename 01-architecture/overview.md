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

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory, with environment overrides loaded from a `.env` file. The key configuration variables are:

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

Infrastructure intent is codified in `profile_infra.yaml`, which declares each node's roles, services, and hardware specs. The file uses a three-state semantics model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work, excluded from drift calculations.

Each node's `status.drift` field compares defined vs. detected state. Currently all three GPU nodes report `drift: none`, meaning declared and observed states are in sync.

The `inventory.json` file (updated `2026-12-21`) serves as the single source of truth for node metadata — hostname, IP, OS, hardware, RAM, GPU, and Docker availability. The `profile_infra.yaml` references it via `${INVENTORY.<node>.<field>}` variable interpolation.

## Deployment & Wiring

Each inference tier runs a `llama-server` systemd unit on port **8080** (except Tier-0, which uses port **8085** for the router). The full service map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (router) | 8085 | systemd |
| `orin-nano` | STT (speech-to-text) | 8001 | systemd |
| `orin-nano` | TTS (text-to-speech) | 8880 | systemd |
| `orin-nano` | mapper | 8003 | systemd |
| `maynard-Z170N` | llama-server | 8080 | systemd |
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |

All services on `agx-orin` are declared `enabled` and detected `running`. The Tier-2 model loaded on `agx-orin` is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (a two-part GGUF split). Tier-1 on `maynard-Z170N` runs `qwen2.5-coder-7b` on port 8080.

The `lab-runner` on `ai-master` connects to all tiers via HTTP. It uses `ROUTER_URL` for Tier-0 dispatch, `Z170N_LLM_URL` for Tier-1, and `ORIN_LLM_URL` for Tier-2. The RAG pipeline is accessed via `RAG_URL` pointing to `raphael-rag` on `agx-orin:8002`, which queries the Qdrant vector store at `agx-orin:6333`.

Additional endpoints on `orin-nano` support voice I/O: STT on port 8001 (`/v1/audio/transcriptions`) and TTS on port 8880 (`/v1/audio/speech`). A vision endpoint is planned on `agx-orin` port 8082 (`VISION_URL`) but is not yet deployed.

The wiki planner (`_wiki_planner.py`) tracks architecture documentation as structured subjects with associated RAG queries, file watches, and slugs — ensuring documentation stays synchronized with infrastructure changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **GGUF** | A file format for storing quantized large language models, optimized for CPU/GPU hybrid inference with `llama.cpp`. |
| **Q4_K_M / UD-IQ4_XS** | Quantization schemes that compress model weights to ~4 bits, trading minor accuracy for drastically reduced memory usage. |
| **Tier-0 / Tier-1 / Tier-2** | Escalation levels: Tier-0 is fast/cheap triage, Tier-1 is mid-range coding, Tier-2 is deep reasoning with the largest model. |
| **Control plane** | The orchestration layer (`lab-runner`) that decides which tier handles a request — it does not run inference itself. |
| **Capability gate** | A decision function that checks whether

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:11 AM EST.*
