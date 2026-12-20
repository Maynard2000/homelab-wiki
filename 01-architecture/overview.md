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

All model paths, host addresses, and service URLs are centralized in `lab-runner/config.py`. Environment-specific overrides live in a `.env` file co-located with the module. Key configuration variables:

| Variable | Default / Value | Purpose |
|----------|-----------------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` GGUF | Tier-2 deep model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 coding model |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 triage model |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `MAPPER_URL` | `http://orin-nano.home:8003` | Network mapper service |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), enabling horizontal scaling without code changes.

Infrastructure intent is declared in `profile_infra.yaml`, which maps each node's defined roles, services, and expected state. The `lab-runner` wiki planner (`_wiki_planner.py`) uses RAG queries against these profiles to auto-generate and curate documentation pages.

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map across the three tiers:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | `llama-server.service` |
| `orin-nano` | llama-server (Tier-0) | 8085 | router endpoint |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | mapper | 8003 | — |

### Systemd & State Management

All three GPU nodes use **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml` and monitored for drift. The `status` block in the profile tracks three states:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work, excluded from drift calculations.

Currently, `agx-orin` shows drift — its defined state is `active` but detected state is `unreachable` (last seen offline 2026-12-11). The `maynard-Z170N-Gaming-5` node shows no drift: defined and detected states both report `active` with `qwen2.5-coder-7b` loaded on port 8080.

### Roles & Future Expansion

Roles are declared per-node in `profile_infra.yaml`:

- **`agx-orin`**: `tier-2-deep-strategist`, `edge-ai-worker`. Future: `vision-inference`, `ml-offload`.
- **`maynard-Z170N-Gaming-5`**: `tier-1-fast-tactician`, `bare-metal-inference`. Future: `code-scout`.
- **`orin-nano`**: registered and active, serving as the Tier-0 triage and auxiliary services hub.

The `ai-master` node (`192.168.1.20`) runs no GPU workloads but hosts the `lab-runner` control plane, Docker, and serves as the orchestration brain. It communicates with all three tiers via HTTP APIs defined in `config.py`.

### Playbooks & Automation

The `lab-runner` toolchain includes `_wiki_planner.py` which defines subject slugs for automated documentation generation. Each subject specifies a RAG query, relevant source files, and watch paths for change detection. This enables the wiki to stay synchronized with infrastructure changes without manual updates.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to load model weights and run inference. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp and llama-server. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4 bits, reducing VRAM usage at some quality cost. |
| **Tier-0 / Tier-

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:59 AM EST.*
