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
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference URL |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference URL |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |
| `STT_URL` | `http://orin-nano.home:8001/v1/audio/transcriptions` | Speech-to-text |
| `TTS_URL` | `http://orin-nano.home:8880/v1/audio/speech` | Text-to-speech |
| `MAPPER_URL` | `http://orin-nano.home:8003` | Network mapper service |

The `get_extra_llm_nodes()` function in `config.py` allows dynamic addition of inference backends via the `EXTRA_LLM_NODES` JSON environment variable, enabling horizontal scaling without code changes.

Infrastructure intent is codified in `profile_infra.yaml`, which declares each node's **defined roles**, **services**, and **drift status**. The IaC repo (`~/homelab-iac`) uses `inventory.json` as the single source of truth for node metadata (hostname, IP, hardware specs, MAC address, Docker availability).

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map across the architecture:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | Router (Tier-0) | 8085 | — |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | llama-server | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |

### Systemd & Drift Detection

`profile_infra.yaml` tracks three states per node: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Drift is computed by comparing defined vs. detected. For example, `agx-orin` currently shows `drift: present` because its status is `unreachable` (last seen 2026-12-11), while its defined state is `active`. The `maynard-Z170N` node shows `drift: none` — its detected services and roles match defined intent exactly.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it.
3. If escalation is needed, `router_triage.py` classifies the task and selects Tier-1 or Tier-2.
4. `history_budget.py` allocates context window space so the selected model isn't overwhelmed.
5. For knowledge-grounded responses, `raphael-rag` queries Qdrant on `agx-orin` and injects retrieved chunks into the prompt.
6. The final request hits the appropriate `llama-server` endpoint and the response flows back through `lab-runner`.

### Playbooks & Automation

The wiki planner (`_wiki_planner.py`) defines watch groups that trigger regeneration when source files change. The architecture overview watches `profile_user.yaml`, `README.md`, and `config.py`. The inference server deep-dive watches `router_triage.py`, `config.py`, and `profile_infra.yaml`. This ensures documentation stays synchronized with infrastructure-as-code changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — memory on a GPU chip. The primary constraint for model size; larger models need more VRAM. |
| **GGUF** | A file format for storing quantized large language models, used by `llama.cpp` and `llama-server`. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4 bits, trading minor accuracy for large memory savings. |
| **IaC** | Infrastructure as Code — declaring server configs in version-controlled files (YAML/JSON) rather than manual setup. |
| **Drift** | The difference between what you *declared* a server should look like and what it *actually* looks like. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:19 AM EST.*
