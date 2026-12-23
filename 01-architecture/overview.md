# 3-Tier Asymmetric AI Architecture

## Purpose & Architecture

The homelab runs a **3-tier asymmetric inference architecture** that distributes AI workloads across three GPU-equipped nodes, each sized to its hardware's memory envelope. The core design principle is **VRAM isolation**: no single node can serve all workloads, so each tier runs a model matched to its available memory, and a **control plane** (`lab-runner`) routes requests by task complexity.

The architecture is *asymmetric* by necessity. The Jetson [AGX](/glossary#agx) Orin (30 GB unified memory) handles the largest model. The GTX 1080 Ti desktop handles mid-range coding tasks. The Jetson Orin NX handles lightweight triage, routing, and auxiliary services. This avoids [VRAM](/glossary#vram) contention and lets each node specialize.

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

All model paths, host addresses, and port assignments are centralized in `config.py` within the `lab-runner` directory, with environment-specific overrides loaded from a `.env` file. The configuration uses environment variables with sensible defaults so the system works out-of-box but remains flexible.

### Model Identifiers

Each tier's model is identified by a dedicated config variable:

| Variable | Model Path / Identifier |
|----------|------------------------|
| `ORIN_NANO_MODEL` | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| `Z170N_MODEL` | `qwen2.5-coder-7b` |
| `ORIN_MODEL` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

The Tier-2 model uses a **split [GGUF](/glossary#gguf)** (two shards), quantized with the UD-IQ4_XS method — a quantization scheme that balances quality and memory footprint for the AGX Orin's 30 GB envelope.

### Host & Service URLs

`config.py` defines the network topology for all inference and auxiliary endpoints:

| Service | URL Pattern | Node |
|---------|-------------|------|
| Tier-0 Router | `http://orin-nano.home:8085/v1` | `orin-nano` |
| Tier-1 LLM | `http://z170n.home:8080/v1` | `maynard-Z170N-Gaming-5` |
| Tier-2 LLM | `http://agx-orin.home:8080/v1` | `agx-orin` |
| RAG API | `http://agx-orin.home:8002` | `agx-orin` |
| Vision | `http://agx-orin.home:8082/v1/chat/completions` | `agx-orin` |
| STT | `http://orin-nano.home:8001/v1/audio/transcriptions` | `orin-nano` |
| TTS | `http://orin-nano.home:8880/v1/audio/speech` | `orin-nano` |
| Mapper | `http://orin-nano.home:8003` | `orin-nano` |

The `ROUTER_URL` points to `orin-nano:8085`, meaning the Tier-0 node also serves as the **entry-point router** — the first stop for incoming requests before `lab-runner` applies capability gating.

### Infrastructure Profile

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined** vs. **detected** state, enabling drift detection. For the three AI nodes:

- **`agx-orin`**: roles `tier-2-deep-strategist`, `edge-ai-worker`. Future roles include `vision-inference` and `ml-offload`. Services: `qdrant` (6333), `raphael-rag` (8002), `llama-server` (8080).
- **`maynard-Z170N-Gaming-5`**: roles `tier-1-fast-tactician`, `bare-metal-inference`. Future role: `code-scout`. Service: `llama-server` (8080).
- **`orin-nano`**: registered and online, running Ubuntu 22.04.5 LTS with Docker support.

All three nodes report **zero drift** — defined state matches detected state.

## Deployment & Wiring

### Port Map

Each node runs `llama-server` (the llama.cpp HTTP inference server) on port **8080**, exposing an OpenAI-compatible `/v1` API. Additional services occupy distinct ports:

| Port | Service | Node |
|------|---------|------|
| 8080 | `llama-server` (inference) | `agx-orin`, `maynard-Z170N-Gaming-5` |
| 8085 | Router endpoint | `orin-nano` |
| 8002 | `raphael-rag` (RAG API) | `agx-orin` |
| 6333 | `qdrant` (vector DB) | `agx-orin` |
| 8082 | Vision model | `agx-orin` |
| 8001 | STT (speech-to-text) | `orin-nano` |
| 8880 | TTS (text-to-speech) | `orin-nano` |
| 8003 | Mapper | `orin-nano` |

### Systemd Services

All inference and auxiliary services run as **systemd units** on their respective nodes. The `profile_infra.yaml` declares the unit names:

- `llama-server.service` — runs on `agx-orin` and `maynard-Z170N-Gaming-5`, both `enabled` and `running`.
- `raphael-rag.service` — runs on `agx-orin`, `enabled` and `running`.
- `qdrant.service` — runs on `agx-orin`, `enabled` and `running`.

The `lab-runner` on `ai-master` is a Python application (not a systemd service per se) that imports `config.py` and uses the URL constants to make HTTP calls to each tier's `/v1/chat/completions` endpoint.

### Request Flow

1. A request arrives at the **router** (`orin-nano:8085`).
2. `lab-runner` on `ai-master` applies **capability gating** — if the task is simple enough, Tier-

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:30 PM EST.*
