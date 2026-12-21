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
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-…` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval service |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` environment variable (JSON array of `{id, url}` objects), enabling horizontal scaling without code changes.

Infrastructure intent is declared in `profile_infra.yaml` (part of `homelab-iac`), which defines each node's roles, services, and expected state. The `inventory.json` file provides machine-observed reality — hostname, IP, hardware specs, OS, and online status — refreshed by discovery probes. The IaC profile uses a three-state model:

- **Defined**: operator-authored intent (authoritative).
- **Detected**: machine-observed reality (read-only, refreshed by discovery).
- **Future**: planned work (excluded from drift calculations).

Drift is computed by comparing `defined` vs. `detected` states. For example, `agx-orin` currently shows `drift: present` because its detected status is `unreachable` while its defined status is `active`.

## Deployment & Wiring

Each inference tier runs `llama-server` as a systemd service. The service topology:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | qdrant | 6333 | `qdrant.service` |
| `orin-nano` | router | 8085 | (router service) |
| `orin-nano` | STT | 8001 | (speech-to-text) |
| `orin-nano` | TTS | 8880 | (text-to-speech) |
| `orin-nano` | mapper | 8003 | (network mapper) |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |

All three GPU nodes run Ubuntu (22.04.5 LTS for Jetsons, 26.04.1 LTS for the Z170N desktop) with `systemd` as the init system. The `ai-master` control plane also runs Ubuntu 26.04.1 LTS with Docker enabled.

The `lab-runner` toolset is organized around a wiki planner (`_wiki_planner.py`) that defines subject slugs for automated documentation generation. Key architecture subjects include:

- `architecture/01-overview.md` — Homelab goals & 3-tier architecture overview.
- `architecture/02-rag-and-triage.md` — Tier-0 capability gate, context budget & RAG pipeline.
- `services/llama-inference-servers.md` — Service deep-dive on the three inference backends.

Each subject declares which source files it watches (e.g., `config.py`, `router_triage.py`, `profile_infra.yaml`) and a RAG query string for knowledge retrieval, enabling automated wiki curation via `curate_wiki.py`.

The `live_util_probe.py` utility provides real-time resource monitoring, reporting CPU core utilization and GPU status across nodes — essential for detecting VRAM pressure before it causes inference failures.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant context from a vector store before inference to improve answer quality. |
| **IaC** | Infrastructure as Code — declaring server configuration in version-controlled files rather than manual setup. |
| **TTL** | Time To Live — how long a cached or discovered value remains valid before refresh. |
| **STT** | Speech-to-Text — converting audio input to transcribed text. |
| **TTS** | Text-to-Speech — converting text output to spoken audio. |
| **GGUF** | A model file format optimized for `llama.cpp` inference, supporting quantization. |
| **Q4_K_M / IQ4_XS** | Quantization schemes — compressing model weights to fit in limited VRAM, trading some accuracy for memory savings. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`) in IaC. |
| **Control Plane** | The orchestration layer

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:44 PM EST.*
