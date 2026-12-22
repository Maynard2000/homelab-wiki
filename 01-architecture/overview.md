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

| Variable | Default Value | Purpose |
|----------|---------------|---------|
| `ORIN_NANO_MODEL` | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` | Tier-0 model path |
| `Z170N_MODEL` | `qwen2.5-coder-7b` | Tier-1 model identifier |
| `ORIN_MODEL` | `Qwen4-35B-A3B-UD-IQ4_XS` (2-part GGUF) | Tier-2 model path |
| `ROUTER_URL` | `http://orin-nano.home:8085/v1` | Tier-0 router endpoint |
| `Z170N_LLM_URL` | `http://z170n.home:8080/v1` | Tier-1 inference endpoint |
| `ORIN_LLM_URL` | `http://agx-orin.home:8080/v1` | Tier-2 inference endpoint |
| `RAG_URL` | `http://agx-orin.home:8002` | RAG retrieval endpoint |

The `profile_infra.yaml` file in `homelab-iac` declares each node's **defined** roles, services, and hardware specs alongside **detected** (machine-observed) state. Drift is tracked as the delta between defined and detected. All three GPU nodes currently report `drift: none`.

Additional services on `orin-nano` include:

- **[STT](/glossary#stt)** (speech-to-text) on port 8001
- **[TTS](/glossary#tts)** (text-to-speech) on port 8880
- **Mapper** (network/file mapper) on port 8003

The `get_extra_llm_nodes()` function in `config.py` allows dynamic registration of additional inference backends via the `EXTRA_LLM_NODES` JSON environment variable, enabling horizontal scaling without config file edits.

## Deployment & Wiring

### Ports & Services

| Node | Service | Port | Unit |
|------|---------|------|------|
| `orin-nano` (`192.168.1.41`) | llama-server (Tier-0) | 8085 | systemd |
| `orin-nano` | STT / TTS / Mapper | 8001/8880/8003 | systemd |
| `maynard-Z170N` (`192.168.1.40`) | llama-server (Tier-1) | 8080 | systemd |
| `agx-orin` (`192.168.1.42`) | llama-server (Tier-2) | 8080 | `llama-server.service` |
| `agx-orin` | Qdrant vector DB | 6333 | `qdrant.service` |
| `agx-orin` | raphael-rag | 8002 | `raphael-rag.service` |

All inference servers expose an OpenAI-compatible `/v1/chat/completions` API, allowing `lab-runner` to use a single client library across tiers.

### Systemd & Init

All three GPU nodes run **systemd** as their init system. Services are declared `enabled` in `profile_infra.yaml`, meaning they start on boot. The `agx-orin` runs Ubuntu 22.04.5 LTS (aarch64), `maynard-Z170N` runs Ubuntu 26.04.1 LTS (x86_64), and `orin-nano` runs Ubuntu 22.04.5 LTS (aarch64). Docker is available on both Jetson nodes but not on `maynard-Z170N` (bare-metal inference).

### Playbooks & IaC

The `homelab-iac` repository contains `inventory.json` (auto-discovered node metadata) and `profile_infra.yaml` (operator-authored intent). The wiki planner (`_wiki_planner.py`) watches key files — `config.py`, `router_triage.py`, `profile_infra.yaml` — and triggers RAG-backed documentation updates when changes are detected. This ensures wiki pages stay synchronized with live infrastructure state.

### Request Flow

1. A prompt arrives at `lab-runner` on `ai-master`.
2. `capability_gate.py` evaluates whether Tier-0 can handle it alone.
3. `router_triage.py` classifies complexity and selects the target tier.
4. `history_budget.py` trims context to fit the target model's window.
5. The request is forwarded to the appropriate `llama-server` endpoint.
6. For knowledge-heavy prompts, `raphael-rag` on `agx-orin` injects retrieved context before inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **VRAM** | Video RAM — dedicated memory on a GPU used to hold model weights during inference. |
| **GGUF** | A file format for quantized LLM weights optimized for `llama.cpp` inference. |
| **IaC** | Infrastructure as Code — declaring server configs in version-controlled files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — fetching relevant documents from a vector store and injecting them into a prompt before LLM inference. |
| **Qdrant** | An open-source vector database used to store and search document embeddings. |
| **STT** | Speech-to-Text — converting audio input into transcribed text. |
| **TTS** | Text-to-Speech — synthes

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:16 PM EST.*
