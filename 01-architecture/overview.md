# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson AGX Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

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

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory. Environment variables are loaded from a `.env` file via `python-dotenv`. Key configuration entries:

| Variable | Default | Purpose |
|----------|---------|---------|
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS…gguf` | Tier-2 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model ID |
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference |
| `Z170N_LLM_URL` | `http://z170n.home:8080/v1` | Tier-1 inference |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's roles, services, and hardware specs. It uses a three-state semantics model: **defined** (operator-authored intent), **detected** (machine-observed reality), and **future** (planned work excluded from drift calculations). This lets the infrastructure layer track drift between desired and actual state.

Each inference node runs `llama-server` as a systemd unit. The AGX Orin serves the Qwen4-35B-A3B model in a two-part GGUF split (`00001-of-00002`). The Z170N desktop serves Qwen2.5-Coder-7B. The Orin NX runs a router instance on port 8085 alongside its 3B model.

Additional services on `orin-nano` include speech-to-text (port 8001), text-to-speech (port 8880), and a mapper service (port 8003). The AGX Orin also exposes a vision endpoint on port 8082 (planned/on-demand).

## Deployment & Wiring

### Port Map

| Host | Service | Port |
|------|---------|------|
| `agx-orin` (`192.168.1.42`) | llama-server (Tier-2) | 8080 |
| `agx-orin` | raphael-rag | 8002 |
| `agx-orin` | Qdrant vector DB | 6333 |
| `maynard-Z170N-Gaming-5` (`192.168.1.40`) | llama-server (Tier-1) | 8080 |
| `orin-nano` (`192.168.1.41`) | llama-server (Tier-0) | 8080 |
| `orin-nano` | Router endpoint | 8085 |
| `orin-nano` | STT service | 8001 |
| `orin-nano` | TTS service | 8880 |
| `orin-nano` | Mapper | 8003 |

### Systemd Units

All inference backends run as systemd services (all nodes use `systemd` init). The declared units per `profile_infra.yaml`:

- **`llama-server.service`** — present on all three GPU nodes, state `enabled`, detected `running`.
- **`raphael-rag.service`** — on `agx-orin`, port 8002, state `enabled`.
- **`qdrant.service`** — on `agx-orin`, port 6333, state `enabled`.

### Infrastructure as Code

The `homelab-iac` repository maintains `inventory.json` (auto-discovered node metadata) and `profile_infra.yaml` (operator-declared intent). The `lab-runner` tools include a wiki planner (`_wiki_planner.py`) that watches configuration files and triggers RAG queries when changes are detected. Playbooks reference `profile_infra.yaml` and `inventory.json` as authoritative sources for node addressing and service state.

### Request Flow

1. A prompt arrives at the control plane on `ai-master`.
2. `capability_gate.py` assesses complexity — simple queries stay at Tier-0.
3. `router_triage.py` classifies the task and selects the target tier.
4. `history_budget.py` allocates context window space.
5. The request is forwarded to the appropriate `llama-server` endpoint.
6. If retrieval is needed, `raphael-rag` queries Qdrant on `agx-orin` and injects context before inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp. |
| **Q4_K_M / IQ4_XS** | Quantization schemes that compress model weights to ~4-bit precision, reducing memory usage at some quality cost. |
| **Tier** | A capability level in the architecture; higher tiers run larger models on more capable hardware. |
| **Control plane** | The orchestration layer (lab-runner) that routes requests without performing inference itself. |
| **RAG** | Retrieval-Augmented Generation

---
*Curated by Raphael from Git + RAG on 2026-12-23 02:52 PM EST.*
