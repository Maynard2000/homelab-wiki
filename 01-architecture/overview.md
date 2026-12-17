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
| `Z170N_LLM_URL` | `http://z170n.home` | Tier-1 inference base |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval API |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined roles**, **services**, and **drift status**. For example, `agx-orin` is defined with roles `tier-2-deep-strategist` and `edge-ai-worker`, and its detected status currently shows `unreachable` (drift: present). The `maynard-Z170N-Gaming-5` node shows zero drift — its detected state matches defined intent exactly.

An `EXTRA_LLM_NODES` env var accepts a JSON array of additional inference backends (each requiring `id` and `url` keys), parsed by `get_extra_llm_nodes()` in `config.py`. This allows hot-adding nodes without code changes.

## Deployment & Wiring

### Service Ports

Each inference node runs `llama-server` as a systemd unit. The port map:

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` | llama-server (Tier-0) | 8085 | `llama-server.service` |
| `orin-nano` | STT | 8001 | — |
| `orin-nano` | TTS | 8880 | — |
| `orin-nano` | Mapper | 8003 | — |
| `maynard-Z170N` | llama-server (Tier-1) | 8080 | `llama-server.service` |
| `agx-orin` | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |
| `agx-orin` | Qdrant | 6333 | `qdrant.service` |

All services are declared `state: enabled` in `profile_infra.yaml`, meaning systemd starts them on boot.

### Control Plane on `ai-master`

`lab-runner` on `ai-master` is the orchestrator. It does not run inference itself — it routes. The flow:

1. A request arrives at `lab-runner` (via `web.py` / `runner.py`).
2. `capability_gate.py` assesses complexity. Simple queries stay at Tier-0 (`orin-nano`).
3. `router_triage.py` classifies the prompt and selects the appropriate backend URL from `config.py`.
4. `history_budget.py` allocates context window tokens so multi-turn conversations don't overflow the target model's limit.
5. For knowledge-augmented queries, `raphael-rag` on `agx-orin` (port 8002) queries Qdrant (port 6333) and returns relevant chunks.

### Infrastructure as Code

The `homelab-iac` repo maintains `inventory.json` (auto-discovered node state) and `profile_infra.yaml` (operator-authored intent). Drift is calculated by comparing `defined` vs. `detected` fields. The `state_semantics` block in the profile defines three states:

- **defined**: Operator-authored intent; authoritative.
- **detected**: Machine-observed reality; read-only, refreshed by discovery.
- **future**: Planned work; excluded from drift calculations.

Future roles for `agx-orin` include `vision-inference` and `ml-offload`, with a planned `vision-model` service on-demand.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|------|--------------------------|
| **VRAM** | Video RAM — memory on a GPU chip used to hold model weights during inference. |
| **GGUF** | A file format for quantized LLM weights used by llama.cpp / llama-server. |
| **llama-server** | The HTTP server from llama.cpp that loads a GGUF model and exposes an OpenAI-compatible API. |
| **Qdrant** | An open-source vector database used for storing and querying embeddings for RAG. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting audio input into transcribed text. |
| **TTS** | Text-to-Speech — synthesizing audio output from text. |
| **Drift** | The difference between what an operator *defined* as desired state and what was *detected* as actual state. |
| **Control plane** | The orchestration layer that routes requests without performing inference itself. |
| **Unified memory**

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:27 PM EST.*
